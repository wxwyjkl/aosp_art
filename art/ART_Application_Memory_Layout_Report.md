# Android 应用进程内存布局技术报告

> 基于 AOSP ART 运行时源码分析，以 SystemUI (com.android.systemui, PID 1732) 进程的 showmap 数据为实例

---

## 一、概述

Android 应用进程运行在 ART (Android Runtime) 虚拟机之上。每个应用进程的虚拟内存空间由多个不同用途的区域组成，这些区域共同支撑了 Java/Kotlin 代码的执行。本报告基于对 AOSP ART 源码 (`runtime/gc/`) 的深入分析，详细阐述应用进程的内存布局，**重点聚焦 Java 堆 (Dalvik Heap) 的内部空间组织**。

### SystemUI 进程内存全局概览 (dumpsys meminfo)

```
                   Pss  Private  Private  SwapPss      Rss     Heap     Heap     Heap
                 Total    Dirty    Clean    Dirty    Total     Size    Alloc     Free
                ------   ------   ------   ------   ------   ------   ------   ------
  Native Heap    27599    27176      376     1571    28776    41440    29355     8200
  Dalvik Heap    27249    27144       20      268    28868    33206    25014     8192
 Dalvik Other    12380    10584      700      148    13800
        Stack     2024     1984       40       92     2032
     .so mmap    10432      768      452       98    63536
    .oat mmap     1269        0       88        0    12956
    .art mmap     2465     1248      164      644    24472
    .apk mmap    28199        0    27096        0    32096
        TOTAL   169408   115036    31108     2885   314284    74646    54369    16392
```

---

## 二、应用进程内存空间总体架构

一个 Android 应用进程的虚拟地址空间可以分为以下主要区域：

```
┌─────────────────────────────────────────────────────────────────┐
│                    应用进程虚拟地址空间                            │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐    │
│  │          1. Java 堆 (Dalvik Heap)  [本报告重点]          │    │
│  │  ┌──────────────────────────────────────────────────┐   │    │
│  │  │  Main Space (DlMalloc/RosAlloc)                  │   │    │
│  │  │  Large Object Space (FreeList)                   │   │    │
│  │  │  Zygote Space                                    │   │    │
│  │  │  Non-Moving Space                                │   │    │
│  │  │  Boot Image Spaces (.art files)                  │   │    │
│  │  │  App Image Space                                 │   │    │
│  │  └──────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │          2. Native 堆 (Scudo/jemalloc)                  │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │          3. OAT 代码映射 (Boot OAT + App OAT)           │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │          4. JIT Code Cache (编译缓存)                    │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │          5. 共享库映射 (.so)                              │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │          6. DEX/JAR/APK 映射                             │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │          7. 线程栈 (Stack)                               │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │          8. ART 内部元数据 (LinearAlloc, CardTable 等)    │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │          9. GPU 内存映射 (EGL/GL)                        │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 三、Java 堆 (Dalvik Heap) 详细布局 [核心章节]

### 3.1 ART Heap 的 Space 类体系

ART 垃圾收集器通过多 Space (空间) 架构来管理 Java 对象的分配和回收。每种 Space 承担不同的职责：

**源码位置**: `runtime/gc/space/space.h`

```
Space (抽象基类)
├── ContinuousSpace (连续地址空间)
│   └── MemMapSpace
│       ├── ContinuousMemMapAllocSpace (可分配的连续空间)
│       │   ├── MallocSpace (基于 malloc 的分配器)
│       │   │   ├── RosAllocSpace   ← 默认的主分配空间
│       │   │   └── DlMallocSpace   ← 备选分配器 / Non-Moving Space
│       │   ├── BumpPointerSpace    ← 用于 Semi-Space GC
│       │   ├── RegionSpace         ← 用于 CC (Concurrent Copying) GC
│       │   └── ImageSpace          ← Boot Image / App Image
│       └── ZygoteSpace             ← Zygote 分叉后的只读空间
│
└── DiscontinuousSpace (非连续地址空间)
    └── LargeObjectSpace (大对象空间)
        ├── LargeObjectMapSpace     ← 每个对象独立 mmap
        └── FreeListSpace           ← 连续区域 + 空闲链表
```

**SpaceType 枚举** (定义在 `space.h:69-76`):
| 枚举值 | 含义 |
|--------|------|
| `kSpaceTypeImageSpace` | 预编译的 Boot/App Image |
| `kSpaceTypeMallocSpace` | RosAlloc 或 DlMalloc 空间 |
| `kSpaceTypeZygoteSpace` | Zygote fork 后冻结的空间 |
| `kSpaceTypeBumpPointerSpace` | 简单指针碰撞分配器 |
| `kSpaceTypeLargeObjectSpace` | 大对象专用空间 |
| `kSpaceTypeRegionSpace` | 基于 Region 的空间 (CC GC) |

### 3.2 Heap 构造与空间创建顺序

**源码位置**: `runtime/gc/heap.cc` Heap::Heap() 构造函数 (Lines 275-822)

ART Heap 在初始化时，按以下顺序创建各个空间：

```
1. 加载 Boot Image Spaces    → 从 .art 文件映射预初始化的对象
2. 创建 Non-Moving Space      → 存放不可移动的对象 (Class, ArtMethod 等)
3. 根据 GC 类型创建主空间:
   ├─ CC GC:     RegionSpace (容量 × 2)
   ├─ CMC/SS GC: BumpPointerSpace (+ Temp Space)
   └─ MS/CMS GC: MallocSpace (RosAlloc 或 DlMalloc)
4. 创建 Large Object Space   → 分配大于 12KB 的基本类型数组
5. 创建 Card Table            → 覆盖低 4GB 的写屏障表
6. 创建 GC Collectors          → 根据前后台类型创建收集器
```

### 3.3 各 Space 详细分析

---

#### 3.3.1 Boot Image Space (启动镜像空间)

**源码位置**: `runtime/gc/space/image_space.h`, `image_space.cc`

**用途**: 存放系统预编译的 Java 对象堆快照。Boot Image 包含所有 Boot Class Path 中类的预初始化实例（如 `java.lang.String`, `java.lang.Class` 等核心类对象）。这些对象在编译时（dex2oat）被序列化到 `.art` 文件中，运行时通过 mmap 直接映射到内存。

**关键特征**:
- **只读共享**: 所有从 Zygote fork 出的进程共享同一份物理页面（Copy-on-Write）
- **永不回收**: `GcRetentionPolicy = kGcRetentionPolicyNeverCollect`
- **不可移动**: 对象地址在编译时确定，运行时不再变化
- **组成**: 每个 Boot Class Path 组件对应一个 `.art` 文件 + 配套的 `.oat` 文件

**加载流程** (`ImageSpace::LoadBootImage`):
1. 按序加载 primary boot image 及其扩展
2. 验证 APEX 版本兼容性和校验和
3. 如果磁盘镜像不可用，可通过 dex2oat 在内存中编译
4. 支持 LZ4 压缩的镜像解压

**SystemUI showmap 实例对应**:

SystemUI 进程中包含多个 Boot Image Space，按地址连续排列：

```
地址范围                   大小(KB)  RSS(KB)  PSS(KB)  映射名称
──────────────────────────────────────────────────────────────────────────
0x70af4000 - 0x70df8000     3088     2800      297    boot.art             (核心库)
0x70df8000 - 0x70e48000      320      288       39    boot-core-libart.art
0x70e48000 - 0x70e74000      176       80        7    boot-okhttp.art
0x70e74000 - 0x70ec0000      304      148       10    boot-bouncycastle.art
0x70ec0000 - 0x70ec4000       16        4        4    boot-apache-xml.art
0x70ec4000 - 0x71d10000    14640    12108     1096    boot-framework.art   (最大的镜像)
0x71d10000 - 0x71d14000       16        4        4    boot-framework-graphics.art
0x71d14000 - 0x71d1c000       32       24        4    boot-framework-location.art
0x71d1c000 - 0x71d4c000      192      144       10    boot-ext.art
0x71d4c000 - 0x71e98000     1328     1128       53    boot-telephony-common.art
0x71e98000 - 0x71f3c000      656      288       16    boot-voip-common.art
0x71f3c000 - 0x71f80000      272      184       11    boot-ims-common.art
... (更多厂商定制镜像)
0x71f9c000 - 0x72124000     1568     1296       85    boot-core-icu4j.art
0x72f28000 - 0x73a8c000    11664     5732      761    boot-framework-adservices.art
```

**内存特征分析**:
- `boot-framework.art` 是最大的镜像 (14.3 MB VSS)，对应 Android Framework 核心类
- Shared_Dirty 值很高（如 boot-framework.art 的 11460 KB），说明这些页面在 Zygote fork 后被多个进程共享但已被修改（GC 标记位等导致）
- PSS 远小于 RSS，正是因为 Boot Image 在所有进程间共享

**App Image Space**:

除了 Boot Image，应用还可以有自己的 App Image（预编译的应用对象堆）：

```
地址范围                   大小(KB)  RSS(KB)  PSS(KB)  映射名称
──────────────────────────────────────────────────────────────────────────
0x4a000000 - 0x4a440000     4352     4304     4304    dalvik-/data/.../SystemUI.art
```

SystemUI 的 App Image 为 4.25 MB，PSS = RSS = 4304 KB，说明这是 SystemUI 私有的，不与其他进程共享。

---

#### 3.3.2 Zygote Space (Zygote 空间)

**源码位置**: `runtime/gc/space/zygote_space.h`, `zygote_space.cc`

**用途**: 在 Zygote 进程 fork 之前，所有在 Main Space 中已分配的对象会被"冻结"为 Zygote Space。Fork 后这些对象通过 Copy-on-Write 机制在父子进程间共享物理页面。

**创建过程** (`MallocSpace::CreateZygoteSpace`):
1. Zygote fork 前调用 `PreZygoteFork()`
2. 将当前 Main Space 的已用部分转换为 ZygoteSpace
3. 在 ZygoteSpace 上方创建新的 Main Space 供子进程使用
4. 对所有活跃对象设置 Mark Bit，避免后续 GC 标记时触发 Copy-on-Write

**关键特征**:
- **不可分配**: `Alloc()` / `Free()` 均为 FATAL 操作
- **不可移动**: `CanMoveObjects() = false`
- **GC 行为**: 可以识别死亡对象（清除 live bitmap 位），但不回收内存
- **共享优化**: 通过预设 Mark Bit 防止 GC 遍历时弄脏共享页面

**SystemUI showmap 实例对应**:

```
地址范围                   大小(KB)  RSS(KB)  PSS(KB)  映射名称
──────────────────────────────────────────────────────────────────────────
0x73aac000 - 0x74139000     6708     2024      535    dalvik-zygote space
```

**内存特征分析**:
- VSS = 6.55 MB，这是 Zygote 进程 fork 前在主空间中分配的全部对象
- RSS = 2024 KB，仅约 30% 的页面驻留在物理内存中
- PSS = 535 KB，远小于 RSS，说明大量页面通过 COW 与其他进程共享
- Shared_Dirty = 1552 KB：这些是被修改过的共享页面（如 GC 标记等操作导致）
- Swap = 4684 KB：大部分不活跃的 Zygote 对象被换出到 swap

---

#### 3.3.3 Main Space (主分配空间)

**源码位置**: `runtime/gc/space/malloc_space.h`, `rosalloc_space.h`, `dlmalloc_space.h`

**用途**: 应用运行时 Java 对象的**主要分配区域**。所有常规的 `new` 操作（小于大对象阈值 12KB 的可移动对象）都在此空间分配。

ART 支持两种分配器实现：

| 分配器 | 类 | 特点 |
|--------|-----|------|
| **RosAlloc** | `RosAllocSpace` | "Runs Of Slots"，针对 Android 优化，支持无锁 TLAB 分配 |
| **DlMalloc** | `DlMallocSpace` | Doug Lea's malloc，传统空闲链表分配器 |

**RosAlloc 的 TLAB 机制**:
- 每个线程维护本地分配缓冲区 (Thread-Local Allocation Buffer)
- 分配小对象时无需获取全局锁
- `CanAllocThreadLocal()` + `AllocThreadLocal()` 构成无锁快速路径
- 默认 TLAB 大小: `kDefaultTLABSize = 32 KB`

**关键配置参数** (定义在 `heap.h:141-157`):

| 参数 | 默认值 | 含义 |
|------|--------|------|
| `kDefaultInitialSize` | 2 MB | 初始堆大小 |
| `kDefaultMaximumSize` | 256 MB | 最大堆容量 |
| `kDefaultTargetUtilization` | 0.6 (60%) | 目标堆利用率 |
| `kDefaultHeapGrowthMultiplier` | 2.0 | 前台增长乘数 |
| `kDefaultMinFree` | 8 MB | GC 后最小空闲字节 |
| `kDefaultMaxFree` | 32 MB | GC 后最大空闲字节 |

**SystemUI showmap 实例对应**:

```
地址范围                   大小(KB)  RSS(KB)  PSS(KB)  映射名称
──────────────────────────────────────────────────────────────────────────
0x02000000 - 0x0e000000   196608    26452    26452    dalvik-main space
```

**内存特征分析**:
- VSS = 192 MB，这是 Main Space 的完整虚拟地址保留
- RSS = PSS = 26452 KB (25.8 MB)，完全私有内存（Private_Dirty = 26452 KB）
- 这是 SystemUI 应用自身分配的 Java 对象所占的实际物理内存
- 起始地址 `0x02000000 = 32 MB`，对应源码中 `kPreferredAllocSpaceBegin` (LP64 32-bit 空间)

> **源码参考** (`heap.cc:210-216`): 在 64 位系统中 32 位地址空间里，Main Space 的首选起始地址为 32 MB (0x2000000)，对齐到最大 PMD 大小。

---

#### 3.3.4 Non-Moving Space (不可移动空间)

**源码位置**: `runtime/gc/heap.cc:574-646`

**用途**: 存放**不可被 GC 移动**的对象。当使用移动式 GC（如 CC、CMC、Semi-Space）时，某些对象必须固定在原位：
- `java.lang.Class` 对象（类元数据）
- `ArtMethod` 实例（方法元数据）
- `ArtField` 实例（字段元数据）
- JNI 全局引用指向的对象
- 其他通过 `AllocNonMovableObject()` 分配的对象

**创建条件**: 当以下任一条件为真时，创建独立的 Non-Moving Space：
```cpp
bool separate_non_moving_space = is_zygote ||
    support_homogeneous_space_compaction ||
    IsMovingGc(foreground_collector_type_) ||
    IsMovingGc(background_collector_type_);
```

**实现**: 使用 `DlMallocSpace`，默认容量 `kDefaultNonMovingSpaceCapacity = 64 MB`

**地址要求**: 必须与 Image Space 地址连续，不能有间隙（用于维护 GC 免疫区域的完整性）

**SystemUI showmap 实例对应**:

```
地址范围                   大小(KB)  RSS(KB)  PSS(KB)  映射名称
──────────────────────────────────────────────────────────────────────────
0x74139000 - 0x7413a000        4        4        4    dalvik-non moving space (头部)
0x7413a000 - 0x74173000      228      168      168    dalvik-non moving space (已分配)
0x74173000 - 0x772ad000    50408        0        0    dalvik-non moving space (未使用)
0x772ad000 - 0x77aac000     8188        0        0    dalvik-non moving space (尾部保留)
```

**内存特征分析**:
- 总 VSS = 4 + 228 + 50408 + 8188 = 58828 KB ≈ 57.4 MB（接近 64 MB 默认上限）
- 实际使用 RSS 仅 172 KB，说明 Non-Moving Space 中实际分配的对象量很小
- 全部为 Private_Dirty（不与其他进程共享）
- 紧跟在 Zygote Space (0x74139000) 之后，与 Boot Image Space 连续

---

#### 3.3.5 Large Object Space (大对象空间)

**源码位置**: `runtime/gc/space/large_object_space.h`, `large_object_space.cc`

**用途**: 分配**大于阈值** (`kDefaultLargeObjectThreshold = 12 KB`) 的**基本类型数组**（如 `byte[]`, `int[]`, `char[]` 等）。使用独立空间管理大对象避免在常规堆中产生碎片。

**两种实现**:

| 实现 | 分配方式 | 适用场景 |
|------|----------|----------|
| `LargeObjectMapSpace` | 每个对象独立 `mmap()` | 调试场景 |
| `FreeListSpace` | 连续区域 + 空闲链表 + Best-Fit | **生产环境默认** |

**FreeListSpace 关键设计**:
- 每个分配块有 `AllocationInfo` 头部，记录大小、前驱空闲块大小、是否 Zygote 对象
- 相邻空闲块自动合并，减少碎片
- 使用 `std::set<AllocationInfo*>` 按大小排序，实现 Best-Fit 分配

**SystemUI showmap 实例对应**:

```
地址范围                   大小(KB)  RSS(KB)  PSS(KB)  映射名称
──────────────────────────────────────────────────────────────────────────
0x22000000 - 0x2e000000   196608      208       78    dalvik-free list large object space
```

**内存特征分析**:
- VSS = 192 MB，预留了与 Main Space 相同大小的虚拟地址空间
- RSS = 208 KB，实际驻留的大对象很少
- Shared_Dirty = 120 KB：Zygote 时期分配的大对象，与子进程共享
- Swap = 1484 KB：不活跃的大对象被换出
- PSS = 78 KB：共享效果显著

---

#### 3.3.6 RegionSpace (区域空间) — CC GC 专用

**源码位置**: `runtime/gc/space/region_space.h`, `region_space.cc`

**用途**: 当使用 Concurrent Copying (CC) 垃圾收集器时，替代 Main Space 成为主要分配空间。将内存划分为固定大小的 Region，支持高效的并发复制回收。

> **注意**: SystemUI 进程使用的是传统的 DlMalloc/RosAlloc Main Space（从 showmap 中可以确认），而非 RegionSpace。RegionSpace 在使用 CC GC 的设备上替代 Main Space。

**Region 规格**:
- `kRegionSize = 256 KB`：每个 Region 固定 256 KB
- 总容量 = `heap_capacity × 2`：预留两倍空间用于 GC 时的对象疏散
- 对齐要求：整个 RegionSpace 必须对齐到 `kRegionSize` 边界

**Region 状态**:
| 状态 | 含义 |
|------|------|
| `kRegionStateFree` | 空闲，可分配 |
| `kRegionStateAllocated` | 已分配，包含常规对象 |
| `kRegionStateLarge` | 大对象头部（跨多个 Region） |
| `kRegionStateLargeTail` | 大对象续页 |

**Region 类型 (GC 阶段)**:
| 类型 | 含义 |
|------|------|
| `kRegionTypeToSpace` | 目标空间（复制目的地） |
| `kRegionTypeFromSpace` | 待疏散空间（需要复制走） |
| `kRegionTypeUnevacFromSpace` | 不疏散空间（存活率 > 75%） |

**GC 疏散决策**: 当 Region 的存活率 < 75% (`kEvacuateLivePercentThreshold`) 时，该 Region 被标记为 FromSpace 进行疏散。

---

### 3.4 Java 堆地址空间完整布局图

基于 SystemUI showmap 数据，Java 堆各空间在 32 位低地址空间中的布局如下：

```
 地址 (hex)          空间名称                           大小
 ─────────────────────────────────────────────────────────────
 0x02000000 ┌─────────────────────────────────────┐
            │     Main Space (DlMalloc/RosAlloc)  │  192 MB
            │     应用 Java 对象的主要分配区域        │
 0x0e000000 └─────────────────────────────────────┘
            ┊ (gap: 0x0e000000 - 0x22000000)      ┊  320 MB
 0x22000000 ┌─────────────────────────────────────┐
            │     Large Object Space (FreeList)   │  192 MB
            │     大于 12KB 的基本类型数组           │
 0x2e000000 └─────────────────────────────────────┘
            ┊ (gap: 0x2e000000 - 0x42000000)      ┊  320 MB
 0x42000000 ┌─────────────────────────────────────┐
            │     JIT Zygote Cache (data)         │  32 MB
 0x44000000 ├─────────────────────────────────────┤
            │     JIT Zygote Cache (code, rx)     │  32 MB
 0x46000000 ├─────────────────────────────────────┤
            │     JIT Cache (data)                │  32 MB
 0x48000000 ├─────────────────────────────────────┤
            │     JIT Cache (code, rx)            │  32 MB
 0x4a000000 ├─────────────────────────────────────┤
            │     App Image (SystemUI.art)        │  4.25 MB
 0x4a440000 └─────────────────────────────────────┘
            ┊ (gap)                                ┊
 0x70af4000 ┌─────────────────────────────────────┐
            │     Boot Image Spaces (.art files)  │
            │     boot.art                         │  3.0 MB
            │     boot-core-libart.art             │  0.3 MB
            │     boot-framework.art               │  14.3 MB
            │     ... (更多 boot 镜像)              │
            │     boot-core-icu4j.art              │  1.5 MB
 0x72124000 ├ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┤
            │     Boot OAT Files (.oat)           │
            │     (与 .art 交替排列，见 3.5 节)      │
 0x72f28000 ├ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┤
            │     boot-framework-adservices.art   │  11.4 MB
 0x73a8c000 ├─────────────────────────────────────┤
            │     boot-framework-adservices.oat   │  0.12 MB
 0x73aac000 ├─────────────────────────────────────┤
            │     Zygote Space                    │  6.55 MB
            │     (fork 前分配的对象, COW 共享)      │
 0x74139000 ├─────────────────────────────────────┤
            │     Non-Moving Space                │  ~57.4 MB
            │     (Class, ArtMethod 等不可移动对象)  │
 0x77aac000 └─────────────────────────────────────┘
            ┊                                      ┊
 0xebad6000 ┌─────────────────────────────────────┐
            │     Sentinel Fault Page             │  4 KB
            │     (堆边界哨兵页，触发 SIGSEGV)       │
 0xebad7000 └─────────────────────────────────────┘
```

### 3.5 Boot Image + OAT 文件的交替排列模式

ART 的一个重要设计是每个 Boot Class Path 组件的 `.art` 镜像文件和 `.oat` 编译代码文件**成对、连续地排列在地址空间中**。以 SystemUI 的实际数据为例：

```
[boot.art]                 0x70af4000 - 0x70df8000  (3088 KB, 堆对象快照)
[boot.oat] .text           0x72124000 - 0x721c4000  ( 640 KB, ELF 头/rodata)
[boot.oat] .rodata+code    0x721c4000 - 0x72438000  (2512 KB, 编译后机器码)
[.bss]                     0x72438000 - 0x72439000  (   4 KB, 未初始化数据)
[Boot image reservation]   0x72439000 - 0x7243c000  (  12 KB, 地址占位)

[boot-core-libart.art]     0x70df8000 - 0x70e48000  ( 320 KB)
[boot-core-libart.oat]     0x7243c000 - 0x7248b000  ( 316 KB)
...
[boot-framework.art]       0x70ec4000 - 0x71d10000  (14640 KB, 最大组件)
[boot-framework.oat]       0x724f4000 - 0x72db8000  ( 8976 KB, 最大 OAT)
```

**设计原理**:
- `.art` 文件包含预初始化的 Java 对象堆（如 String 常量、Class 对象）
- `.oat` 文件包含 AOT 编译后的机器码（ELF 格式）
- 两者地址在编译时确定，运行时直接映射
- `[anon:dalvik-Boot image reservation]` 是地址保留占位，确保后续组件的 OAT 文件能放在正确位置
- `[anon:.bss]` 是 OAT 文件的 BSS 段（未初始化全局变量）

### 3.6 Heap 增长管理机制

**源码位置**: `runtime/gc/heap.h:1617-1635`

ART 使用**目标足迹 (target footprint)** 机制动态管理堆增长：

```
                      ┌─ capacity_ (硬上限，如 256 MB)
                      │
  ┌───────────────────┤
  │  growth_limit_     │  (应用可增长的最大值，由 ActivityManager 设置)
  │  ┌────────────────┤
  │  │ target_footprint│  (当前目标大小，GC 后动态调整)
  │  │ ┌──────────────┤
  │  │ │ 已分配字节     │  (num_bytes_allocated_)
  │  │ │              │
  └──┴─┴──────────────┘
```

**增长公式**:
```
GC 后目标 = 已分配字节 / target_utilization_ (0.6)
           限制在 [已分配 + min_free_, 已分配 + max_free_] 范围内
前台调整  = 目标 × foreground_heap_growth_multiplier_ (2.0)
```

**并发 GC 触发**: 当 `num_bytes_allocated_ > concurrent_start_bytes_` 时，触发并发 GC。

---

## 四、其他内存区域简介

### 4.1 Native 堆 (Scudo Allocator)

Android 现代版本使用 Scudo 作为默认的 native 内存分配器（替代 jemalloc）。所有 C/C++ 层的 `malloc()` 调用最终由 Scudo 管理。

**SystemUI showmap 对应**:
```
地址范围                      大小(KB)  RSS(KB)  映射名称
7237be1000 - 7237d1f000       1272        0    [anon:scudo:secondary]  (大块分配)
7237d21000 - 7237e5f000       1272     1272    [anon:scudo:secondary]
... (多个 secondary 区域)
724740a000 - 724744a000        256       76    [anon:scudo:primary]    (小块分配)
724744a000 - 724758a000       1280     1192    [anon:scudo:primary]
7247400000 - 724740a000         40        0    [anon:scudo:primary_reserve] (预留)
724758a000 - 7257410000     260632        0    [anon:scudo:primary_reserve]
```

**dumpsys 摘要**: Native Heap Size = 41440 KB, Alloc = 29355 KB, Free = 8200 KB

**设计特点**:
- `primary`: 小块分配 (< 64KB)，使用 size-class 分桶
- `secondary`: 大块分配，直接 mmap
- `primary_reserve`: 预留的虚拟地址空间，按需提交物理页

### 4.2 OAT 代码映射

OAT (Optimized Android Toolkit) 文件是 ART 的 AOT 编译产物，包含编译后的机器码。以 ELF 格式存储，通过 `mmap()` 以只读/可执行方式映射。

**SystemUI showmap 对应** (以 boot-framework.oat 为例):
```
724f4000 - 726f0000      2032     1996    boot-framework.oat  (r--, ELF 头/rodata)
726f0000 - 72db8000      6944     6656    boot-framework.oat  (r-x, 可执行代码段)
```

**dumpsys 摘要**: .oat mmap PSS = 1269 KB (大量共享)

### 4.3 JIT Code Cache (即时编译代码缓存)

ART 的 JIT 编译器将热点方法编译为机器码，存储在专用的代码缓存区中。分为 Zygote 共享缓存和应用私有缓存。

**SystemUI showmap 对应**:
```
地址范围                  大小(KB)  RSS(KB)  PSS(KB)  说明
42000000 - 44000000      32768        4        0    jit-zygote-cache (data, 只读共享)
44000000 - 46000000      32768        0        0    dalvik-zygote-jit-code-cache (r-x)
46000000 - 48000000      32768      544      272    jit-cache (data, 应用私有)
48000000 - 4a000000      32768     1084      542    dalvik-jit-code-cache (r-x, 应用私有)
```

**设计特点**:
- Zygote JIT Cache: 在 fork 前编译的热点方法，所有子进程共享（PSS ≈ 0）
- App JIT Cache: 应用运行时编译的方法，各进程私有
- 每个缓存分为 data 段（方法元数据）和 code 段（可执行机器码，权限为 r-x）
- 使用 `memfd` 匿名文件 + `shmem` 实现共享内存语义

### 4.4 LinearAlloc (线性分配器)

用于存放 ART 运行时内部元数据（如类加载器数据、DexCache 等），采用简单的线性分配策略，只增不减。

**SystemUI showmap 对应**:
```
7100000000 - 7140000000   1048576       0        0    dalvik-LinearAlloc (预留)
7140000000 - 7180000000   1048576    5404     5404    dalvik-LinearAlloc (已使用)
```

两块各 1 GB 的虚拟地址保留，实际使用 5.3 MB。

### 4.5 线程栈 (Thread Stack)

每个 Java/Native 线程拥有独立的栈空间，用于函数调用、局部变量等。

**SystemUI showmap 对应** (部分):
```
70ef4f5000 - 70ef5fc000      1052       24       24    stack_and_tls:2355
70f06f5000 - 70f07fc000      1052       16       16    stack_and_tls:2354
... (每个线程约 1 MB 栈空间)
```

**dumpsys 摘要**: Stack PSS = 2024 KB

### 4.6 共享库 (.so) 映射

动态链接库以文件映射方式加载，包含 .text (代码) 和 .data (数据) 段。

**SystemUI showmap 典型示例** (GPU 驱动):
```
7202698000 - 7202aab000      4172     2228    libGLES_mali.so  (r--, rodata)
7202ab8000 - 7203ba2000     17320    14184    libGLES_mali.so  (r-x, 代码)
7203ba8000 - 7203c49000       644      496    libGLES_mali.so  (rw-, 数据)
```

**dumpsys 摘要**: .so mmap PSS = 10432 KB

### 4.7 GPU 内存 (EGL/GL mtrack)

GPU 驱动通过 `/dev/mali0` (或类似设备节点) 映射的显存/共享内存，用于图形渲染。

**SystemUI showmap 对应**:
```
5efca00000 - 5efce41000      4356        0        0    /dev/mali0
5efe800000 - 5eff230000     10432        0        0    /dev/mali0
... (大量 GPU buffer 映射)
```

**dumpsys 摘要**: EGL mtrack = 39544 KB, GL mtrack = 5828 KB

### 4.8 Sentinel Fault Page (哨兵页)

**源码位置**: `runtime/gc/heap.cc`

一个不可访问的内存页，位于堆地址空间的高端。当对象引用意外越界访问时，触发 SIGSEGV 信号，帮助诊断内存错误。

```
ebad6000 - ebad7000      4 KB      [anon:dalvik-Sentinel fault page]
```

---

## 五、SystemUI 内存布局完整对照表

下表将 showmap 中所有 `dalvik-` 前缀的内存区域与 ART 源码中的 Space 类型一一对应：

| showmap 映射名称 | ART Space 类型 | 源码类 | VSS (KB) | RSS (KB) | PSS (KB) | 说明 |
|---|---|---|---:|---:|---:|---|
| `dalvik-main space` | Main Space | `DlMallocSpace` / `RosAllocSpace` | 196,608 | 26,452 | 26,452 | 应用 Java 对象主分配区 |
| `dalvik-free list large object space` | Large Object Space | `FreeListSpace` | 196,608 | 208 | 78 | 大于 12KB 的数组 |
| `dalvik-zygote space` | Zygote Space | `ZygoteSpace` | 6,708 | 2,024 | 535 | Fork 前对象，COW 共享 |
| `dalvik-non moving space` (合计) | Non-Moving Space | `DlMallocSpace` | 58,828 | 172 | 172 | Class/Method 等不可移动对象 |
| `dalvik-/system/framework/boot*.art` (合计) | Boot Image Space | `ImageSpace` | ~22,000+ | ~18,000+ | ~1,700+ | 预编译系统类堆快照 |
| `dalvik-/.../SystemUI.art` | App Image Space | `ImageSpace` | 4,352 | 4,304 | 4,304 | 应用预编译堆快照 |
| `dalvik-zygote-jit-code-cache` | JIT Code Cache | (JIT subsystem) | 32,768 | 0 | 0 | Zygote JIT 编译代码 |
| `dalvik-jit-code-cache` | JIT Code Cache | (JIT subsystem) | 32,768 | 1,084 | 542 | 应用 JIT 编译代码 |
| `dalvik-LinearAlloc` (合计) | LinearAlloc | (内部分配器) | 2,097,152 | 5,404 | 5,404 | 类加载元数据 |
| `dalvik-Boot image reservation` | 地址保留 | (MemMap) | ~200 | 0 | 0 | .art/.oat 间的间隙占位 |
| `dalvik-Sentinel fault page` | 哨兵页 | (Heap) | 4 | 0 | 0 | 越界访问检测 |

---

## 六、内存共享机制分析

从 SystemUI showmap 数据中可以观察到 Android 进程间内存共享的多层机制：

### 6.1 Boot Image 共享

Boot Image (.art) 中 `Shared_Dirty` 值非常高（如 `boot-framework.art` 的 11460 KB），而 `Private_Dirty` 很低（492 KB）。这表明：
- 所有进程共享同一份 Boot Image 物理页面
- 部分页面因 GC 标记操作被弄脏（Shared_Dirty），但仍在进程间共享
- `PreZygoteFork()` 中预设 Mark Bit 的优化减少了不必要的 COW

### 6.2 Zygote Space 共享

Zygote Space 的 PSS (535 KB) 仅为 RSS (2024 KB) 的 26%，说明约 74% 的页面与其他进程共享。大量页面被 swap out (4684 KB)，表明这些 Zygote 时期的对象不常被访问。

### 6.3 OAT 文件共享

OAT 文件以只读方式映射，`Shared_Clean` 值很高（如 `boot-framework.oat` 的 8564 KB），在所有进程间完全共享，不消耗额外物理内存。

---

## 七、关键源码文件索引

| 文件路径 | 核心内容 |
|----------|----------|
| `runtime/gc/heap.h` | Heap 类定义，所有 Space 成员变量，默认常量 |
| `runtime/gc/heap.cc` | Heap 构造、空间创建顺序、增长管理 |
| `runtime/gc/space/space.h` | Space 基类层次、SpaceType 枚举 |
| `runtime/gc/space/image_space.cc` | Boot Image 加载流程 |
| `runtime/gc/space/region_space.h` | RegionSpace 布局、Region 状态机 |
| `runtime/gc/space/large_object_space.cc` | FreeListSpace 实现 |
| `runtime/gc/space/zygote_space.cc` | Zygote Space 创建 |
| `runtime/gc/space/malloc_space.h` | MallocSpace 基类、增长限制 |
| `runtime/gc/space/rosalloc_space.h` | RosAlloc TLAB 分配 |
| `runtime/gc/space/bump_pointer_space.h` | BumpPointer 分配 |
| `runtime/gc/accounting/card_table.cc` | Card Table 创建和写屏障 |
| `runtime/gc/collector/concurrent_copying.h` | CC 收集器与 RegionSpace |

---

## 八、dumpsys meminfo 与 showmap 各项对应关系

`dumpsys meminfo` 是 Android 上最常用的内存分析工具，它对 `/proc/<pid>/smaps` 的原始数据进行了**重新分类和聚合**，分类逻辑实现在 `frameworks/base/core/jni/android_os_Debug.cpp` 的 `load_maps()` 函数中。本章详细说明每个 dumpsys 类别与 showmap 条目的对应关系。

### 8.1 分类规则总览

dumpsys meminfo 的核心分类逻辑是根据每个 VMA (Virtual Memory Area) 的**映射名称** (即 `/proc/<pid>/smaps` 中每段的名称) 进行模式匹配。分类优先级从高到低：

```
映射名称匹配规则                                       → dumpsys 类别
──────────────────────────────────────────────────────────────────────
名称包含 "dalvik-main space" / "dalvik-alloc space"    → Dalvik Heap
名称包含 "dalvik-zygote space"                         → Dalvik Heap
名称包含 "dalvik-non moving space"                     → Dalvik Heap
名称包含 "dalvik-large object" / "dalvik-free list"    → Dalvik Heap
名称包含 "dalvik-region space"                         → Dalvik Heap
名称以 ".art" 结尾 (含 [anon:dalvik-*.art])            → .art mmap
名称以 ".oat" 结尾                                     → .oat mmap
名称包含 "dalvik-" (上述之外的)                         → Dalvik Other
名称包含 "[anon:scudo:" / "[anon:libc_malloc" / [heap] → Native Heap
名称以 ".so" 结尾                                      → .so mmap
名称以 ".jar" 结尾                                     → .jar mmap
名称以 ".apk" 结尾                                     → .apk mmap
名称以 ".ttf" 结尾                                     → .ttf mmap
名称以 ".dex" / ".vdex" 结尾                           → .dex mmap
名称包含 "/dev/ashmem"                                 → Ashmem
名称包含 "/dev/" (非 ashmem)                           → Other dev
名称包含 "/memfd:"                                     → Memfd
名称包含 "stack_and_tls:" / "[stack]"                  → Stack
GPU memtrack HAL 报告的内存                             → EGL mtrack / GL mtrack
其余未分类条目                                          → Unknown
```

> **注意**: EGL mtrack 和 GL mtrack 的数据**不来自 showmap/smaps**，而是通过 Graphics Memtrack HAL 接口从 GPU 驱动获取的，反映的是 GPU 侧分配的 buffer 内存。

### 8.2 逐项对照：dumpsys meminfo ↔ showmap

以下基于 SystemUI (PID 1732) 的实际数据进行逐项对照。

#### 8.2.1 Native Heap (PSS = 27563 KB)

**匹配规则**: 映射名称包含 `[anon:scudo:` 或 `[anon:libc_malloc` 或 `[heap]`

**showmap 对应条目**:
```
showmap 映射名称                          PSS(KB)  Private_Dirty(KB)
────────────────────────────────────────────────────────────────
[anon:scudo:primary]                        1260          1252
[anon:scudo:secondary] (多条)               2544          2544
[anon:scudo:primary_reserve]                  68            68
... (其他 scudo 条目)
────────────────────────────────────────────────────────────────
合计                                       27563         27132
```

**说明**: Android 现代版本使用 Scudo 作为 native 分配器。所有 C/C++ `malloc()` 分配均由 Scudo 管理，showmap 中显示为 `[anon:scudo:primary]`（小块，size-class 分桶）和 `[anon:scudo:secondary]`（大块，直接 mmap）。`primary_reserve` 是预留的虚拟地址空间。

dumpsys 额外报告了 Heap Size/Alloc/Free 三列，这些数据来自 `mallinfo()` 系统调用，反映 Scudo 分配器内部的使用情况：
```
Heap Size = 41440 KB  (Scudo 管理的总虚拟地址)
Heap Alloc = 28648 KB (实际分配给应用的)
Heap Free  =  8907 KB (Scudo 内部空闲块)
```

---

#### 8.2.2 Dalvik Heap (PSS = 30460 KB) ✅ 精确匹配

**匹配规则**: 映射名称包含特定的 ART 堆空间关键字

**showmap 对应条目**:
```
showmap 映射名称                              VSS(KB)    PSS(KB)  Private_Dirty  Private_Clean
────────────────────────────────────────────────────────────────────────────────────────────────
[anon:dalvik-main space]         (0x02000000)  196608     25108       25108            0
[anon:dalvik-main space]      (0x721b800000)  196608         0           0            0
[anon:dalvik-free list large object space]     196608       159          80           56
[anon:dalvik-zygote space]                       6708      5021         444         4468
[anon:dalvik-non moving space] (4条合计)        58828       172         172            0
────────────────────────────────────────────────────────────────────────────────────────────────
合计                                                      30460       25804         4524
dumpsys meminfo 报告                                      30460       25804         4524  ← 完全一致
```

**关键说明**:

| showmap 条目 | ART Space | 解释 |
|---|---|---|
| `dalvik-main space` (低地址 0x02000000) | Main Space (活跃) | 应用 Java 对象的主要分配区，192 MB 虚拟保留，实际使用 ~25 MB |
| `dalvik-main space` (高地址 0x721b800000) | Main Space (备份) | CMC GC 的备份空间，`main_space_backup_`，未使用 |
| `dalvik-free list large object space` | LargeObjectSpace | 大于 12 KB 的基本类型数组，使用 FreeListSpace 实现 |
| `dalvik-zygote space` | ZygoteSpace | Zygote fork 前的冻结对象，大量 COW 共享 |
| `dalvik-non moving space` | Non-Moving Space | Class、ArtMethod 等不可移动对象，仅使用了 172 KB |

dumpsys 额外报告的 Heap Size/Alloc/Free：
```
Heap Size = 33102 KB  (Main Space 的当前增长上限 growth_limit_)
Heap Alloc = 24910 KB (Java 堆中已分配对象的总字节 num_bytes_allocated_)
Heap Free  =  8192 KB (Main Space 中未使用的空闲空间)
```

---

#### 8.2.3 Dalvik Other (PSS = 12308 KB)

**匹配规则**: 映射名称包含 `dalvik-` 但不匹配 Dalvik Heap 的关键字，且不以 `.art` 结尾

这是一个"兜底"类别，包含 ART 运行时的所有辅助数据结构：

**showmap 对应条目**:
```
子类别                                        showmap 映射名称                                    PSS(KB)
──────────────────────────────────────────────────────────────────────────────────────────────────────────
JIT 代码缓存       [anon_shmem:dalvik-jit-code-cache]                                               542
                   [anon_shmem:dalvik-zygote-jit-code-cache]                                          0
                   /memfd:jit-cache (deleted) [低地址 + 高地址]                                    ~1114
                   /memfd:jit-zygote-cache (deleted)                                                   0
LinearAlloc        [anon:dalvik-LinearAlloc] (多条)                                                5488
                   [anon:dalvik-Pre-zygote-LinearAlloc] (多条)                                      792
App Image (截断)   [anon:dalvik-/.../SystemUI.ar] (名称被截断，不匹配 .art)                        4312
Card Table         [anon:dalvik-card table]                                                           80
Bitmaps            [anon:dalvik-bump-pointer space live bitmap]                                      356
                   [anon:dalvik-allocspace zygote / non moving space mark-bitmap 0]                   54
                   [anon:dalvik-allocspace non moving space live-bitmap 1]                              4
                   [anon:dalvik-Concurrent Mark Compact live words bitmap]                              0
                   [anon:dalvik-large marked objects]                                                   4
                   [anon:dalvik-mod union bitmap]                                                       4
Stacks/Buffers     [anon:dalvik-live stack]                                                            4
                   [anon:dalvik-allocation stack]                                                       0
                   [anon:dalvik-mark stack]                                                             0
CMC 专用           [anon:dalvik-Concurrent mark-compact compaction buffers]                            0
                   [anon:dalvik-Concurrent mark-compact chunk-info vector]                            28
引用表             [anon:dalvik-indirect ref table] (多条)                                            12
                   [anon:dalvik-local ref table] (多条)                                               48
其他               [anon:dalvik-Boot image reservation] (多条)                                         0
                   [anon:dalvik-Sentinel fault page]                                                   0
                   [anon:dalvik-CompilerMetadata]                                                       0
──────────────────────────────────────────────────────────────────────────────────────────────────────────
合计 (大约)                                                                                      ~12308
```

**重要说明 — App Image 的分类陷阱**:

App Image 条目 `[anon:dalvik-/data/user_de/0/com.android.systemui/cache/oat_primary/arm64/SystemUI.ar]` 的映射名称被内核截断（`prctl(PR_SET_VMA)` 的名称长度有限），末尾是 `.ar` 而非 `.art`。因此它**不匹配** `.art mmap` 的规则，而是落入 **Dalvik Other** 类别。这是一个容易让人困惑的点——在 ART 内部它属于 ImageSpace，但在 dumpsys meminfo 中它被归为 Dalvik Other。

---

#### 8.2.4 .art mmap (PSS = 4613 KB)

**匹配规则**: 映射名称以 `.art` 结尾（包含匿名映射 `[anon:dalvik-*.art]` 和文件映射 `*.art`）

**showmap 对应条目**:
```
showmap 映射名称                                                    PSS(KB)  类型
──────────────────────────────────────────────────────────────────────────────────────
[anon:dalvik-/system/framework/boot.art]                              411   Boot Image (匿名)
[anon:dalvik-/system/framework/boot-core-libart.art]                   43
[anon:dalvik-/system/framework/boot-okhttp.art]                         7
[anon:dalvik-/system/framework/boot-bouncycastle.art]                  70
[anon:dalvik-/system/framework/boot-apache-xml.art]                     4
[anon:dalvik-/system/framework/boot-framework.art]                   1701   (最大)
[anon:dalvik-/system/framework/boot-framework-graphics.art]             4
[anon:dalvik-/system/framework/boot-framework-location.art]             4
[anon:dalvik-/system/framework/boot-ext.art]                           10
[anon:dalvik-/system/framework/boot-telephony-common.art]              99
[anon:dalvik-/system/framework/boot-voip-common.art]                   48
[anon:dalvik-/system/framework/boot-ims-common.art]                    15
... (其他厂商 boot image)                                              ~32
[anon:dalvik-/system/framework/boot-core-icu4j.art]                   163
[anon:dalvik-/system/framework/boot-framework-adservices.art]        1883
/system/framework/arm64/boot*.art (文件映射, 多条)                      ~60   Boot Image (文件)
/data/.../SystemUI.art (deleted) (文件映射)                              36   App Image (文件)
──────────────────────────────────────────────────────────────────────────────────────
合计 (大约)                                                          ~4613
```

**说明**: Boot Image Space 的数据在 showmap 中有两种表现形式：
1. **匿名映射 `[anon:dalvik-*.art]`**: 这是 ART 从 `.art` 文件加载后创建的堆内存，存放反序列化的 Java 对象。是 .art mmap 的**主要组成**
2. **文件映射 `*.art`**: 高地址处的小型只读映射，通常是 `.art` 文件头部的 symbol table 或 relocation 信息

---

#### 8.2.5 .oat mmap (PSS = 1269 KB)

**匹配规则**: 映射名称以 `.oat` 结尾

**showmap 对应条目**:
```
showmap 映射名称                                       PSS(KB)  说明
────────────────────────────────────────────────────────────────────────
/system/framework/arm64/boot.oat (2段)                   138    核心库 OAT
/system/framework/arm64/boot-core-libart.oat (2段)        12
/system/framework/arm64/boot-framework.oat (2段)        1019    最大 OAT (编译码)
/system/framework/arm64/boot-core-icu4j.oat (2段)         90
/system/framework/arm64/boot-framework-adservices.oat       4
... (其他 boot OAT)                                        ~6
────────────────────────────────────────────────────────────────────────
合计                                                     1269
```

**说明**: 每个 OAT 文件通常产生 2 个 showmap 条目：
- 第一段: ELF 头 + `.rodata` (只读数据段，权限 `r--`)
- 第二段: `.text` (可执行代码段，权限 `r-x`)
- OAT 文件在所有进程间只读共享，因此 PSS 远小于 RSS

---

#### 8.2.6 .so mmap (PSS = 10448 KB)

**匹配规则**: 映射名称以 `.so` 结尾

**showmap 对应条目** (主要贡献者):
```
showmap 映射名称                                       PSS(KB)
────────────────────────────────────────────────────────────────
/vendor/lib64/egl/qogirl6/libGLES_mali.so (多段)         3280   GPU 驱动 (最大)
/system/lib64/libhwui.so                                   800+  渲染引擎
/system/lib64/libandroid_runtime.so                        500+  Android Runtime
/apex/com.android.art/lib64/libart.so                      400+  ART 虚拟机
... (几百个共享库)
────────────────────────────────────────────────────────────────
合计                                                     10448
```

**说明**: 每个 `.so` 文件通常产生 3-6 个 showmap 段：
- `.text` (代码段, r-x): 多进程共享，对 PSS 贡献小
- `.rodata` (只读数据, r--): 多进程共享
- `.data` / `.bss` (可写数据, rw-): 私有，对 PSS 贡献大
- `[bss]` 段: 未初始化全局变量

---

#### 8.2.7 .apk mmap (PSS = 28199 KB)

**匹配规则**: 映射名称以 `.apk` 结尾

**showmap 对应条目**:
```
showmap 映射名称                                                  PSS(KB)
──────────────────────────────────────────────────────────────────────────
/system_ext/priv-app/SystemUI/SystemUI.apk (段1, 代码资源)          2744
/system_ext/priv-app/SystemUI/SystemUI.apk (段2, DEX 代码)         9396
/system/framework/framework-res.apk (资源)                           636
... (其他系统 APK)
──────────────────────────────────────────────────────────────────────────
合计                                                               28199+
```

**说明**: APK 文件通过 mmap 方式加载，主要包含：
- DEX 字节码（在 APK 内的 `classes.dex`）
- 资源文件 (resources.arsc, 图片等)

---

#### 8.2.8 .jar mmap (PSS = 5793 KB)

**匹配规则**: 映射名称以 `.jar` 结尾

**showmap 对应条目**:
```
showmap 映射名称                                                   PSS(KB)
───────────────────────────────────────────────────────────────────────────
/apex/com.android.wifi/javalib/framework-wifi.jar                     152
/apex/com.android.tethering/javalib/framework-connectivity.jar         52
/apex/com.android.telephonycore/javalib/framework-telecom.jar          95
/apex/com.android.media/javalib/updatable-media.jar                    37
... (更多 APEX/系统 jar)
───────────────────────────────────────────────────────────────────────────
合计                                                                  5793
```

---

#### 8.2.9 .dex mmap (PSS = 661 KB)

**匹配规则**: 映射名称以 `.dex` 或 `.vdex` 结尾

**showmap 对应条目**:
```
showmap 映射名称                                                  PSS(KB)
──────────────────────────────────────────────────────────────────────────
/system_ext/priv-app/SystemUI/oat/arm64/SystemUI.vdex                324
/system/framework/boot-framework.vdex                                 19
... (其他 .vdex 文件)
──────────────────────────────────────────────────────────────────────────
合计                                                                 ~661
```

**说明**: `.vdex` 文件包含验证后的 DEX 字节码，是 ART 优化编译流程中的中间产物。

---

#### 8.2.10 Stack (PSS = 2024 KB)

**匹配规则**: 映射名称包含 `stack_and_tls:` 或 `[stack]`

**showmap 对应条目**:
```
showmap 映射名称                       PSS(KB)   说明
──────────────────────────────────────────────────────────
[anon:stack_and_tls:2355]                 24     线程栈
[anon:stack_and_tls:2354]                 16     线程栈
[anon:stack_and_tls:2335]                 12     线程栈
... (约 185 个线程)
──────────────────────────────────────────────────────────
合计                                    ~2024
```

**说明**: 每个线程约 1 MB 栈空间 (guard page 4KB + 栈 ~1020 KB)，实际使用的物理页面通常远小于虚拟保留。

---

#### 8.2.11 EGL mtrack (39544 KB) / GL mtrack (5828 KB)

**数据来源**: **不来自 showmap/smaps**，而是通过 `android.hardware.memtrack` HAL 接口从 GPU 驱动获取

**说明**:
- **EGL mtrack**: EGL surface buffer、render buffer 等图形资源占用的 GPU 内存
- **GL mtrack**: GL texture、shader buffer 等 GPU 资源
- 在 showmap 中，部分 GPU 内存可见为 `/dev/mali0` 映射，但 showmap 显示的 RSS 通常为 0（因为这些内存由 GPU 驱动管理，不体现在 CPU 侧的页表中）
- dumpsys meminfo 通过 Memtrack HAL 获取实际的 GPU 内存用量，这是 showmap 无法反映的

```
showmap 中可见的 GPU 映射 (仅虚拟地址，RSS=0):
/dev/mali0  VSS=17424 KB  RSS=0  PSS=0  ← showmap 看不到实际 GPU 内存用量
```

---

#### 8.2.12 Ashmem (PSS = 100 KB)

**匹配规则**: 映射名称包含 `/dev/ashmem`

**showmap 对应条目**:
```
showmap 映射名称                                     PSS(KB)
──────────────────────────────────────────────────────────────
/dev/ashmem/fontMap (deleted)                            22
/dev/ashmem/MemoryHeapBase (deleted) (多条)              74
/dev/ashmem/MessageQueue (deleted) (多条)                 0
... (其他 ashmem)
──────────────────────────────────────────────────────────────
合计                                                    ~100
```

---

#### 8.2.13 Other dev (PSS = 102 KB)

**匹配规则**: 映射名称包含 `/dev/` 但不是 ashmem

**showmap 对应条目**:
```
showmap 映射名称                              PSS(KB)
──────────────────────────────────────────────────────
/dev/binderfs/binder                             92
/dev/__properties__/* (多条)                     ~10
──────────────────────────────────────────────────────
合计                                            ~102
```

---

#### 8.2.14 Memfd (PSS = 32 KB)

**匹配规则**: 映射名称包含 `/memfd:` 且不被其他规则优先匹配

**showmap 对应条目**:
```
showmap 映射名称                              PSS(KB)  说明
──────────────────────────────────────────────────────────────
/memfd:gralloc_shared_memory (deleted) (多条)     ~32  图形 buffer 共享内存
/memfd:perfetto_shmem (deleted)                     0  性能追踪共享内存
──────────────────────────────────────────────────────────────
合计                                               ~32
```

> **注意**: `/memfd:jit-cache` 和 `/memfd:jit-zygote-cache` 虽然也是 memfd，但因为与 JIT 相关，实际被归入 **Dalvik Other** 类别。

---

#### 8.2.15 .ttf mmap (PSS = 371 KB)

**showmap 对应条目**:
```
showmap 映射名称                           PSS(KB)
──────────────────────────────────────────────────
/system/fonts/Roboto-Regular.ttf              371
/system/fonts/RobotoStatic-Regular.ttf          0
──────────────────────────────────────────────────
合计                                          371
```

---

#### 8.2.16 Other mmap (PSS = 1235 KB)

**匹配规则**: 文件映射但不匹配上述任何文件后缀

包含其他类型的文件映射，如：
- `*.odex` 文件
- 配置文件、数据文件等
- 未被分类的文件映射

---

#### 8.2.17 Unknown (PSS = 1289 KB)

**匹配规则**: 上述所有规则均不匹配的匿名映射

**showmap 对应条目**:
```
showmap 映射名称                       PSS(KB)  说明
──────────────────────────────────────────────────────
[anon] (无名匿名映射, 大量条目)            ~12  通常是线程 guard page 或 mmap 预留
[anon:.bss] (OAT BSS 段)                 ~371  OAT 文件的未初始化数据段
... 其他未识别映射
──────────────────────────────────────────────────────
合计                                     ~1289
```

---

### 8.3 App Summary 与 showmap 的对应

dumpsys meminfo 还提供了一个更简化的 **App Summary** 视图，其计算方式如下：

```
App Summary 项     = dumpsys meminfo 项的组合                          SystemUI 值
──────────────────────────────────────────────────────────────────────────────────
Java Heap          = Dalvik Heap (Private_Dirty)                       25804 KB
                   + .art mmap (Private_Dirty + Private_Clean)       + 3436 KB
                   = 29240 KB                                        → PSS 29240

Native Heap        = Native Heap (Private_Dirty)                     → PSS 27132

Code               = .so (Private_Clean + Private_Dirty)               1224 KB
                   + .jar (Private_Clean + Private_Dirty)            +  408 KB
                   + .apk (Private_Clean + Private_Dirty)            +27096 KB
                   + .dex (Private_Clean + Private_Dirty)            +  624 KB
                   + .oat (Private_Clean + Private_Dirty)            +   88 KB
                   + .vdex 部分
                   = ~29692 KB                                       → PSS 29692

Stack              = Stack (Private_Dirty)                           → PSS  1984

Graphics           = EGL mtrack + GL mtrack                          → PSS 45372

Private Other      = 所有其他 Private_Dirty + Private_Clean          → PSS 17824
                     (Dalvik Other 私有 + Unknown 私有 + Ashmem 等)

System             = TOTAL PSS - 上述所有项之和                      → PSS 23164
                     (即所有 Shared 部分按 PSS 均摊后的值)
```

### 8.4 完整对照汇总表

| dumpsys meminfo 类别 | PSS (KB) | showmap 匹配规则 | 主要 showmap 条目 |
|---|---:|---|---|
| **Native Heap** | 27,563 | `[anon:scudo:*]` | scudo:primary, scudo:secondary |
| **Dalvik Heap** | 30,460 | `dalvik-main/zygote/non-moving/large object space` | main space + zygote space + non-moving space + LOS |
| **Dalvik Other** | 12,308 | `dalvik-*` (其余) | LinearAlloc, JIT cache, card table, bitmaps, stacks, 截断的 App Image |
| **Stack** | 2,024 | `stack_and_tls:*` | 约 185 个线程栈 |
| **Ashmem** | 100 | `/dev/ashmem/*` | fontMap, MemoryHeapBase, MessageQueue |
| **Other dev** | 102 | `/dev/*` (非 ashmem) | binder, properties |
| **.so mmap** | 10,448 | `*.so` | libGLES_mali, libhwui, libart 等 |
| **.jar mmap** | 5,793 | `*.jar` | framework-wifi.jar 等 APEX jar |
| **.apk mmap** | 28,199 | `*.apk` | SystemUI.apk, framework-res.apk |
| **.ttf mmap** | 371 | `*.ttf` | Roboto-Regular.ttf |
| **.dex mmap** | 661 | `*.dex` / `*.vdex` | SystemUI.vdex, boot-framework.vdex |
| **.oat mmap** | 1,269 | `*.oat` | boot*.oat (AOT 编译机器码) |
| **.art mmap** | 4,613 | `*.art` (含 anon) | boot*.art (预编译堆快照) |
| **Other mmap** | 1,235 | 其他文件映射 | 杂项文件映射 |
| **EGL mtrack** | 39,544 | GPU Memtrack HAL | **showmap 中不可见** |
| **GL mtrack** | 5,828 | GPU Memtrack HAL | **showmap 中不可见** |
| **Memfd** | 32 | `/memfd:*` | gralloc_shared_memory |
| **Unknown** | 1,289 | 未匹配的匿名映射 | [anon], [anon:.bss] |
| **TOTAL** | **174,408** | | |

### 8.5 关键差异与注意事项

1. **EGL/GL mtrack 在 showmap 中不可见**: 这是 dumpsys meminfo 与 showmap 最大的差异。dumpsys 通过 Memtrack HAL 获取 GPU 内存数据（本例中 45 MB），showmap 无法反映

2. **App Image 的分类陷阱**: 当 App Image 路径过长被内核截断时（如 `SystemUI.ar` 而非 `SystemUI.art`），该条目不会被归为 `.art mmap`，而是落入 **Dalvik Other**

3. **JIT memfd 的归属**: `/memfd:jit-cache` 虽然是 memfd 类型，但因为与 JIT 关联，被归入 **Dalvik Other** 而非 **Memfd**

4. **OAT .bss 段的归属**: OAT 文件的 `[anon:.bss]` 段不包含 `dalvik-` 前缀，因此被归入 **Unknown** 而非 Dalvik Other

5. **Dalvik Heap 的 Heap Size**: dumpsys 报告的 Heap Size (33102 KB) 反映的是 `growth_limit_`（当前允许增长到的上限），而非 showmap 中 Main Space 的 VSS (196608 KB = capacity_)

---

## 九、Heap Space 创建与初始化流程图

本章为每个 Heap Space 绘制详细的创建和初始化流程图，基于 `runtime/gc/heap.cc` 中 `Heap::Heap()` 构造函数和 `Heap::PreZygoteFork()` 的源码。

### 9.1 Heap 总体初始化主流程

```
Heap::Heap() 构造函数  [heap.cc:275-822]
│
├── [1] 成员变量初始化 (L317-435)
│   ├── 设置 foreground/background collector type
│   ├── capacity_, growth_limit_, initial_heap_size_ 赋值
│   ├── target_footprint_ = initial_size
│   └── concurrent_start_bytes_ = MAX (暂不触发并发 GC)
│
├── [2] GC 类型验证 (L440-461)
│   ├── userfaultfd → 必须 CMC
│   ├── read barrier → 必须 CC
│   └── 前后台 GC 移动性一致性检查
│
├── [3] Bitmap 容器创建 (L477-478)
│   ├── live_bitmap_ = new HeapBitmap
│   └── mark_bitmap_ = new HeapBitmap
│
├── [4] 判断是否需要独立 Non-Moving Space (L492-494)
│   │   separate_non_moving_space = is_zygote
│   │       || support_homogeneous_compaction
│   │       || IsMovingGc(foreground)
│   │       || IsMovingGc(background)
│   │
│   ├── YES → heap_reservation_size = non_moving_space_capacity
│   └── NO  → heap_reservation_size = 0 (或 capacity_ for zygote non-CC)
│
├── [5] 加载 Boot Image Space (L509-553)  ← 详见 9.2
│
├── [6] 创建 Non-Moving Space (L574-648)  ← 详见 9.3
│
├── [7] 创建 MemMap (L598-628)
│   ├── 非 CC → MapAnonymousPreferredAddress 创建 main_mem_map_1
│   ├── 需要备份 → 再创建 main_mem_map_2
│   └── CC → 跳过 (后续直接创建 RegionSpace)
│
├── [8] 按 GC 类型创建主空间 (L650-696)  ← 详见 9.4
│   ├── CC  → RegionSpace
│   ├── CMC/SS → BumpPointerSpace
│   └── MS/CMS → MallocSpace (RosAlloc 或 DlMalloc)
│
├── [9] 创建 Large Object Space (L700-713)  ← 详见 9.5
│
├── [10] 计算堆边界 & 创建 Card Table (L714-738)  ← 详见 9.7
│
├── [11] 创建 Mod-Union Tables (L740-754)
│   ├── 为每个 Image Space 创建 ModUnionTableToZygoteAllocspace
│   └── 为 Non-Moving Space 创建 RememberedSet (if Semi-Space)
│
├── [12] 创建辅助栈 (L757-764)
│   ├── mark_stack_ (标记栈)
│   ├── allocation_stack_ (分配栈)
│   └── live_stack_ (存活栈)
│
├── [13] 创建 GC Collectors (L783)  ← 详见 9.8
│
├── [14] 验证 Image-NonMoving 连续性 (L784-802)
│   └── CheckNoGaps(first_image_space, non_moving_space)
│
└── [15] 完成初始化
    ├── Perfetto heap profiler 初始化
    └── GC stress mode 设置
```

---

### 9.2 Boot Image Space 加载流程

```
ImageSpace::LoadBootImage()  [image_space.cc]
│
├── 输入: boot_class_path, image_file_names, image_instruction_set
│         heap_reservation_size (预留给后续空间的大小)
│
├── [1] 解析 image location 参数
│   ├── 支持格式: 显式路径 / 相对路径 / 通配符
│   └── 支持编译配置: boot.art!/path/profile.prof
│
├── [2] 遍历每个 BCP 组件
│   │
│   ├── [2a] 尝试加载已有镜像
│   │   ├── 查找 .art 文件 (磁盘 / 内存)
│   │   ├── 验证 APEX 版本兼容性
│   │   ├── 校验 checksum
│   │   └── 检查是否过期
│   │
│   ├── [2b] .art 文件存在且有效?
│   │   ├── YES ─→ [2c] 映射 .art 文件
│   │   │         ├── MemMap::MapFileAtAddress(image_reservation)
│   │   │         ├── 如果压缩 → LZ4 解压到匿名内存
│   │   │         ├── 创建 ImageSpace 对象
│   │   │         ├── 设置 live_bitmap = mark_bitmap
│   │   │         └── GcRetentionPolicy = kNeverCollect
│   │   │
│   │   └── NO ──→ [2d] 尝试 in-memory 编译 (dex2oat)
│   │             ├── AllowInMemoryCompilation() == true?
│   │             ├── YES → fork dex2oat 子进程编译
│   │             └── NO  → 跳过此组件
│   │
│   ├── [2e] 加载配套 .oat 文件
│   │   ├── 解析 ELF 头
│   │   ├── 映射 PT_LOAD 段 (.text r-x, .rodata r--)
│   │   ├── 映射 .bss 段 (匿名 rw-)
│   │   └── 将 OatFile 关联到 ImageSpace
│   │
│   └── [2f] 注册 Boot Image Reservation
│       └── 在 .art 和 .oat 之间插入地址保留 [anon:dalvik-Boot image reservation]
│
├── [3] 输出
│   ├── boot_image_spaces (vector<ImageSpace*>)
│   └── heap_reservation (紧跟在最后一个 OAT 文件之后的 MemMap)
│
└── [4] 回到 Heap 构造
    ├── request_begin = 最后一个 OAT 文件的末尾
    ├── 将所有 ImageSpace 加入 continuous_spaces_
    ├── 记录 boot_images_start_address_ 和 boot_images_size_
    └── 验证所有 Boot Image 地址连续 (VerifyBootImagesContiguity)

                        内存布局示意
    ┌─────────┬─────────┬─────────┬─────────┬──────────────┐
    │boot.art │boot.oat │.bss│rsv │boot-XX.art│boot-XX.oat│...│
    └─────────┴─────────┴─────────┴─────────┴──────────────┘
    ^                                                       ^
    boot_images_start_address_                     request_begin
                                                  (= heap_reservation.Begin)
```

---

### 9.3 Non-Moving Space 创建流程

```
Non-Moving Space 创建  [heap.cc:574-648]
│
├── 前提条件: separate_non_moving_space == true
│
├── [1] 确定空间名称 (L579)
│   ├── is_zygote? → 名称 = "zygote space"
│   └── 非 zygote  → 名称 = "non moving space"
│
├── [2] 分配 MemMap (L583-589)
│   │
│   ├── Boot Image 已加载? (heap_reservation.IsValid())
│   │   ├── YES → heap_reservation.RemapAtEnd()
│   │   │         从 heap_reservation 中切出
│   │   │         non_moving_space_capacity 大小的区域
│   │   │         (紧跟 Boot Image 之后, 保证无间隙)
│   │   │
│   │   └── NO  → MapAnonymousPreferredAddress()
│   │             尝试在 request_begin 映射
│   │             失败则由系统选择地址
│   │
│   └── 得到 non_moving_space_mem_map (默认 64 MB)
│
├── [3] 创建 DlMallocSpace (L637-643)
│   │   DlMallocSpace::CreateFromMemMap(
│   │       mem_map,
│   │       name = "zygote / non moving space",
│   │       starting_size = GetDefaultStartingSize(),
│   │       initial_size,
│   │       growth_limit = size,
│   │       capacity = size,
│   │       can_move_objects = false        ← 关键: 不可移动
│   │   )
│   │
│   ├── 内部: 创建 dlmalloc mspace
│   ├── 内部: 创建 live bitmap 和 mark bitmap
│   └── 内部: 设置 GcRetentionPolicy = kAlwaysCollect
│
├── [4] 设置 footprint limit (L646)
│   └── SetFootprintLimit(Capacity()) → 允许使用全部容量
│
├── [5] 添加到 Heap (L647)
│   └── AddSpace(non_moving_space_)
│       ├── 加入 continuous_spaces_ (按 Begin() 排序)
│       ├── live_bitmap_ 注册
│       └── mark_bitmap_ 注册
│
└── [6] 更新 request_begin (L593-595)
    └── 如果 non_moving_space 在 kPreferredAllocSpaceBegin
        则 request_begin = non_moving_space.End()
        否则 request_begin = kPreferredAllocSpaceBegin
```

---

### 9.4 主分配空间创建流程 (按 GC 类型分三路)

#### 9.4.1 CC GC → RegionSpace

```
RegionSpace 创建  [heap.cc:650-658, region_space.cc:50-148]
│
├── [1] 创建 MemMap (region_space.cc:50-95)
│   │   RegionSpace::CreateMemMap(
│   │       name = "region space",
│   │       capacity = capacity_ * 2,      ← 2倍容量, 用于 GC 疏散
│   │       requested_begin = request_begin
│   │   )
│   │
│   ├── [1a] MapAnonymous(capacity + kRegionSize)
│   │         多申请一个 Region 用于对齐
│   │         PROT_READ | PROT_WRITE, low_4gb=true
│   │
│   ├── [1b] 对齐到 kRegionSize (256 KB) 边界
│   │   ├── 已对齐? → 尾部截断 kRegionSize
│   │   └── 未对齐? → AlignBy(kRegionSize) 两端对齐
│   │
│   └── [1c] 最终: 对齐的 capacity 大小的 MemMap
│
├── [2] 构造 RegionSpace (region_space.cc:102-148)
│   │   RegionSpace::Create(name, mem_map, use_generational_cc)
│   │
│   ├── [2a] 计算 Region 数量
│   │         num_regions_ = mem_map.Size() / kRegionSize
│   │         例: 512MB / 256KB = 2048 个 Region
│   │
│   ├── [2b] 初始化 Region 数组
│   │         regions_ = new Region[num_regions_]
│   │         for each region:
│   │             Init(index, begin, end)
│   │             标记为 kRegionStateFree
│   │
│   ├── [2c] 创建 mark bitmap
│   │         ContinuousSpaceBitmap::Create("region space live bitmap")
│   │
│   ├── [2d] 初始化哨兵 Region (full_region_)
│   │         状态 = Allocated 且已满, 分配返回 nullptr
│   │         current_region_ 指向 full_region_ (初始无可用 Region)
│   │
│   └── [2e] Protect() 保护整个区域
│
└── [3] AddSpace(region_space_)

                     RegionSpace 内部布局
    ┌──────┬──────┬──────┬──────┬─ ─ ─ ─┬──────┐
    │Reg 0 │Reg 1 │Reg 2 │Reg 3 │  ...  │Reg N │
    │256KB │256KB │256KB │256KB │       │256KB │
    │Free  │Free  │Free  │Free  │       │Free  │
    └──────┴──────┴──────┴──────┴─ ─ ─ ─┴──────┘
    ^                                           ^
    mem_map.Begin()                    mem_map.End()
    (对齐到 256KB)                  (= Begin + capacity * 2)
```

#### 9.4.2 CMC/SS GC → BumpPointerSpace

```
BumpPointerSpace 创建  [heap.cc:659-674]
│
├── [1] 创建 bump_pointer_space_ (L663-666)
│   │   BumpPointerSpace::CreateFromMemMap(
│   │       "Bump pointer space 1",
│   │       main_mem_map_1              ← 在步骤 [7] 中已创建
│   │   )
│   │
│   ├── 内部: end_ = begin_ (初始为空)
│   ├── 内部: growth_limit_ = mem_map.Size()
│   └── AddSpace(bump_pointer_space_)
│
├── [2] 是否需要 temp_space_? (L669)
│   │
│   ├── CMC (kCollectorTypeCMC)?
│   │   └── NO → CMC 自行管理临时空间, 跳过
│   │
│   └── SS/其他移动 GC?
│       └── YES → 创建 temp_space_ (L670-673)
│                 BumpPointerSpace::CreateFromMemMap(
│                     "Bump pointer space 2",
│                     main_mem_map_2
│                 )
│                 AddSpace(temp_space_)
│
└── 结果: 1 或 2 个 BumpPointerSpace

    Space 1 (bump_pointer_space_)    Space 2 (temp_space_)
    ┌─────────────────────────┐     ┌─────────────────────────┐
    │         capacity_        │     │         capacity_        │
    │  ← end_ 向右增长 →       │     │  (GC 时的复制目标)       │
    └─────────────────────────┘     └─────────────────────────┘
```

#### 9.4.3 MS/CMS GC → MallocSpace

```
MallocSpace 创建  [heap.cc:676-695]
│
├── [1] CreateMainMallocSpace (L677)
│   │   Heap::CreateMainMallocSpace(
│   │       main_mem_map_1,
│   │       initial_size,
│   │       growth_limit,
│   │       capacity_
│   │   )
│   │
│   ├── [1a] kUseRosAlloc == true? (编译期常量)
│   │   ├── YES → RosAllocSpace::CreateFromMemMap()
│   │   │         ├── 创建 RosAlloc 实例
│   │   │         ├── 初始化 size-class runs
│   │   │         ├── 支持 TLAB 无锁分配
│   │   │         └── rosalloc_space_ = 新空间
│   │   │
│   │   └── NO  → DlMallocSpace::CreateFromMemMap()
│   │             ├── 创建 dlmalloc mspace
│   │             └── dlmalloc_space_ = 新空间
│   │
│   ├── [1b] main_space_ = 新创建的空间
│   │         can_move_objects 取决于 separate_non_moving_space
│   │
│   └── [1c] 设置 FootprintLimit
│
├── [2] AddSpace(main_space_) (L679)
│
├── [3] 是否需要 non_moving_space_? (L680-683)
│   ├── separate_non_moving_space == false?
│   │   └── non_moving_space_ = main_space_ (共用同一空间)
│   └── 已在步骤 [6] 创建, 跳过
│
└── [4] 是否需要 backup space? (L684-695)
    ├── support_homogeneous_compaction?
    │   └── YES → CreateMallocSpaceFromMemMap(main_mem_map_2)
    │             main_space_backup_ = 新空间
    │             AddSpace → 后续 RemoveSpace (仅计算堆边界)
    └── NO → 跳过
```

---

### 9.5 Large Object Space 创建流程

```
Large Object Space 创建  [heap.cc:700-713]
│
├── 输入: large_object_space_type (参数)
│         large_object_threshold (默认 12 KB)
│
├── large_object_space_type 判断
│   │
│   ├── kFreeList (默认)?
│   │   └── FreeListSpace::Create("free list large object space", capacity_)
│   │       ├── MapAnonymous(capacity_, PROT_READ | PROT_WRITE)
│   │       ├── 初始化 AllocationInfo 数组 (per-page 元数据)
│   │       ├── 初始化空闲块链表 (std::set 排序)
│   │       ├── 初始 free block = 整个空间
│   │       └── 创建 LargeObjectBitmap (live + mark)
│   │
│   ├── kMap?
│   │   └── LargeObjectMapSpace::Create("mem map large object space")
│   │       ├── 不预分配任何内存
│   │       ├── 每次分配调用独立 mmap()
│   │       └── 使用 AllocationTrackingSafeMap 跟踪
│   │
│   └── kDisabled?
│       ├── large_object_threshold_ = MAX (禁用大对象空间)
│       └── large_object_space_ = nullptr
│
└── AddSpace(large_object_space_)
    └── 加入 discontinuous_spaces_ (非连续空间)

    FreeListSpace 内部布局:
    ┌──────────────────────────────────────────────┐
    │   AllocationInfo[] 元数据  │  对象数据区域      │
    │   ┌────┬────┬────┐       ┌────────────────┐   │
    │   │AI 0│AI 1│... │       │ free block     │   │
    │   │size│size│    │       │ (best-fit 分配) │   │
    │   └────┴────┴────┘       └────────────────┘   │
    └──────────────────────────────────────────────┘
```

---

### 9.6 Zygote Space 创建流程 (PreZygoteFork 时)

Zygote Space **不在 Heap 构造函数中创建**，而是在 Zygote 进程即将 fork 子进程前，通过 `Heap::PreZygoteFork()` 创建。

```
Heap::PreZygoteFork()  [heap.cc:2508-2676]
│
├── [1] 前置 GC (L2512)
│   └── CollectGarbageInternal(kGcTypeFull)
│       清理不可达对象，优化后续压缩
│
├── [2] Trim non_moving_space_ (L2515)
│   └── 释放尾部未使用的页面
│
├── [3] 运行时准备 (L2526-2530)
│   ├── SetupLinearAllocForPostZygoteFork()  ← 切换 LinearAlloc 池
│   ├── InternTable::AddNewTable()            ← 创建 post-zygote intern table
│   └── ClassLinker::MoveClassTableToPreZygote() ← 冻结类表
│
├── [4] Zygote 压缩 (kCompactZygote) (L2536-2596)
│   │
│   ├── [4a] 创建临时 BumpPointerSpace 作为压缩目标
│   │         target_space("zygote bump space",
│   │                      non_moving_space_->End(),
│   │                      non_moving_space_->Limit())
│   │
│   ├── [4b] 确定压缩源空间
│   │   ├── CC  → region_space_
│   │   ├── CMC → bump_pointer_space_
│   │   └── 其他 → main_space_
│   │
│   ├── [4c] ZygoteCompactingCollector::Run()
│   │         将源空间中的活跃对象复制到 target_space
│   │         消除碎片，紧凑排列
│   │
│   ├── [4d] 清理源空间
│   │   ├── main_space? → madvise(DONTNEED) + 重建 MallocSpace
│   │   ├── CC?         → 清除 region_space mark bitmap
│   │   └── CMC?        → ResetGenerationalState()
│   │
│   └── [4e] 更新 non_moving_space_ 边界
│             SetEnd(target_space.End())
│             SetLimit(target_space.Limit())
│
├── [5] 切换 collector (L2598)
│   └── ChangeCollector(foreground_collector_type_)
│
├── [6] 创建 Zygote Space (L2600-2628)
│   │
│   │   old_alloc_space = non_moving_space_
│   │   RemoveSpace(old_alloc_space)
│   │
│   ├── [6a] old_alloc_space->CreateZygoteSpace()  [malloc_space.cc]
│   │   │
│   │   │   MallocSpace::CreateZygoteSpace(name, low_memory_mode, &non_moving_space)
│   │   │
│   │   ├── 将当前空间已使用部分 → 转为 ZygoteSpace
│   │   │   ├── ZygoteSpace::Create(mem_map, used_size, objects_allocated)
│   │   │   ├── GcRetentionPolicy = kFullCollect
│   │   │   └── CanMoveObjects = false
│   │   │
│   │   └── 将当前空间剩余部分 → 创建新的 MallocSpace
│   │       ├── 作为新的 non_moving_space_
│   │       └── CanMoveObjects = false
│   │
│   │        ┌────────────────────┬─────────────────────┐
│   │   之前: │    non_moving_space_ (整个空间)            │
│   │        └────────────────────┴─────────────────────┘
│   │                    ↓ CreateZygoteSpace() ↓
│   │        ┌────────────────────┬─────────────────────┐
│   │   之后: │   zygote_space_     │  non_moving_space_   │
│   │        │   (已用部分,冻结)    │  (剩余部分,可分配)    │
│   │        └────────────────────┴─────────────────────┘
│   │
│   ├── [6b] AddSpace(zygote_space_)
│   ├── [6c] AddSpace(non_moving_space_)
│   └── [6d] non_moving_space_->SetFootprintLimit(Capacity())
│
├── [7] 设置 Mark Bit (L2629-2635)
│   ├── kUseBakerReadBarrier?
│   │   └── zygote_space_->SetMarkBitInLiveObjects()
│   │       预设所有对象的 mark bit, 避免 GC 时弄脏 COW 共享页
│   └── 否则跳过
│
├── [8] 创建 Zygote Mod-Union Table (L2638-2665)
│   ├── new ModUnionTableCardCache("zygote space mod-union table")
│   ├── CC/CMC → ProcessCards() + ClearTable()
│   │            并清除所有 image space 的 mod-union table
│   └── 其他   → SetCards() (标记所有卡片)
│
└── [9] 标记大对象为 Zygote 对象 (L2666)
    └── large_object_space_->SetAllLargeObjectsAsZygoteObjects()
```

---

### 9.7 辅助数据结构初始化流程

```
辅助数据结构创建  [heap.cc:714-764]
│
├── [1] 计算堆边界 (L717-719)
│   │   heap_begin = continuous_spaces_.front()->Begin()  ← 最低地址空间
│   │   heap_end   = continuous_spaces_.back()->Limit()   ← 最高地址空间
│   │   heap_capacity = heap_end - heap_begin
│   │
│   └── continuous_spaces_ 按 Begin() 地址升序排列
│
├── [2] 移除 backup space (L722-724)
│   └── 仅保留 main_space_, backup 只用于计算边界
│
├── [3] 创建 Card Table (L732-735)
│   │   CardTable::Create(
│   │       begin = 4 KB,              ← kMinHeapAddress (内核保留区)
│   │       size  = 4 GB - 4 KB        ← 覆盖整个低 4GB
│   │   )
│   │
│   ├── 每个 Card = 1024 字节堆区域 (kCardSize = 1 << 10)
│   ├── Card Table 大小 ≈ 4 MB
│   ├── MapAnonymous(card_count + 256, PROT_READ | PROT_WRITE)
│   │   (+256 用于 biased_begin 对齐优化)
│   ├── biased_begin 低字节 = kCardDirty (0x70)
│   │   → JIT 生成写屏障代码时可省去立即数加载
│   └── 初始状态: 所有 Card = kCardClean (0x00)
│
│       Card Table 覆盖范围:
│       ┌─────────────────────────────────────────┐
│       │  4 KB                              4 GB  │
│       │  ├──────────── Card Table ──────────────┤  │
│       │  │ 1 byte per 1024 bytes of heap       │  │
│       │  │ Total: ~4 MB for 4 GB coverage      │  │
│       └─────────────────────────────────────────┘
│
├── [4] 创建 Read Barrier Table (L736-739)
│   │   仅 CC + kUseTableLookupReadBarrier 时创建
│   │   new ReadBarrierTable()
│   │
│   ├── 每个 Region (256 KB) 对应 1 byte
│   ├── 4 GB / 256 KB = 16384 bytes
│   └── 0x01 = 需要读屏障慢路径, 0x00 = 快速路径
│
├── [5] 创建 Image Mod-Union Tables (L740-749)
│   │   for each boot_image_space:
│   │       new ModUnionTableToZygoteAllocspace(image_space)
│   │       AddModUnionTable()
│   │
│   └── 跟踪 Image Space → 其他空间的跨空间引用
│
├── [6] 创建 Non-Moving RememberedSet (L750-755)
│   │   仅 Semi-Space GC + non_moving != main 时
│   │   new RememberedSet(non_moving_space_)
│   │
│   └── 跟踪 Non-Moving Space 中的跨代引用
│
├── [7] 创建对象栈 (L757-764)
│   │
│   ├── mark_stack_ = ObjectStack::Create("mark stack")
│   │   大小: kDefaultMarkStackSize
│   │   用途: GC 标记阶段的工作队列
│   │
│   ├── allocation_stack_ = ObjectStack::Create("allocation stack")
│   │   大小: max_allocation_stack_size_ + kAllocationStackReserveSize
│   │   用途: 记录两次 GC 之间新分配的对象
│   │
│   └── live_stack_ = ObjectStack::Create("live stack")
│       大小: 同 allocation_stack_
│       用途: 记录上次 GC 后的存活对象
│
└── 所有栈通过 MemMap::MapAnonymous() 分配

      对象栈结构:
      ┌──────────────────────────────────┐
      │  StackReference<Object>[] 数组    │
      │  Begin ──→ ... ──→ End           │
      │  (每个元素 = 1 个对象引用)         │
      └──────────────────────────────────┘
```

---

### 9.8 GC Collectors 创建流程

```
Heap::CreateGarbageCollectors()  [heap.cc:824-879]
│
├── [1] Mark-Sweep 系列 (L827-833)
│   │   条件: MayUseCollector(CMS) 或 MayUseCollector(MS)
│   │
│   │   for concurrent in [false, true]:
│   │
│   ├── new MarkSweep(heap, concurrent)
│   │   └── 全堆标记-清除
│   ├── new PartialMarkSweep(heap, concurrent)
│   │   └── 部分标记-清除 (跳过 Zygote/Image space)
│   └── new StickyMarkSweep(heap, concurrent)
│       └── 粘性标记-清除 (只回收上次 GC 后分配的)
│
├── [2] Semi-Space / Homogeneous Compaction (L835-840)
│   │   条件: MayUseCollector(SS) 或 use_homogeneous_compaction
│   │
│   └── semi_space_collector_ = new SemiSpace(heap)
│       └── 半空间复制收集器
│
├── [3] Concurrent Mark Compact (L841-848)
│   │   条件: MayUseCollector(CMC)
│   │
│   ├── mark_compact_ = new MarkCompact(heap)
│   │   └── 并发标记-压缩 (使用 userfaultfd)
│   └── use_generational_gc_?
│       └── young_mark_compact_ = new YoungMarkCompact(heap, mark_compact_)
│
├── [4] Concurrent Copying (L849-877)
│   │   条件: MayUseCollector(CC)
│   │
│   ├── concurrent_copying_collector_ = new ConcurrentCopying(
│   │       heap, young_gen=false, use_generational_gc_)
│   │
│   ├── use_generational_gc_?
│   │   └── young_concurrent_copying_collector_ = new ConcurrentCopying(
│   │           heap, young_gen=true, use_generational_gc_)
│   │
│   ├── active_concurrent_copying_collector_ = concurrent_copying_collector_
│   │
│   ├── SetRegionSpace(region_space_) ← 关联 RegionSpace
│   │
│   └── use_generational_gc_?
│       └── CreateInterRegionRefBitmaps() ← 跨 Region 引用追踪
│
└── 所有 collector 加入 garbage_collectors_ 列表
```

---

### 9.9 完整时序总览

将所有步骤按执行顺序整合：

```
时间 ──────────────────────────────────────────────────────────────────→

Heap::Heap() 构造函数
│
│  ┌─── Phase 1: 环境准备 ───┐
│  │ 成员初始化               │
│  │ GC 类型验证              │
│  │ HeapBitmap 创建          │
│  │ 判断 separate_non_moving │
│  └─────────────────────────┘
│
│  ┌─── Phase 2: Image 加载 ─┐
│  │ LoadBootImage()          │
│  │ ├ .art mmap 映射         │
│  │ ├ .oat ELF 映射          │
│  │ ├ .bss 匿名映射          │
│  │ └ AddSpace(每个 ImageSpace)
│  └─────────────────────────┘
│
│  ┌─── Phase 3: 核心空间 ───┐
│  │ Non-Moving Space         │  ← DlMallocSpace, 64MB, 紧跟 Image
│  │ ┌─ CC ── RegionSpace     │  ← 256KB Region × N, 2x capacity
│  │ ├─ CMC ─ BumpPointerSpace│  ← 指针碰撞分配
│  │ └─ MS ── MallocSpace     │  ← RosAlloc/DlMalloc
│  │ Large Object Space       │  ← FreeListSpace, capacity
│  └─────────────────────────┘
│
│  ┌─── Phase 4: 辅助结构 ───┐
│  │ Card Table (4GB 覆盖)    │
│  │ Read Barrier Table       │
│  │ Mod-Union Tables         │
│  │ mark/alloc/live Stack    │
│  └─────────────────────────┘
│
│  ┌─── Phase 5: GC 收集器 ──┐
│  │ MarkSweep / CMS          │
│  │ SemiSpace                 │
│  │ MarkCompact / CMC         │
│  │ ConcurrentCopying / CC    │
│  └─────────────────────────┘
│
│  ┌─── Phase 6: 验证 & 完成 ┐
│  │ Image↔NonMoving 连续性   │
│  │ Perfetto profiler        │
│  │ GC stress mode           │
│  └─────────────────────────┘
│
│                        ... 应用运行 ...
│
│  ┌─── Zygote Fork 前 ──────────────────────┐
│  │ Heap::PreZygoteFork()                    │
│  │ ├ Full GC + Trim                         │
│  │ ├ Zygote 压缩 (对象复制到紧凑区域)         │
│  │ ├ non_moving_space_ 分裂:                 │
│  │ │   已用部分 → zygote_space_ (冻结)        │
│  │ │   剩余部分 → new non_moving_space_       │
│  │ ├ 设置 Mark Bit (避免弄脏 COW 页面)        │
│  │ ├ 创建 zygote mod-union table             │
│  │ └ 标记大对象为 Zygote 对象                  │
│  └─────────────────────────────────────────┘
│
│                        ... fork() ...
│
│  子进程: 继承所有空间, COW 共享 zygote_space_ 和 boot_image_spaces_
```

---

## 十、总结

Android 应用进程的 Java 堆是一个精心设计的多空间 (Multi-Space) 架构：

1. **Main Space** 承担日常对象分配，使用 RosAlloc/DlMalloc 管理碎片
2. **Boot Image Space** 通过 mmap 共享预编译的系统核心对象，极大减少内存占用
3. **Zygote Space** 利用 COW 机制在进程间共享 fork 前的对象
4. **Non-Moving Space** 为 GC 不可移动对象提供稳定存储
5. **Large Object Space** 隔离大对象，避免堆碎片化
6. **RegionSpace** (CC GC) 通过 256 KB Region 划分实现高效并发复制

从 SystemUI 的实际数据来看：
- Java 堆实际分配 (Dalvik Heap Alloc) = 25 MB，而虚拟地址保留高达 ~450 MB
- Boot Image 通过进程共享，PSS 仅占 RSS 的约 10%
- Native 堆 (27.6 MB PSS) 与 Java 堆 (27.2 MB PSS) 占比接近
- GPU 内存 (45 MB) 是 SystemUI 最大的单项内存消耗
