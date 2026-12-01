# Linux upgrade log

本文档记录历史，从 6.0 版本开始。😀

## 6.x 版本

### 6.0

Linux 6.0 引入 F2FS 低内存模式，用性能减少内存占用
Linux 6.0 为 LoongArch 架构启用 PCI 和其他功能支持
Linux 6.0 为 Arm64 添加 UEFI 镜像内存和 ACPI PRM 支持
Linux 6.0 将其 H.265/HEVC 用户空间 API 提升到稳定状态
Linux 6.0 合并大量 char/misc 代码，提供 Gaudi2 支持

### 6.1

初始的 Rust 基础设施已被合并到 Linux 6.1
Linux 6.1 内核合并面向 LoongArch 架构的 CPU 特性
Linux 6.1 将迎来 MGLRU 和 Maple Tree 支持
Linux 6.1 迎来 Btrfs 异步缓冲写入补丁，吞吐量翻倍
Linux 6.1 引入新功能，更容易辨认出故障的 CPU
Linux 6.1 引入 VirtIO 块“安全擦除”、vDPA 功能配置
Linux 6.1 Perf 新增 AMD CPU 内存报告和 Cache-To-Cache 功能

### 6.2

Nouveau 中早期的 Nvidia RTX 30/Ampere GPU 支持

更新的 Zstd 压缩代码

其他 Btrfs 性能增强

Squashfs 文件系统的新挂载选项

支持 Wi-Fi 7 和 800 Gbps 网络的基本功能

在 exFAT 驱动程序中更快地创建文件/文件夹

RISC-V 对持久性内存设备的支持

英特尔 IFS 驱动程序现已稳定

Intel Elder Lake N/Raptor Lake P 略有节电

USB 4 连接唤醒/断开支持

支持 ChromeOS 人体存在传感器 (HPS)

Raspberry Pi 4K @ 60Hz 显示支持

### 6.3

```
CPU和GPU更新
最新的内核版本带来了多个CPU和GPU更新。AMD Zen 4服务器处理器现在支持慢速内存带宽分配执行，使其与数据中心工作负载兼容。此外，AMD第四代FPYC和Ryzen产品的性能不断提高，具有自动IBRS Spectre V2修复。

此外，英特尔的x86_64指令LKGS已经合并，从而实现了CPU特权级别之间的低延迟过渡。TPMI驱动程序也已合并，更新了第四代Xeon Scalable“Sapphire Rapids”处理器的Trust Domain Extensions（TDX）。
```

```
ARM和SoC更新
高通骁龙8 Gen 2支持已经在内核6.3中到来，这非常重要，因为许多领先的移动品牌计划发布搭载这款处理器的新设备。其他ARM和SoC更新包括：

高通QDU1000/QRU1000 5G RAN
Rockchips RK3588/RK3588s 用于平板电脑、Chromebook和SBC
TI J784S4 用于商业用途
搭载联发科mt7986a的香蕉派R3路由器
高通MSM8916（骁龙410）
SM6115（骁龙662）
SM8250（骁龙865）
MSM8916 LTE dongles
英特尔的Meteor Lake VPU也在内核6.3中首次亮相，旨在为人工智能计算的Meteor Lake SoC提供支持。此外，英特尔的Meteor Lake GPU显示支持也在这个版本中可用。
```

```
核心更改
内核中的Rust模块自内核6.1以来已经得到了几个改进和支持。一些值得注意的变化包括：

支持Arc、ArcBorrow和UniqueArc类型
支持ForeignOwnable和ScopeGuard类型
对alloc模块的改进
```

```
文件系统和网络
内核6.3引入了针对高通WiFi 7系列芯片组的ath12k驱动程序支持。此外，由于实现了“IPv4 BIG TCP”补丁，IPv4协议的性能有了显著的提升。此外，DisplayPort带宽分配模式为Thunderbolt驱动程序允许GPU和Thunderbolt驱动程序共同工作以实现动态带宽分配。

此外，Tesla FSD SoC现在具有音频支持，旨在减轻Tesla自己维护驱动程序的负担。它还为在Tesla SoC中运行自定义内核打开了可能性。最后，Btrfs和Ext4文件系统接收了一些错误修复和性能改进。
```

### 6.4
Linux Kernel 6.4 的亮点包括 Intel LAM（线性地址掩码）支持、用户跟踪事件、用于存储仅 CA 强制的机器密钥环的机器所有者密钥（MOK）、对 nolibc 库的 LoongArch 支持、F2FS 文件系统的分区块设备支持，以及对 Svnapot 扩展和 RISC-V 架构的休眠支持。

io_uring 子系统改进，能够同时对文件执行多个直接 I/O 写入（目前仅在 EXT4 和 XFS 文件系统上受支持），SCTP（流控制传输协议）协议增加了对公平权重队列（WFQ）调度器的支持，并实现了一个基于 netlink 的 API 来调用用户空间的辅助功能。

s390（IBM System z）架构支持 STACKLEAK 安全特性，NFS服务器实现现在支持 RFC 9289规范，perf 工具进行了许多更改，包括新的引用计数检查基础设施、将默认映射大小更新为16384、在未链接libtraceevent库时在'perf script'中支持Python，更好地报告锁争用情况，以及能够使用BPF来过滤样本。

Rust 语言的支持也有一些新增内容，包括用于包装具有自己的引用计数函数的 C 类型的 "ARef" 类型，几个新的锁原语，用于安全固定初始化结构体的 pin-init API 核心，用于通过锁保护数据的 "LockedBy"，用于镜像创建的 UAPI crate，以及其他函数和绑定。

除此之外，Linux kernel 6.4 还为一些功能增加了支持，其中包括新的 Qualcomm QAIC DRM 加速驱动，用于 Cloud AI；在 x86 AMD 平台上支持虚拟非屏蔽中断 (NMI) 的 KVM 支持；用于 GEM DMA 驱动程序的 fbdev 模拟；Qualcomm Inline Crypto Engine 的支持；支持新的基于 MMIO 的模型 (T2 Macs)；Intel Sierra Forest EDAC 的支持；更好的 BIG TCP 性能；以及新的 BPF netfilter 程序类型。

Linux kernel 6.4 还在 Mediatek 驱动中进行了各种热管理的改进，增强了非常旧的 PCI 声卡的支持，为具有 MAX9809x 和 RT5631 编解码器的 NVIDIA 系统提供了声音支持，为所有 Kye 型号的绘图板提供了通用支持，支持 Logitech G935 无线 7.1 环绕声游戏耳机，以及支持英特尔第五代 Xeon "Emerald Rapids" 服务器处理器的 PPIN 支持。

Linux 6.4 中还新增了一些驱动程序，包括 StarFive JH71x0 温度传感器和 StarFive JH7110 RISC-V SoC、Acbel FSB032 电源、Aquacomputer Aquastream XT 水泵，以及 ROG STRIX Z390-F GAMING 主板。

此外，最新的 Xbox 控制器获得了震动支持，还增加了对 Apple M2 CPU PMU 的支持，Wi-Fi 7 (EHT) mesh 支持，对高通 Snapdragon 平台的改进支持，新增了 Novatek 触控控制器的驱动程序，对联想 Yoga Book X90F 2-in-1 平板的支持，Hyper-V VTL 模式支持，以及对 Apple M1 Pro/Max 设备的 Wi-Fi 支持。

AMDGPU 图形驱动程序获得了初步的 NBIO7.9、GC 9.4.3、GFXHUB 1.2、MMHUB 1.8 支持，初步的 DC FAM 基础设施，用于次要 VCN 时钟的 sysfs 节点，以及对支持的 APU 进行了有限/无限工作负载处理。此外，Mediatek DRM 驱动程序获得了 10 位叠加支持，Rockchip DRM 驱动程序获得了 4K 支持，Collabora 的 Panfrost 驱动程序现在支持 Mali MT81xx 设备。

### 6.5

在这个新发布的 Linux 6.5 版本中， 最值得期待的新奇事物 我们已经在博客中谈到过， 是系统 缓存统计（）， 其目的是查询文件和目录的页面缓存的状态。

#### 新的系统调用 
允许用户空间程序确定文件的哪些页面缓存在主内存中。 与以前可用的 mincore() 系统调用不同，cachestat() 调用允许您查询更详细的统计信息，例如缓存页数、脏页数、逐出页数、最近逐出页数和添加书签的页数以进行重写。

#### 并行运行处理器的工具
Linux 6.5 内核中另一个突出的变化是 并行运行处理器的工具， 这可以改善多插槽服务器上的启动时间。 这一改进对于超大规模企业来说非常重要。

除此之外，我们在Linux 6.5中还可以发现， 支持USB 4.2， 但值得一提的是，支持尚未完成。 我们还可以发现 Wi-Fi 7受到内核更多关注，以及该版本中改进的 Btrfs 文件系统的性能

Linux 6.5引入硬件支持 用于平板电脑联想 Yoga Book yb1-x90f/ly Nextbook Ares 8A，Dell Studio 1569 （ACPI 背光问题）、Lenovo ThinkPad X131e（AMD build 3371）和 Apple iMac11,3 计算机

另一方面，值得注意的是，也许最值得注意的内容是 默认 P 状态启用 在某些 AMD 处理器上，这意味着内核可以更有效地管理内核以平衡性能和功耗。

P 状态默认启用 而不是用于电源管理的 CPUFreq 驱动程序。 添加了参数 X86_AMD_PSTATE_DEFAULT_MODE 以选择默认 P-State 模式：1（禁用）、2（被动电源管理模式）、3（主动模式、EPP）、4（托管模式）。

其他变化 脱颖而出：

ALSA 音频子系统添加了对 MIDI 2.0 设备的支持。
F2FS 文件系统支持“errors=”挂载选项，通过该选项您可以配置在向驱动器读取或写入数据时出现错误时的行为。
任务调度程序通过消除 SMT 区域之间不必要的迁移，改善了 CPU 核心之间的负载平衡
SLAB 内存分配机制已被弃用，并将在未来版本中删除，而内核中将仅使用 SLUB。 引用的原因包括维护问题、代码问题以及更高级的 SLUB 分配器的功能重复。
由于多个CPU的并行激活，将处理器转移到在线状态的过程显着加速（最多10倍）。
Loongarch架构支持同时多线程（SMT，Simultaneous Multithreading）。 它还提供了使用 Clang 编译器构建 Loongarch 内核的能力。
添加了对 ACPI 和 RISC-V 架构的“V”扩展（Vector，矢量指令）的支持。 prctl() 中提供了参数“/proc/sys/abi/riscv_v_default_allow”和标志字符串“PR_RISCV_V_*”来控制扩展。
在具有支持 Armv8.8 扩展的 ARM 处理器的系统上，提供了在用户空间中使用 memcpy/memset 处理器指令的功能。



### 6.6

#### 针对英特尔芯片的优化
Linux 内核 6.6 版本新增了对英特尔的神经处理单元（NPU）的支持，这样的技术原先被称作通用处理器。

这项技术预计将于今年晚些时候，随着英特尔的“Meteor Lake”芯片亮相而首次公开登场。这些 NPU 将被专门用于处理人工智能工作负载。

英特尔甚至已经开始对即将发布的 “Arrow Lake”芯片进行NPU 支持的初步工作了！

此外，还新增了对英特尔的 Shadow Stack 的支持，因为他们的 控制流执行技术（CET）被引入到了内核中。其主要目的是防止现代英特尔 CPU（从 Tiger Lake 起）上的返回导向编程（ROP）攻击。


#### 对笔记本的更佳支持
对于惠普笔记本，现在你可以直接在 Linux 中对 BIOS 进行管理了，这要归功于 “HP-BIOSCFG” 驱动的实现。

根据报道，从 2018 年起出产的惠普笔记本应该都可以支持这个驱动程序。

对于联想笔记本，驱动程序已经更新，为更多的 IdeaPad 笔记本添加了键盘背光控制**。

同样，对于华硕笔记本，现在 ROG Flow X16（2023 年款）游戏笔记本，当屏幕翻转时可以正确地启用平板模式。


#### 网络改进
在网络方面，Linux 内核 6.6 版本带来了对如 Atheros QCA8081、MediaTek MT7988、MediaTek MT7981，NXP TJA1120 PHY 等新型硬件的支持。

同时，各类驱动程序也进行了升级，例如 高通 Wi-Fi 7 （ath12k）驱动程序，它现在支持 Extremely High Throughput（EHT）PHY。

此外，针对各类 Realtek（rtl8xxxu）Wi-Fi 芯片启用了 AP 模式。

关于特定于网络的变动，你可以在这个 拉取请求 中查阅更多的详细信息。

AMD 芯片性能提升


随着 Linux 内核 6.6 的发布，AMD 的开发人员推出了两项尚未正式公开的新技术的支持。

一项技术是对他们即将推出的 “FreeSync Panel Replay” 技术的支持，这一技术只用于游戏笔记本抖动屏，可以自动降低刷新率以节省电力和降低 GPU 工作负载。

另一项技术被称为 “动态提速控制”，这是一项能够提高某些 Ryzen SoC 性能的功能，但关于它的更多细节比较少。

关于它的实施，你可以在这个 补丁序列 中查阅更多的信息。

️ 其他的变化与改进

其他方面，还包括一些值得注意的变动：

针对 龙芯 的大量新特性。
Rust 工具链 升级至 v1.71.1 版本。
对 RISC-V 和 Btrfs 的多项改进。
完全移除了 无线 USB 和 Ultra-Wideband 的代码。
对 英伟达、英特尔 和 AMD 的开源图形驱动程序 的众多优化。

### 6.7
◈ 英特尔的优化
首先要讲的是英特尔的 Meteor Lakeen.wikipedia.org 处理器。Linux 内核 6.7 对于英特尔 Meteor Lake 图形提供了原生支持。在此之前，此项支持还处在 实验性 阶段。但现在，你可以在装备有第一代 Core Ultrawww.intel.com 处理器的笔记本上全面享受到它的优势了。

另外，英特尔即将发布的 Arrow Lakeen.wikipedia.org 和 Lunar Lake 芯片在 Turbostatwww.linux.org（一个用于监测处理器频率、空闲统计等信息的命令行工具）中也做好了规划。

◈ 增强的 RISC-V 支持
RISC-V 的一大亮点是 引入了软件阴影调用堆栈，这旨在保护 CPU 架构免受意外和恶意操作的影响。

此外，在用户空间对 cbo.zero，以及在基于 ACPI 系统中对 CBO 的支持，还有许多其他杂项修复也同样进行了。这个 合并请求git.kernel.org 中有更多信息。

◈ 针对 AMD 的特别增强
AMD 的 无缝启动功能已经扩展到支持 Display Core Next 3.0 及以后版本的 GPU。包括 Radeon RDNA2/RDNA3，以及未来发布的任何 GPU。

此功能使得系统 平滑过渡，避免了通常随着电源按钮压下后会出现的屏幕闪烁现象。之前，这个功能仅对 AMD 的 Van Gogh 系列 APU 开放。

接下来是 错误检测和纠正（EDACen.wikipedia.org）在 Versalwww.xilinx.com SoC 系列中的引入，它添加了一个 EDAC 驱动，支持在集成的 Xilinx DDR 内存控制器上进行 RAS 功能。

◈ 众多存储功能的优化
我们终于在 Linux 内核 6.7 中迎来了 Bcachefsbcachefs.org 文件系统的引入。如果你对它不熟悉，简单来说，它是一种写时复制（COW）文件系统，其重点放在可靠性和稳健表现上。

此外，Btrfs 引入了 新的三项特性，F2FS 现在 支持更大的页面尺寸，甚至 IBM 的日志文件系统（JFS）也有所增强。

◈ 其他
◈ 停止对 MIPS AR7en.wikipedia.org 平台的支持。
◈ x86 CPU 微码加载过程 的改进。
◈ 在 EROFSen.wikipedia.org 上，MicroLZMA 压缩 现在被认为是稳定的。
◈ 更好地支持 采用 RISC-V 的 Milk-V Pioneermilkv.io 板。
◈ 引入 Nouveau GPU 系统处理器（GSP），它为英伟达的 “Turing” 及更新的 GPU 开启了更好的体验途径。


### 6.8

- LAM / 线性地址屏蔽的虚拟化支持
- KVM 的来宾优先内存支持
- 更新 Bcachefs 文件系统的基本在线文件系统检查和修复机制
- 对树莓派 5 使用的博通 BCM2712 芯片提供支持
- 基于 AMD ACPI 的 WiFi 频段 RFI 缓解功能
- zswap、CephFS 等功能优化

### 6.9

- 增强网络相关功能，包括支持 2.5GbE 和 5GbE EEE 链路模式、支持在 IPSec 中转发 ICMP 错误消息等
- 支持 GCC 命名地址空间，增加 FUSE 直通的初始支持
- 在 AArch64 架构上提供 Rust 的支持、将 Rust 更新到 1.76.0 版
- 增加对 ORC 堆栈展开器的支持、对龙芯架构的内核实时修复
- 对休眠映像创建和加载代码的 LZ4 压缩支持
- F2FS 闪存友好文件系统获得了分区块设备支持、在突然断电后增强数据恢复
- exFAT 文件系统获得目录同步性能的改进
- 添加对未来 AMD 硬件的支持
- 更新 Intel Xe 显示驱动程序
- 添加对 Intel i915 显示驱动程序的 DP 隧道支持

### 6.10

- 新的[Panthor 图形直接渲染管理器 (DRM) 驱动程序](https://link.juejin.cn/?target=https%3A%2F%2Fwww.collabora.com%2Fnews-and-blog%2Fnews-and-events%2Frelease-the-panthor.html "https://www.collabora.com/news-and-blog/news-and-events/release-the-panthor.html")。这段延迟的代码应该在 6.9 Linux 内核中发布，它支持更新的 Arm Mali 图形处理器。这一发展对于围绕[基于 Arm 的架构](https://link.juejin.cn/?target=https%3A%2F%2Fthenewstack.io%2Farm-eyes-ai-with-its-latest-neoverse-cores-and-subsystems%2F "https://thenewstack.io/arm-eyes-ai-with-its-latest-neoverse-cores-and-subsystems/")构建的下一代设备来说尤其重要。它将提高它们的图形性能和兼容性。


### 6.11 — 随机数、原子写与进程观测

- `getrandom()` 新增 vDSO 实现，在满足条件时可在用户态获取随机数据，减少进入内核执行系统调用的开销。[[kernelnewbies](https://kernelnewbies.org/Linux_6.11)]
- 块层加入原子写支持：符合约束的写入要么完整写入，要么不写入，避免断电时只写入一部分。这是块层能力，不代表所有设备、文件系统和普通写入都自动获得原子性。[[kernelnewbies](https://kernelnewbies.org/Linux_6.11)]
- `/proc/<pid>/maps` 新增二进制查询接口，工具可以通过 ioctl 查询虚拟内存区域，不必逐行解析文本。此外，`iommufd` 可以把设备 I/O 页故障交给用户态处理。[[kernelnewbies](https://kernelnewbies.org/Linux_6.11)]

### 6.12 — 实时内核与可编程 CPU 调度

- `PREEMPT_RT` 完成关键的主线合并，支持的架构可直接从上游内核配置实时抢占。对于机器人控制和工业设备，这是降低最坏调度延迟的基础，不等于应用自动满足实时期限。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]
- 引入 `sched_ext`，允许用 BPF 实现 CPU 调度策略，而不必为每种策略维护一套内核补丁。它解决的是线程怎么分配到 CPU，不是应用层任务怎么分配到节点。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]
- `io_uring` 操作支持绝对超时，可以按同一个截止时间约束多个操作，不必为每一步重新计算相对超时。6.12 后来成为长期维护分支。[[kernel](https://www.kernel.org/)][[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]

### 6.13 — 缓存控制与调度延迟

- 引入 `RWF_DONTCACHE`，让应用在支持的文件系统上使用缓冲 I/O，同时提示内核在操作后尽量回收这次 I/O 带入的页缓存。它适合一次性扫描大文件，与绕过页缓存的 `O_DIRECT` 不同。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]
- 引入 `PREEMPT_LAZY` 抢占模型，在适当情况下延后普通任务之间的抢占，以减少不必要的上下文切换，同时保留更紧急任务的抢占能力。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]
- `sched_ext` 和 BPF 基础设施继续完善，包括让线程与 BPF 调度器共享数据的机制。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]

### 6.14 — NTSYNC 与 AMD NPU

- `ntsync` 提供 Windows NT 同步对象所需的内核语义，让 Wine、Proton 等兼容层可以更直接地实现相关操作。收益取决于应用的同步模式，不是所有程序都会等比例提速。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)][[zh.wikipedia](https://zh.wikipedia.org/wiki/Linux%E5%86%85%E6%A0%B8%E7%89%88%E6%9C%AC%E5%8E%86%E5%8F%B2)]
- 合入 AMD `amdxdna` 加速驱动，为受支持的 Ryzen AI 平台提供上游 NPU 驱动基础；能否运行模型还取决于具体芯片、固件和用户态运行时。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]

### 6.15 — `io_uring` 零拷贝接收

- `io_uring` 引入初步的网络零拷贝接收（ZCRX）：在支持的网卡和配置下，应用可直接读取接收缓冲区的数据，减少把网络负载复制到用户缓冲区的开销。它不是升级内核后所有 socket 自动启用的优化。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]
- `io_uring` 增加读取 `epoll` 事件的能力，便于已有 `epoll` 事件循环与 `io_uring` 共存。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]
- BPF 新增网络数据路径上的时间戳回调，可在不同处理阶段记录时间，帮助拆分端到端的网络延迟。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]

### 6.16 — BPF 网络排队策略与异步建管道

- Linux 流量控制子系统允许用 BPF 实现排队规则（qdisc），把可编程能力从分类、过滤延伸到队列本身的调度行为。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]
- `io_uring` 支持创建管道，为希望统一通过提交队列组织 I/O 操作的运行时增加了一个原语。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]

### 6.17 — Btrfs 大 folio 与 BPF 字符串操作

- Btrfs 开始实验性支持大 folio。folio 是内核管理的一组连续内存页，用更大的单位管理文件页缓存，可减少逐页处理开销；这一功能直到 7.2 才默认开启。[[kernelnewbies](https://kernelnewbies.org/Linux_7.2)]
- BPF 新增一组标准字符串操作，方便追踪和观测程序在内核侧处理字符串数据。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]

### 6.18 — 新的长期维护分支

- BPF 增加程序签名支持，为需要校验程序来源的部署提供基础设施。这不代表升级后系统会自动拒绝所有未签名 BPF 程序。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)]
- 6.18 成为新的长期维护分支。截至本文更新，kernel.org 同时维护 6.18 和 6.12 两条分支，分别更新到 6.18.65 和 6.12.119。[[kernel](https://www.kernel.org/)]

### 6.19 — 命名空间枚举、内核更新与存储

- 新增 `listns()` 系统调用，为用户态枚举内核命名空间提供直接接口，对容器运行时和系统观测工具有用。[[zh.wikipedia](https://zh.wikipedia.org/wiki/Linux%E5%86%85%E6%A0%B8%E7%89%88%E6%9C%AC%E5%8E%86%E5%8F%B2)]
- 引入 Live Update Orchestrator 基础设施，目标是在切换内核时协调部分状态的保存与恢复。它不同于只替换部分内核代码的 live patch，也不意味着任意服务器都能无感升级。[[zh.wikipedia](https://zh.wikipedia.org/wiki/Linux%E5%86%85%E6%A0%B8%E7%89%88%E6%9C%AC%E5%8E%86%E5%8F%B2)]
- ext4 支持文件系统块大小大于内存页大小的配置；PCIe 增加链路加密支持。两项能力都需要结合实际平台与配置判断。[[zh.wikipedia](https://zh.wikipedia.org/wiki/Linux%E5%86%85%E6%A0%B8%E7%89%88%E6%9C%AC%E5%8E%86%E5%8F%B2)]


### 7.0 — 文件 I/O 错误、容器挂载与 TCP 拥塞反馈

- 增加文件 I/O 错误报告接口，XFS 增加健康监控功能。前者侧重把文件 I/O 错误暴露给用户态，后者侧重了解文件系统自身的健康状态。[[kernelnewbies](https://kernelnewbies.org/Linux_7.0)]
- `open_tree()` 增加新标志，简化容器挂载树的准备过程；`rseq` 增加时间片扩展机制，帮助用户态在特定场景中完成短临界区。[[kernelnewbies](https://kernelnewbies.org/Linux_7.0)]
- TCP 默认启用 AccECN，即更精确的显式拥塞通知反馈；`io_uring` 增强过滤能力，Btrfs 则获得实验性的 remap tree 支持。[[kernelnewbies](https://kernelnewbies.org/Linux_7.0)]

### 7.1 — 新 NTFS 驱动与 32 位 ARM 实时支持

- 合入新的 NTFS 读写驱动，开发期间称为 NTFSPLUS。与此同时，上游移除了 i486 支持；对需要维护旧工业主机的团队，这是比新增驱动更重要的兼容性变化。[[computingforgeeks](https://computingforgeeks.com/what-is-new-in-linux-kernel-7-1/)][[en.wikipedia](https://en.wikipedia.org/wiki/Linux_kernel_version_history)]
- 32 位 ARM 获得实时内核支持；支持 Intel FRED 的系统默认启用这种新的中断和异常交付机制。[[en.wikipedia](https://en.wikipedia.org/wiki/Linux_kernel_version_history)]
- Apple Silicon 获得用于读取电池信息的 Apple SMC 电源驱动；Intel QAT 增加 Zstd 支持，AMD Ryzen AI NPU 增加功耗报告。[[en.wikipedia](https://en.wikipedia.org/wiki/Linux_kernel_version_history)]

### 7.2 — 缓存感知 CPU 调度与更公平的 GPU 调度

- CPU 调度器可以把共享数据的任务安排到同一个末级缓存（LLC）域，减少跨缓存域的数据搬运。DRM GPU 调度器则引入更公平的任务选择策略，改善重负载与交互任务并存时的调度。这是两个不同层面的变化。[[kernelnewbies](https://kernelnewbies.org/Linux_7.2)]
- MGLRU 改善页面回收和脏页处理，交换子系统进一步减少静态元数据开销。Btrfs 默认启用大 folio，并减少直接 I/O 写入的不必要串行化。[[kernelnewbies](https://kernelnewbies.org/Linux_7.2)]
- 新增 `USB4STREAM`，可通过 `/dev/tbstreamX` 在两台主机之间直接收发数据，不必走普通网络 socket；新增 `dm-inlinecrypt`，为支持内联加密的块设备提供 Device Mapper 目标。[[kernelnewbies](https://kernelnewbies.org/Linux_7.2)]
- `sched_ext` 加入子调度器所需的基础设施，为以后按 cgroup 使用不同调度策略做准备；这一版不是完整功能交付。[[kernelnewbies](https://kernelnewbies.org/Linux_7.2)]

### 7.3 — 文件写入并行化与内存压力下的延迟改善

- ext4 改善并行写入，Btrfs 继续优化部分存储工作负载的吞吐。收益取决于文件系统、I/O 模式和并发度，不应把某项基准测试的提升当成普遍结果。[[en.wikipedia](https://en.wikipedia.org/wiki/Linux_kernel_version_history)]
- 改进 Intel Alder Lake、Lunar Lake 和 Panther Lake 的集群感知调度，更好地利用这些处理器的拓扑结构。[[en.wikipedia](https://en.wikipedia.org/wiki/Linux_kernel_version_history)]
- 修复高内存压力下 KSM（合并内容相同的内存页）可能引发的长时间停顿，并修复 zram、zswap 共用的 `zsmalloc` 压缩内存分配器中的性能退化。[[en.wikipedia](https://en.wikipedia.org/wiki/Linux_kernel_version_history)]
- 7.3 于 2026 年 10 月 18 日正式发布，目前上游维护到 7.3.6。kernel.org 仍将它列为 `stable`，而不是 `longterm`。[[kernel](https://www.kernel.org/)][[endoflife](https://endoflife.date/linux)]

## 7.4 预览 — 目前为 7.4-rc4

- Android Binder IPC 驱动切换为仅保留 Rust 实现。这里值得记录的不是“增加 Rust 支持”，而是原来的 C 实现退出了这条上游驱动路径。[[tecadmin](https://tecadmin.net/linux-7-4-kernel-preview/?amp)]
- ext4 新增可选的 `iomap` 缓冲 I/O 路径，使用通用的文件区间映射基础设施；这是新增可选路径，不是所有 ext4 文件系统默认切换。[[tecadmin](https://tecadmin.net/linux-7-4-kernel-preview/?amp)][[lwn](https://lwn.net/Articles/1102739/)]
- BPF 验证器可以分析更多循环，DAMON 内存访问监控增加新的页面过滤条件。`rc4` 本身主要是对驱动、内存管理、文件系统和网络等子系统的修复。[[lwn](https://lwn.net/Articles/1102739/)][[lwn](https://lwn.net/Articles/1108899)]

对你的项目，最值得单独追踪的是三条演进线：机器人控制看 6.12 的 `PREEMPT_RT` 和 7.1 的 32 位 ARM 实时支持；高吞吐服务看 6.15 起的 `io_uring` 零拷贝接收；推理节点看 7.2–7.3 的缓存拓扑调度和内存压力下的尾延迟。它们分别影响控制循环、数据搬运和资源争用，比单看版本号更能解释一次内核升级值不值得测。[[bootlin](https://bootlin.com/pub/conferences/2025/cdl/kernel-review.pdf)][[kernelnewbies](https://kernelnewbies.org/Linux_7.2)][[en.wikipedia](https://en.wikipedia.org/wiki/Linux_kernel_version_history)]