---
layout: post
title: "Linux SMMU 驱动学习入门"
date: 2026-11-12 10:00:00 +0800
categories: [ARM-SMMU]
tags: [Linux, ARM64, SMMU, IOMMU]
---



[TOC]

# 阶段1

## 学习路线
---
| 阶段 | 主题 | 核心产出 |
|---|---|---|
| 0 | 概念模型 | 能画 CPU MMU 与 IOMMU 的对比图 |
| 1| IOMMU的认识 | 能解释 VA/PA、DMA API、platform probe |
| 2 | DTS 拓扑 | 一张本板 master → IOMMU 拓扑表 |
| 3 | 初始化链路 | consumer 绑定调用栈，iommu驱动初始化了什么 |
| 4 | 地址链路与页表 | 能解释 DTE/PTE 和 4MB 限制，页表如何建立的 |
| 5 | group / domain 深入 | 1~2 天 | 能解释 group 谁创建、domain 谁创建、创建的时机 |
| 6 | 实验 01~05  | 每个实验有记录和思考题答案 |
| 7 | 进阶（SMMUv3/fault/PM/VFIO）| 能定位常见故障 |
---



## 概念模型
### 0.SMMU框图
> 来自Arm® System Memory Management Unit Architecture Specification SMMU architecture version 3
> 其中这个PE 可以认为CPU，处理器的意思
> 系统内存管理单元（SMMU）执行与片上处理器（PE/CPU）中的内存管理单元（MMU）类似的任务，即在来自系统I/O设备的DMA请求被送入系统互连之前对其进行地址转换。它仅对DMA请求生效。反向流量（即从系统或PE流向设备的流量）则由其他机制进行管理，例如片上处理器的MMU。
![alt text](image-5.png)

> SMMU在系统中所处的位置
> PE 、Memory、 SMMU 通过系统总线(一般arm是axi)互联;
> Device外设想要访问内存或者CPU，需要通过SMMU把device 的iova转换成AXI总线地址，总线再路由到PE或者Memory
![alt text](image-6.png)

> 示例
![alt text](image-8.png)

## IOMMU的认识
### 1. MMU、IOMMU/SMMU、DMA 不是一回事

| 名词 | 翻译/含义 | 谁在用 | 解决什么问题 |
|---|---|---|---|
| MMU | 内存管理单元 | CPU | CPU 发出的虚拟地址 VA → 物理地址 PA，实现进程隔离、按需分页 |
| IOMMU / SMMU | I/O 内存管理单元 / 系统 MMU | **设备（DMA master）** | 设备发出的 IOVA（I/O 虚拟地址）→ PA，实现设备隔离、让外设能访问非连续/高地址内存、限制外设可访问范围 |
| DMA | 直接内存访问 | 外设/DMA 控制器 | 不经过 CPU 搬运数据 |
| DMA Engine | DMA 控制器驱动框架 | 外设驱动 | 用 `dmaengine` API 申请通道、发起 memcpy/slave 传输 |
| DMA API | 内核统一 DMA 映射接口 | 所有驱动 | `dma_map_single/sg/page`、`dma_alloc_coherent`，屏蔽“有没有 IOMMU”的差异 |

作用: **IOMMU 是“设备的 MMU”，DMA API 是驱动和设备之间的“地址翻译 + 一致性”抽象层，DMA Engine 是一类专门搬数据的控制器。**

驱动写业务代码时通常接触两种的两种地址：
- **PA（物理地址）**：`page_to_phys()`、`virt_to_phys()`。 
- **DMA 地址（dma_addr_t）**：`dma_map_single()` 的返回值，设备寄存器里应该填这个地址, 比如IOMMU里的页表基地址寄存器。
  - 没有 IOMMU 时：DMA 地址通常等于 PA。
  - 有 IOMMU 时：DMA 地址是 **IOVA**，由 IOMMU 页表翻译成 PA。
> 很多“设备 DMA 跑飞/IOMMU page fault”的根因，就是把 PA 直接写进了设备寄存器，绕过了 `dma_map_*`。


### 1.1 DMA的API认识
#### 地址映射API
![alt text](image.png)

#### DMA相关接口:
> 一致性dma:
```c
void *dma_alloc_coherent(struct device *dev, size_t size,
                         dma_addr_t *dma_handle, gfp_t gfp);
void dma_free_coherent(struct device *dev, size_t size,
                       void *vaddr, dma_addr_t dma_handle);
```
> dma_alloc_coherent参数解释
- `dev`：目标 DMA 设备（你的 vdpu dev）
- `size`：分配字节大小
- `dma_handle`：输出参数，拿到 DMA 侧用的地址（IOVA/PA）
- `gfp`：分配掩码，常用 `GFP_KERNEL`；中断上下文用 `GFP_ATOMIC`
- 返回值：**CPU 虚拟地址（内核 va）**，失败返回 NULL	

> 流式DMA：
```c				   
dma_addr_t dma_map_single(struct device *dev, void *ptr,
                          size_t size, enum dma_data_direction dir);
void dma_unmap_single(struct device *dev, dma_addr_t dma_addr,
                      size_t size, enum dma_data_direction dir);
```                      
> dma_map_single参数解释
- `ptr`：**已经分配好的普通内核虚拟地址**（kmalloc/vmalloc/ 页面来的）
- `size`：长度
- `dir`：数据流方向（非常重要）
  - `DMA_TO_DEVICE`：CPU 写好 → 给设备读（CPU→DMA）
  - `DMA_FROM_DEVICE`：设备写，CPU 后面读（DMA→CPU）
  - `DMA_BIDIRECTIONAL`：双向
- 返回：`dma_addr_t`（IOVA）给硬件使用					   
如果 map 之后 CPU 还要访问，要用 `dma_sync_single_for_cpu / dma_sync_single_for_device`，而不是 unmap


```c
int dma_map_sg(struct device *dev, struct scatterlist *sg,
                int nents, enum dma_data_direction dir);
void dma_unmap_sg(struct device *dev, struct scatterlist *sg,
                  int nents, enum dma_data_direction dir);
```                  
> dma_map_sg参数解释
- `sg`：scatterlist 数组（分散汇聚表）
- `nents`：sg 条目数量
- 返回值：**成功后返回有效 dma sg 条目数**（可能合并，小于等于 nents）

> 
> 用 `sg_dma_address()` / `sg_dma_len()` 获取 map 后的 IOVA 和长度

✅ SG（scatter-gather）：**多个不连续的物理内存块，一次性 map 给 DMA**
✅ 硬件支持 SG 表（VDPU 很多支持 SG），可以一次传输多个分散 buffer
✅ 同样流式 DMA 规则：map 后所有权归硬件

> 示例:
```c
struct scatterlist sg[2];
int ret;
char *buf0 = kmalloc(SZ_4K, GFP_KERNEL);
char *buf1 = kmalloc(SZ_4K, GFP_KERNEL);

sg_init_table(sg, 2);
sg_set_buf(&sg[0], buf0, SZ_4K);
sg_set_buf(&sg[1], buf1, SZ_4K);

ret = dma_map_sg(dev, sg, 2, DMA_TO_DEVICE);
if (ret == 0) {
    dev_err(dev, "sg map fail\n");
    kfree(buf0); kfree(buf1);
    return -EIO;
}

// 遍历ret个dma sg，传给硬件
for (int i = 0; i < ret; i++) {
    dma_addr_t iova = sg_dma_address(&sg[i]);
    unsigned int len = sg_dma_len(&sg[i]);
}

dma_unmap_sg(dev, sg, 2, DMA_TO_DEVICE);
kfree(buf0); kfree(buf1);
```


## 设备树
### 理解 iommus 和 `#iommu-cells` 的语义
| 资料 | 读到什么程度 | 备注 |
|---|---|---|
| `Documentation/devicetree/bindings/iommu/iommu.txt` | 理解 `iommus` 和 `#iommu-cells` 的语义 | 
| `Documentation/devicetree/bindings/iommu/rockchip,iommu.txt` | 知道 RK 是单 master、`#iommu-cells=<0>`
| `Documentation/devicetree/bindings/iommu/arm,smmu-v3.yaml` | 知道 SMMUv3 用 1 个 cell 表示 Stream ID 
| `drivers/iommu/iommu.c` | 重点看 probe、group、default domain、attach、map/unmap | 
| `drivers/iommu/of_iommu.c` | 看 DTS 如何变成 `iommu_fwspec` |
| `drivers/iommu/dma-iommu.c` | 看 DMA API 如何变成 IOVA + `iommu_map` 
| `drivers/iommu/rockchip-iommu.c` | 本板主力 精读 |
| `arch/arm64/mm/dma-mapping.c` | `arch_setup_dma_ops` 如何挂上 `iommu_dma_ops` 
| `drivers/gpu/drm/rockchip/rockchip_drm_drv.c` | VOP 的 UNMANAGED domain 案例 |
| `Documentation/ABI/testing/sysfs-kernel-iommu_groups` | 知道 sysfs 暴露了什么 | 
| `Documentation/admin-guide/kernel-parameters.txt` 的 `iommu.strict`、`iommu.passthrough` | 知道启动参数如何改变行为 |
| ARM SMMUv3 架构手册 / MMU-600 TRM | 只看 Stream Table、STE、CD、CmdQ/EventQ 的概念图 |


- iommus属性 用来声明当前DMA master（外设节点）要绑定到那个IOMMU实例上；
- #iommu-cells 属性 用来声明当前DMA master（外设节点）要绑定到那个IOMMU实例上，需要用到几个cell来表示。
- iommu-cells = <0> 表示单个IOMMU设备不需要额外的ID
- iommu-cells = <1> 表示需要传递一个参数，一般表示对应master的Stream ID 
- iommu-cells = <2> 需要两个参数，一般表示对应master的Stream ID +substream id
- #iommu-cells = <4>: 需要传递四个参数，streadm ID + 设备DMA窗口起始地址(IOVA的范围起始地址)+长度有第三和第四个单元指定 **masterID、IOVA 窗口基地址、窗口长度高 32 位、窗口长度低 32 位**
![alt text](image-2.png)
- `&{/iommu}`：引用这个 iommu 控制器（phandle，不属于 4 个 cells 里面）
- `42` → master ID = 42
- `0` → DMA 窗口（IOVA 空间）起始地址 = 0
- `0x1 0x0` → 组合成 64bit 长度：`0x1_00000000` = 4GiB

### 示例 找一个设备节点解读:
RK3588 VDPU 的 IOMMU，`rockchip,iommu-v2`
```c
vdpu_mmu: iommu@fdb50800 {
    compatible = "rockchip,iommu-v2";   
    reg = <0x0 0xfdb50800 0x0 0x40>;
    interrupts = <GIC_SPI 118 IRQ_TYPE_LEVEL_HIGH>; 
    interrupt-names = "irq_vdpu_mmu";
    clocks = <&cru ACLK_VPU>, <&cru HCLK_VPU>; 
    clock-names = "aclk", "iface";
    power-domains = <&power RK3588_PD_VDPU>; 
    #iommu-cells = <0>; 
    status = "disabled"; 
};
```
> compatible = "rockchip,iommu-v2";   
> reg = <0x0 0xfdb50800 0x0 0x40>;  指定IOMMU的寄存器块物理基地址
>  `0x0`：地址高 32bit `0xfdb50800`：地址低 32bit  寄存器基地址：**0x00000000_fdb50800**
> `0x0`：size 高 32bit `0x40`：size 低 32bit  寄存器长度：**0x40 bytes（64 字节**
> clocks/clock-names `aclk`：AXI 总线时钟（IOMMU 的 AXI master 时钟）
> `iface`：HCLK，接口 / 寄存器访问时钟 
> 内核 probe 时要打开这两个时钟，否则 IOMMU 寄存器读写出错、无法翻译
> power-domains IOMMU 属于 VDPU 电源域；**VDPU 上电，这个 IOMMU 才上电；VDPU 下电，IOMMU 跟着掉电** 
> #iommu-cells = <0>; 表示不需要额外的参数 master引用时只写&vdpu_mmu
> interrupts = <GIC_SPI 118 IRQ_TYPE_LEVEL_HIGH>;  公共外部设备中断118号 高电平触发


| GIC中断类型 | 硬件中断号 |
|---|---|
|SGI (software Generated interrupt) 软件触发中断| 0~15|
|PPI (Privated Peripheral interrupt) 私有中断| 16~31|
|SPI (Shared Peripheral interrupt) 公共外部设备中断| 32~1019|
|LPI(Locality-specific Periheral interrupt)LPI是gic v3中新特性消息中断(MSI/MSI-x)| 8192~MAX|


## 链路初始化
> 需要回答： 系统启动时， IOMMU 驱动先做了什么？ consumer 设备 probe 时，又做了什么？两者在哪里握手？
> 握手时机:
consumer 和IOMMU驱动握手 我认为应该是 domain_alloc + attach_device完成的；
domain_alloc： 实现了一级页表的创建
attach_device: 把页表的基地址和 suppliers 的其他寄存器设置，并开启了页表翻译功能；
### 两条时间线 回答问题IOMMU 驱动和consumer设备probe分别做了什么
> 时间线A:  drivers/iommu/rockchip-iommu.c
```c
struct rk_iommu {
    struct device *dev;   ///< iommu驱动 platform_device->dev
    void __iomem **bases; ///< 映射设备树中x组的reg资源
    int num_mmu;		///< 记录bases数组元素数量，也是mmucore数量
    int num_irq;		///< 记录从设备树中解析的中断数量
    struct clk_bulk_data *clocks;
    int num_clocks; 
    ...... 
    struct iommu_device iommu;
    struct list_head node; /* entry in rk_iommu_domain.iommus */
    struct iommu_domain *domain; /* domain to which iommu is attached */
    struct iommu_group *group;
    bool iommu_enabled;
    bool need_res_map;
};

struct iommu_device {
    struct list_head list;
    const struct iommu_ops *ops;  
    struct fwnode_handle *fwnode; ///< 对应设备树的节点 fwnode 
    struct device *dev;
};

subsys_initcall(rk_iommu_init)                   drivers/iommu/rockchip-iommu.c:1765
└─ platform_driver_register(&rk_iommu_driver)    rockchip-iommu.c:1769 附近
   └─ rk_iommu_probe()                           rockchip-iommu.c:1519
      ├─ devm_kzalloc(iommu)
      ├─ platform_set_drvdata()
      ├─ of_device_get_match_data()              ← 取 v1/v2 ops
      ├─ devm_ioremap_resource() × N              ← 多组寄存器 bank 设备树的寄存器进行映射reg属性
      ├─ platform_irq_count()                    ← 设备树中断数量   
      ├─ device_property_read_bool(...)          ← 读私有属性
      ├─ devm_clk_bulk_get_all()                 ← 取时钟、电源域、IRQ SMMU依赖时钟开启
      ├─ clk_bulk_prepare()
      ├─ iommu_group_alloc()                     ← 关键：创建 group
      ├─ iommu_device_sysfs_add()
      ├─ iommu_device_set_ops(&iommu->iommu, &rk_iommu_ops)   ← 关键:设置iommu_device的iommu_ops
      ├─ iommu_device_set_fwnode(&iommu->iommu, &dev->of_node->fwnode); ← 把设备树的fwnode记录到iommu_device中
      ├─ iommu_device_register()                 ← 注册到 IOMMU core 把rk_iommu->iommu  添加到iommu_device_list链表中
      ├─ if (!dma_dev) dma_dev = &pdev->dev
      ├─ bus_set_iommu(&platform_bus_type, &rk_iommu_ops) ← 把 ops 挂到 platform bus  bus_type->iommu_ops = rk_iommu_ops;
      ├─ pm_runtime_enable()
      └─ devm_request_irq(..., rk_iommu_irq, ...)              
```

行号 RK 5.10SDK内核
| 动作 | 意义 | 观察点 |
|---|---|---|
| `iommu_group_alloc()` | 为这个 IOMMU 创建隔离单位 | `/sys/kernel/iommu_groups/N/` |
| `iommu_device_set_ops()` | 告诉 core：这个 IOMMU 用哪套回调 | `rk_iommu_ops`（`rockchip-iommu.c:1500`） |
| `iommu_device_set_fwnode()` | 把 IOMMU 和 DT 节点关联 | `/sys/class/iommu/` |
| `iommu_device_register()` | 加入全局 IOMMU 设备链表 | `dmesg` 中无显式打印 |
| `bus_set_iommu(&platform_bus_type, ...)` | **让 platform bus 上的设备能找到这套 ops** | 这是 consumer 能走通的前提 |
| `pm_runtime_enable()` | 允许 runtime suspend/resume | `/sys/devices/.../power/` |
| `devm_request_irq()` | 注册 fault/stall 中断 | `/proc/interrupts` |

###  IOMMU 驱动先做了什么
- 解析设备树 对IOMMU寄存器块物理基地址进行映射
- 取时钟、电源域、IRQ
- 创建 group
- 设置iommu_device的iommu_ops
- 把设备树的fwnode记录到iommu_device中 
- 注册到 IOMMU core 把rk_iommu->iommu  添加到iommu_device_list链表中
- 把 ops 挂到 platform bus  bus_type->iommu_ops = rk_iommu_ops;
- 注册中断
- 设置流式和coherent的dma地址线宽度

> 时间线B:  consumer设备probe
```c
///< drivers/iommu/rockchip-iommu.c
static const struct iommu_ops rk_iommu_ops = {
    .domain_alloc = rk_iommu_domain_alloc,
    .domain_free = rk_iommu_domain_free,
    .attach_dev = rk_iommu_attach_device,
    .detach_dev = rk_iommu_detach_device,
    .map = rk_iommu_map,
    .unmap = rk_iommu_unmap,
    .flush_iotlb_all = rk_iommu_flush_tlb_all,
    .probe_device = rk_iommu_probe_device,
    .release_device = rk_iommu_release_device,
    .iova_to_phys = rk_iommu_iova_to_phys,
    .is_attach_deferred = rk_iommu_is_attach_deferred,
    .device_group = rk_iommu_device_group,
    .pgsize_bitmap = RK_IOMMU_PGSIZE_BITMAP,
    .of_xlate = rk_iommu_of_xlate,
};
///< drivers/of/device.c
of_dma_configure_id()
    └─ of_iommu_configure()
         └─ of_iommu_configure_device()  
              ├─ of_iommu_xlate()      
              │    └─ ops->of_xlate()       ← rk_iommu_of_xlate()        
         └─ iommu_probe_device()
              ├─ __iommu_probe_device()
              │    └─ ops->probe_device()   ← rk_iommu_probe_device()
              ├─ iommu_group_get_for_dev()
              │    └─ ops->device_group()   ← rk_iommu_device_group()
              ├─ iommu_alloc_default_domain()
              │    └─ ops->domain_alloc()   ← rk_iommu_domain_alloc()
              ├─ __iommu_attach_device()
              │    └─ ops->attach_dev()     ← rk_iommu_attach_device()
              └─ iommu_create_device_direct_mappings()
    └─ arch_setup_dma_ops()
         └─ iommu_setup_dma_ops()
              └─ dev->dma_ops = &iommu_dma_ops
```
### consumer 设备 probe 时，又做了什么
1、设备和IOMMU supply的节点和OPS关联起来  of_iommu_xlate
- 1、解析master节点中的iommu-cells 和iomms的属性
- 2、通过当前解析的属性对应 fwnode， 遍历iommu_device_list 找到匹配的fwnode 获取iommu->ops
- 3、创建fwspec, 把 iommu->ops 和iommu_fwnode 记录到fwscpec ; 保存设备树的节点和对应iommu节点操作函数
- 4、创建rk_iommudata实例

2、设备关联到IOMMU supply的组 __iommu_probe_device() iommu_group_get_for_dev();
- 调用ops->probe_device();
- 调用ops->device_group()；
- 1、把consumer和supply建立链接
  - rk_iommu_probe_device 调用device_link_add(dev, iommu->dev)； 
  - bus → ops 的关系： core 不直接认识 RK 驱动，而是通过 dev->bus->iommu_ops 找到 rk_iommu_ops 。 
- 2、查找dev是否已经有group
  - 已经有组直接返回对应的组
  - 如果没有组，从supply驱动probe创建的组获取
- 把consumer添加到 supply创建的组内，把设备添加到获取到组设备链表中

3、给设备对应的组分配do_main  iommu_alloc_default_domain()
- 1、分配地址空间domain,把domain添加到组相关联
- 2、创建一级页表存储在rk_domain->dt_dma,内存中的映射rk_domain->dt

4、attach device 到domain  __iommu_attach_device()
- 1、如果device已经添加到其他domain先detach掉
- 2、一些硬件寄存器操作，写DTE基地址 rk_domain->dt_dma（转化为）写入到RK_MMU_DTE_ADDR中
```c
///< 填充页目录基地址
rk_iommu_write(iommu->bases[i], RK_MMU_DTE_ADDR, rk_ops->dma_addr_dte(rk_domain->dt_dma));
///< 刷新iotlb
rk_iommu_base_command(iommu->bases[i], RK_MMU_CMD_ZAP_CACHE);
///< 屏蔽中断
rk_iommu_write(iommu->bases[i], RK_MMU_INT_MASK, RK_MMU_IRQ_MASK);

/* Workaround for iommu blocked, BIT(31) default to 1 */
auto_gate = rk_iommu_read(iommu->bases[i], RK_MMU_AUTO_GATING);
auto_gate |= DISABLE_FETCH_DTE_TIME_LIMIT;
rk_iommu_write(iommu->bases[i], RK_MMU_AUTO_GATING, auto_gate);
```
> ROCKCHIP IOMMU IP 寄存器 定义

|宏	|偏移	|含义|
|---|---|---|
|RK_MMU_DTE_ADDR	|0x00	|页目录基地址（DTE，Directory Table Entry，根页表物理地址）|
|RK_MMU_STATUS	|0x04	|状态寄存器|
|RK_MMU_COMMAND	|0x08	|命令寄存器，写编号下发指令：使能分页、关闭分页、TLB 刷新、FAULT_DONE、复位等|
|RK_MMU_PAGE_FAULT_ADDR	|0x0C	|发生缺页时的 IOVA 地址|
|RK_MMU_ZAP_ONE_LINE	|0x10	|单条 IOTLB 失效（shootdown 一个 TLB 项，写 IOVA）|
|RK_MMU_INT_RAWSTAT	|0x14	|原始中断状态（不经过 mask）|
|RK_MMU_INT_CLEAR	|0x18	|清除中断、重新使能 irq|
|RK_MMU_INT_MASK	|0x1C	|中断掩码开关|
|RK_MMU_INT_STATUS	|0x20	|mask 之后的中断状态（软件读这个判断中断）|
|RK_MMU_AUTO_GATING	|0x24	|自动门控（时钟电源门控配置，驱动默认配置）|
|RK_MMU_CMD_ENABLE_PAGING    |0  |打开地址翻译  Enable memory translation 
|RK_MMU_CMD_DISABLE_PAGING   |1  | 关闭翻译 Disable memory translation 
|RK_MMU_CMD_ENABLE_STALL     |2  | 进入stall Stall paging to allow other cmds 
|RK_MMU_CMD_DISABLE_STALL    |3  | 退出stall Stop stall re-enables paging 
|RK_MMU_CMD_ZAP_CACHE        |4  | 全局 IOTLB 刷新 Shoot down entire IOTLB 
|RK_MMU_CMD_PAGE_FAULT_DONE  |5  | 告诉硬件缺页处理完成，重放访问 Clear page fault 
|RK_MMU_CMD_FORCE_RESET      |6  | 硬复位 Reset all registers 




### 问题列表
- 问：dev->of_node->fwnode 是什么时候创建的？由谁分配和初始化？
- fwnode 的作用是什么？为什么 IOMMU 驱动要调用 iommu_device_set_fwnode？
- fwnode 的生命周期由谁管理？什么时候释放？是否需要 IOMMU 驱动主动释放？ 
#### 一、 dev->of_node->fwnode 通常不是在 `rk_iommu_probe()` 中创建的，而是在 Linux 启动早期解析 DTB、建立 struct device_node 时就已经初始化
iommu_device_set_fwnode() 的主要作用是让 IOMMU Core 知道 当前这个iommu suppliers （provider）对应设备树中哪个固件节点

```c
include/linux/device.h
struct device {
    struct device_node *of_node;  ///< 设备关联的 OF（Open Firmware）设备树节点。
    struct fwnode_handle *fwnode; ///< 设备关联的通用 Firmware Node，可以支持 Device Tree、ACPI 等固件描述机制。>
    /* 其他成员 */
};

struct device_node {
    const char *name;
    phandle phandle;
    const char *full_name;
    struct property *properties;
    struct property *deadprops;
    struct device_node *parent;
    struct device_node *child;
    struct device_node *sibling;
    struct kobject kobj;
    unsigned long _flags;
    void *data;
    struct fwnode_handle fwnode;   ///< 内嵌了一个fwnode
};
```
> &dev->of_node->fwnode 取的是设备树节点内部的 fwnode_handle 地址 
> grep -nE \'unflatten_device_tree|unflatten_dt_nodes|populate_node|of_node_init' drivers/of/fdt.c


##### 二、 dev->of_node->fwnode 是如何创建出来的？
对于 RK3588 这种 ARM64 Device Tree 平台，典型创建过程如下：
```c
RK3588 DTS / DTSI
      |
      | dtc 编译
      v
DTB（二进制设备树）
      |
      | Bootloader 传递给 Linux
      v
Linux ARM64 early boot
      |
      v
setup_arch()
      |
      v
setup_machine_fdt()
      |
      v
early_init_dt_scan()
      |
      v
unflatten_device_tree()
      |
      v
unflatten_device_tree / unflatten_dt_nodes
      |
      v
mem = dt_alloc(size + 4, __alignof__(struct device_node));      
创建 struct device_node
      |
      +-- name
      +-- full_name
      +-- properties
      +-- parent / child / sibling
      +-- fwnode
      |
      v
of_platform_populate()
      |
      v
struct platform_device *dev = of_platform_device_create_pdata(bus, bus_id, platform_data, parent);
创建 struct platform_device
      |
      v
of_device_add(dev)
      |
      v
device_add
      |
      +-- pdev->dev.of_node
      |
      v
platform_driver 匹配
      |
      v
rk_iommu_probe()
```
#### 整条链路的表现（IOMMU 还没 probe 的场景）
1. 内核早期：DTB 展开，`vdpu`master、`vdpu_mmu` 的 `device_node` 都存在
2. of_platform_populate 先创建 VDPU 的 platform_devic
3. VDPU master 执行 `device_add()` → `of_dma_configure_id()` → `of_iommu_configure_dev()`
4. `of_parse_phandle_with_args` ✅ 成功拿到 vdpu_mmu 的 node、拿到它的 fwnode
5. 调用 `iommu_ops_from_fwnode(fwnode)`
   - 链表中没有 vdpu_mmu 对应的 iommu_device
   - 返回 NULL
6. `of_iommu_xlate` 返回 `-EPROBE_DEFER`
7. 向上返回，内核标记 VDPU 设备：**稍后重试 probe**
8. 后续：等到 vdpu_mmu platform_device 被创建、驱动 probe、`iommu_device_register` 完成
9. 内核再重新尝试 VDPU 的 probe，再次走一遍 of_dma_configure_id，这次查找成功，正常 attach

#### 使用这个vdpu_mmu设备树节点：
![alt text](image-4.png)

###  一页内存的完整旅程
```c
1. alloc_page(GFP_KERNEL | GFP_DMA32)
└─ 得到 struct page *
2. page_to_phys(page)
└─ 得到 PA
3. dma_map_page(dev, page, 0, PAGE_SIZE, DMA_TO_DEVICE)
├─ dev->dma_ops->map_page == iommu_dma_map_page
├─ iommu_dma_alloc_iova() 分配一段 IOVA
└─ iommu_map(domain, iova, PA, PAGE_SIZE, prot)
└─ rk_iommu_map() 写 DTE/PTE
4. 返回 dma_addr_t = IOVA
5. 驱动把 IOVA 写进设备寄存器/描述符
6. 设备发出 IOVA
7. IOMMU 查页表，把 IOVA 翻译成 PA
8. 内存控制器访问 PA
9. dma_unmap_page(dev, iova, PAGE_SIZE, dir)
├─ iommu_unmap() 清 PTE
└─ iommu_iotlb_sync() / zap TL
```
### dma_map_page 分析
```c
#define dma_map_single(d, a, s, r) dma_map_single_attrs(d, a, s, r, 0)
#define dma_unmap_single(d, a, s, r) dma_unmap_single_attrs(d, a, s, r, 0)
#define dma_map_sg(d, s, n, r) dma_map_sg_attrs(d, s, n, r, 0)
#define dma_unmap_sg(d, s, n, r) dma_unmap_sg_attrs(d, s, n, r, 0)
#define dma_map_page(d, p, o, s, r) dma_map_page_attrs(d, p, o, s, r, 0)
#define dma_unmap_page(d, a, s, r) dma_unmap_page_attrs(d, a, s, r, 0)
#define dma_get_sgtable(d, t, v, h, s) dma_get_sgtable_attrs(d, t, v, h, s, 0)
#define dma_mmap_coherent(d, v, c, h, s) dma_mmap_attrs(d, v, c, h, s, 0)

static const struct dma_map_ops iommu_dma_ops = {
    .alloc			= iommu_dma_alloc,
    .free			= iommu_dma_free,
    .alloc_pages		= dma_common_alloc_pages,
    .free_pages		= dma_common_free_pages,
    .alloc_noncoherent	= iommu_dma_alloc_noncoherent,
    .free_noncoherent	= iommu_dma_free_noncoherent,
    .mmap			= iommu_dma_mmap,
    .get_sgtable		= iommu_dma_get_sgtable,
    .map_page		= iommu_dma_map_page,
    .unmap_page		= iommu_dma_unmap_page,
    .map_sg			= iommu_dma_map_sg,
    .unmap_sg		= iommu_dma_unmap_sg,
    .sync_single_for_cpu	= iommu_dma_sync_single_for_cpu,
    .sync_single_for_device	= iommu_dma_sync_single_for_device,
    .sync_sg_for_cpu	= iommu_dma_sync_sg_for_cpu,
    .sync_sg_for_device	= iommu_dma_sync_sg_for_device,
    .map_resource		= iommu_dma_map_resource,
    .unmap_resource		= iommu_dma_unmap_resource,
    .get_merge_boundary	= iommu_dma_get_merge_boundary,
};
```

> 作用：流式 DMA 映射，把一个 struct page 对应的物理页（加上页内偏移）映射成设备可以直接使用的 DMA 总线地址（IOMMU 转换后的地址），带扩展属性；是 `dma_map_page` 的带 attrs 版本。
```c
dma_addr_t dma_map_page_attrs(struct device *dev, struct page *page,
        size_t offset, size_t size, enum dma_data_direction dir,
        unsigned long attrs)
{
    const struct dma_map_ops *ops = get_dma_ops(dev);  ///< iommu_dma_ops 
    dma_addr_t addr;

    BUG_ON(!valid_dma_direction(dir));

    if (WARN_ON_ONCE(!dev->dma_mask))
        return DMA_MAPPING_ERROR;

    if (dma_map_direct(dev, ops))
        addr = dma_direct_map_page(dev, page, offset, size, dir, attrs);
    else
        addr = ops->map_page(dev, page, offset, size, dir, attrs); ///<  iommu_dma_map_page
    debug_dma_map_page(dev, page, offset, size, dir, addr);

    return addr;
}
```
#### 分析iommu_dma_map_page 
```c
static dma_addr_t iommu_dma_map_page(struct device *dev, struct page *page,
        unsigned long offset, size_t size, enum dma_data_direction dir,
        unsigned long attrs)
{
    phys_addr_t phys = page_to_phys(page) + offset;
    bool coherent = dev_is_dma_coherent(dev);
    int prot = dma_info_to_prot(dir, coherent, attrs);
    dma_addr_t dma_handle;

    dma_handle = __iommu_dma_map(dev, phys, size, prot, dma_get_mask(dev));
    if (!coherent && !(attrs & DMA_ATTR_SKIP_CPU_SYNC) &&
        dma_handle != DMA_MAPPING_ERROR)
        arch_sync_dma_for_device(phys, size, dir);
    return dma_handle;
}
```
### 导出设备树
```c
dtc -I fs -O dts /proc/device-tree > running.dts
grep -n -E 'iommu@|iommus = ' running.dts
```
## SMMUv3驱动处理逻辑：
```c
[drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.c]
static struct platform_driver arm_smmu_driver = {
    .driver        = {
        .name                     = "arm-smmu-v3",
        .of_match_table           = arm_smmu_of_match,
        .suppress_bind_attrs      = true,
    },
    .probe      = arm_smmu_device_probe,
    .remove_new = arm_smmu_device_remove,
    .shutdown   = arm_smmu_device_shutdown,
};
```
### SMMUv3初始化函数的主要工作有：
- 解析设备树中的"#iommu-cells"、"dma-coherent"或"dma-noncoherent"属性。
- 获取中断号
- 获取硬件信息。读取ID0、ID1、IDR3、IDR5、IIDR等寄存器，判断硬件是否支持下面的特性：
- ID0：是否支持2级表，页表大小端，是否支持PRI、ATS、SEV、MSI，是否支持Hypervisor以及VHE扩展，是否支持HTTU，是否支持STALL模式、是否支持第一阶段和第二阶段地址转换、支持的页表格式、ASID和VMID的位宽。
- ID1：判断是否支持固定的流表基地址、固定的队列基地址以及Relative base pointers，若支持其中一个则返回错误（标准驱动不支持embedded SMMU的设计），是否支持内存属性覆盖，命令队列、事件队列、PRI队列的大小，SID和SSID的位宽（iommu.max_pasids = 1UL << smmu->ssid_bits），STRTAB_SPLIT。
- ID3：是否支持基于范围和层级的TLB Invalidations。
- ID5：outstanding stalls的最大数量，页表大小，输入地址的大小，输出地址的大小
- IIDR：MMU特性。
- 是否支持SVA特性。
- 初始化软件数据结构。
- 初始化命令队列、事件队列、IO页表缺页异常队列（如果支持SVA和STALL特性）和PRIQ队列。
- 根据硬件支持的特性，创建线性表（一次性分配1 << smmu->sid_bits个STE，并将STE设置为ABORT）或者2级流表（只分配第一级L1STD内存，第二级STE内存在arm_smmu_probe_device函数中分配）。
- 将保留内存区域的映射设置为bypass，不映射。
- 复位SMMU控制器。
- 注册SMMU控制器。

![alt text](image-1.png)


### 回调函数
```c
[drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.c]
static struct iommu_ops arm_smmu_ops = {
    .identity_domain	= &arm_smmu_identity_domain,  // 用于恒等映射
    .blocked_domain		= &arm_smmu_blocked_domain,   // 用于阻止iommu地址转换
    .capable		    = arm_smmu_capable,           // 获取iommu的能力
    .domain_alloc_paging    = arm_smmu_domain_alloc_paging, // 分配dma类型的iommu_domain
    .domain_alloc_sva       = arm_smmu_sva_domain_alloc,    // 分配sva类型的iommu_domain
    .domain_alloc_user	= arm_smmu_domain_alloc_user, // 分配用户空间的iommu_domain，用于iommufd
    .probe_device		= arm_smmu_probe_device,      // 初始化设备
    .release_device		= arm_smmu_release_device,    // 释放设备
    .device_group		= arm_smmu_device_group,      // 创建iommu_group
    .of_xlate		    = arm_smmu_of_xlate,          // 地址转换
    .get_resv_regions	= arm_smmu_get_resv_regions,  // 获取保留的内存
    .remove_dev_pasid	= arm_smmu_remove_dev_pasid,  // 移除设备的PASID
    .dev_enable_feat	= arm_smmu_dev_enable_feature,  // 使能设备的某些特性
    .dev_disable_feat	= arm_smmu_dev_disable_feature, // 关闭设备的某些特性
    .page_response		= arm_smmu_page_response,   // 响应STALL状态
    .def_domain_type	= arm_smmu_def_domain_type, // 默认的iommu_domain类型 
    .pgsize_bitmap		= -1UL, /* Restricted during device attach */
    .owner			    = THIS_MODULE,
    // 默认的iommu_domain类型回调函数集合，主要用于地址映射
    .default_domain_ops = &(const struct iommu_domain_ops) {
        .attach_dev		= arm_smmu_attach_dev,  // 关联设备和iommu_domain
        .set_dev_pasid		= arm_smmu_s1_set_dev_pasid,
        .map_pages		    = arm_smmu_map_pages,   // 映射iova和物理地址，大小为一页
        .unmap_pages		= arm_smmu_unmap_pages,     // 解除映射 
        .flush_iotlb_all	= arm_smmu_flush_iotlb_all, // 刷新某个asid或者vmid的所有iotlb
        .iotlb_sync		    = arm_smmu_iotlb_sync,      // 刷新某个asid或者vmid的部分iotlb
        .iova_to_phys		= arm_smmu_iova_to_phys,    // 将iova转换成物理地址
        .enable_nesting		= arm_smmu_enable_nesting,  // 使能第二阶段地址转换
        .free			    = arm_smmu_domain_free_paging,  // 释放arm_smmu_domain
    }
};

static const struct iommu_domain_ops arm_smmu_identity_ops = {
    .attach_dev = arm_smmu_attach_dev_identity,
};
static struct iommu_domain arm_smmu_identity_domain = {
    .type = IOMMU_DOMAIN_IDENTITY,
    .ops = &arm_smmu_identity_ops,
};

static const struct iommu_domain_ops arm_smmu_blocked_ops = {
    .attach_dev = arm_smmu_attach_dev_blocked,
};
static struct iommu_domain arm_smmu_blocked_domain = {
    .type = IOMMU_DOMAIN_BLOCKED,
    .ops = &arm_smmu_blocked_ops,
};

```