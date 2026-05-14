# Linux内核基础

> 预计阅读：20 分钟 | 前置知识：C语言、操作系统概念、交叉编译基础

---

## Linux内核源码树结构

Linux内核是一个庞大的项目（>3000万行代码），理解源码树结构是内核开发的基础。

```mermaid
graph TB
    subgraph "Linux内核源码树"
        ROOT["linux/"]
        ROOT --> ARCH2["arch/<br/>架构相关代码"]
        ROOT --> BLOCK["block/<br/>块设备层"]
        ROOT --> CRYPTO["crypto/<br/>加密算法"]
        ROOT --> DOC["Documentation/<br/>文档"]
        ROOT --> DRIVERS["drivers/<br/>设备驱动"]
        ROOT --> FS2["fs/<br/>文件系统"]
        ROOT --> INCLUDE2["include/<br/>头文件"]
        ROOT --> INIT["init/<br/>内核初始化"]
        ROOT --> IPC["ipc/<br/>进程间通信"]
        ROOT --> KERNEL["kernel/<br/>核心子系统"]
        ROOT --> LIB2["lib/<br/>内核库"]
        ROOT --> MM["mm/<br/>内存管理"]
        ROOT --> NET["net/<br/>网络协议栈"]
        ROOT --> SCRIPTS["scripts/<br/>构建脚本"]
        ROOT --> SECURITY["security/<br/>安全框架"]
        ROOT --> SOUND["sound/<br/>音频子系统"]
    end
```

### 关键目录说明

| 目录 | 内容 | 重要文件 |
|------|------|---------|
| `arch/arm/` | ARM架构支持 | `arch/arm/boot/dts/` (设备树) |
| `arch/arm64/` | AArch64支持 | `arch/arm64/configs/` (defconfig) |
| `drivers/` | 所有设备驱动 | `drivers/char/`, `drivers/net/`, `drivers/i2c/` |
| `fs/` | 文件系统实现 | `fs/ext4/`, `fs/fat/`, `fs/proc/` |
| `include/` | 公共头文件 | `include/linux/`, `include/uapi/` |
| `kernel/` | 进程调度、信号 | `kernel/sched/`, `kernel/irq/` |
| `mm/` | 内存管理 | `mm/page_alloc.c`, `mm/vmalloc.c` |
| `net/` | 网络协议栈 | `net/ipv4/`, `net/core/` |
| `init/` | 内核启动 | `init/main.c` (start_kernel) |

## 内核配置系统

Linux内核使用Kconfig配置系统，支持数千个配置选项。

### 配置方式

```mermaid
graph LR
    CONFIG["配置方式"] --> MC["make menuconfig<br/>文本菜单界面"]
    CONFIG --> XCONFIG["make xconfig<br/>Qt图形界面"]
    CONFIG --> GCONFIG["make gconfig<br/>GTK图形界面"]
    CONFIG --> DEFCONFIG["make defconfig<br/>使用默认配置"]
    CONFIG --> SAVEDefconfig["make savedefconfig<br/>保存最小配置"]
    CONFIG --> OLDMENUconfig["make oldconfig<br/>基于旧配置更新"]
```

### 配置选项类型

```bash
# 布尔选项: y 或 n
CONFIG_EXT4_FS=y

# 三态选项: y, m(模块) 或 n
CONFIG_USB_STORAGE=m

# 字符串选项
CONFIG_DEFAULT_HOSTNAME="(none)"

# 整数选项
CONFIG_HZ=250

# 十六进制选项
CONFIG_PAGE_OFFSET=0xC0000000
```

### defconfig文件

```bash
# 查看可用的defconfig
ls arch/arm64/configs/
# defconfig  bcm2711_defconfig  rockchip_defconfig ...

# 使用特定板卡的defconfig
make bcm2711_defconfig

# 基于当前配置创建自定义defconfig
make savedefconfig
cp defconfig arch/arm64/configs/myboard_defconfig

# 基于旧配置更新（交互式）
make oldconfig
```

### menuconfig操作指南

```bash
# 启动menuconfig
make menuconfig

# 导航键
# ↑↓     移动光标
# Enter  进入子菜单/切换选项
# 空格   切换 [*] / [M] / [ ]
# ?      显示帮助
# /      搜索配置选项
# Esc    返回上级
# ?      保存退出
```

## 内核编译

### 完整编译流程

```mermaid
graph LR
    SRC["源代码"] --> CONFIG["配置<br/>make menuconfig"]
    CONFIG --> BUILD["编译<br/>make -j$(nproc)"]
    BUILD --> ZIMAGE["zImage/Image<br/>内核镜像"]
    BUILD --> DTB["*.dtb<br/>设备树"]
    BUILD --> MODULES["*.ko<br/>内核模块"]
    ZIMAGE --> DEPLOY["部署到目标"]
    DTB --> DEPLOY
    MODULES --> DEPLOY
```

### 编译命令

```bash
# 1. 配置
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- menuconfig

# 2. 编译内核镜像
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image

# 3. 编译设备树
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- dtbs

# 4. 编译内核模块
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) modules

# 5. 安装模块到指定目录
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
    INSTALL_MOD_PATH=/path/to/rootfs modules_install

# 6. 一次性编译所有
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) all

# 7. 清理
make ARCH=arm64 clean        # 清理构建产物
make ARCH=arm64 mrproper     # 清理所有（包括配置）
```

### 输出文件

```bash
# 内核镜像
arch/arm64/boot/Image          # 未压缩Image
arch/arm64/boot/Image.gz       # 压缩Image

# ARM32
arch/arm/boot/zImage           # 压缩内核
arch/arm/boot/uImage           # U-Boot格式

# 设备树
arch/arm64/boot/dts/rockchip/rk3568-rock-3a.dtb

# 模块
drivers/net/ethernet/stmicro/stmmac/stmmac.ko
```

## 可加载内核模块（LKM）

可加载内核模块允许在不重新编译内核的情况下动态添加/删除功能。

### Hello World内核模块

```c
/* hello_module.c */
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>

static int __init hello_init(void)
{
    printk(KERN_INFO "Hello: Module loaded!\n");
    printk(KERN_INFO "Hello: Current process: %s (PID: %d)\n",
           current->comm, current->pid);
    return 0;  /* 0表示成功 */
}

static void __exit hello_exit(void)
{
    printk(KERN_INFO "Hello: Module unloaded!\n");
}

module_init(hello_init);
module_exit(hello_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Embedded Systems Learning");
MODULE_DESCRIPTION("A simple Hello World kernel module");
MODULE_VERSION("1.0");
```

### Makefile

```makefile
# Makefile for kernel module
obj-m += hello_module.o

# 如果模块由多个源文件组成
# mymodule-objs := main.o helper.o utils.o
# obj-m += mymodule.o

KDIR ?= /lib/modules/$(shell uname -r)/build
# 交叉编译时指定目标内核源码路径
# KDIR ?= /path/to/linux-src

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean

# 交叉编译
cross:
	$(MAKE) -C $(KDIR) M=$(PWD) \
		ARCH=arm64 \
		CROSS_COMPILE=aarch64-linux-gnu- \
		modules
```

### 模块操作命令

```bash
# 编译模块
make

# 加载模块
sudo insmod hello_module.ko

# 查看内核日志
dmesg | tail
# [12345.678] Hello: Module loaded!
# [12345.678] Hello: Current process: insmod (PID: 1234)

# 查看已加载模块
lsmod | grep hello
# hello_module         16384  0

# 查看模块信息
modinfo hello_module
# filename:       /path/to/hello_module.ko
# license:        GPL
# description:    A simple Hello World kernel module

# 卸载模块
sudo rmmod hello_module

# 自动处理依赖加载
sudo modprobe my_module
```

### 带参数的内核模块

```c
/* param_module.c */
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/moduleparam.h>

static int count = 1;
module_param(count, int, 0644);
MODULE_PARM_DESC(count, "Number of times to print message");

static char *name = "World";
module_param(name, charp, 0644);
MODULE_PARM_DESC(name, "Name to greet");

static int __init param_init(void)
{
    int i;
    for (i = 0; i < count; i++)
        printk(KERN_INFO "Hello %s! (%d/%d)\n", name, i + 1, count);
    return 0;
}

static void __exit param_exit(void)
{
    printk(KERN_INFO "Goodbye %s!\n", name);
}

module_init(param_init);
module_exit(param_exit);
MODULE_LICENSE("GPL");
```

```bash
# 带参数加载
sudo insmod param_module.ko count=3 name="Embedded"

# 运行时修改参数（权限0644的参数）
echo 5 | sudo tee /sys/module/param_module/parameters/count

# 查看参数
cat /sys/module/param_module/parameters/name
cat /sys/module/param_module/parameters/count
```

## 内核调试技术

### printk日志级别

```c
#include <linux/kernel.h>

/* 日志级别（从高到低） */
printk(KERN_EMERG   "Emergency: system is unusable\n");
printk(KERN_ALERT   "Alert: action must be taken\n");
printk(KERN_CRIT    "Critical: critical conditions\n");
printk(KERN_ERR     "Error: error conditions\n");
printk(KERN_WARNING "Warning: warning conditions\n");
printk(KERN_NOTICE  "Notice: normal but significant\n");
printk(KERN_INFO    "Info: informational\n");
printk(KERN_DEBUG   "Debug: debug messages\n");

/* 使用pr_xxx宏（推荐） */
pr_info("Info message: %s\n", name);
pr_err("Error: failed to allocate %zu bytes\n", size);
pr_warn("Warning: deprecated API used\n");
```

### 动态调试

```bash
# 启用动态调试
echo 'module my_module +p' > /sys/kernel/debug/dynamic_debug/control
echo 'file my_driver.c +p' > /sys/kernel/debug/dynamic_debug/control

# 查看调试信息
cat /sys/kernel/debug/dynamic_debug/control | grep my_module

# 内核中的使用
pr_debug("Debug message\n");  /* 动态控制 */
```

### ftrace跟踪

```bash
# 挂载tracefs
mount -t tracefs nodev /sys/kernel/tracing

# 查看可用跟踪器
cat /sys/kernel/tracing/available_tracers
# nop function function_graph

# 启用函数跟踪
echo function > /sys/kernel/tracing/current_tracer
echo 1 > /sys/kernel/tracing/tracing_on

# 查看跟踪结果
cat /sys/kernel/tracing/trace | head -20

# 跟踪特定函数
echo 'do_sys_open' > /sys/kernel/tracing/set_graph_function
echo function_graph > /sys/kernel/tracing/current_tracer
```

## 无人机应用：内核实时性优化

```bash
# 为无人机伴随计算机构建实时内核
# 1. 获取PREEMPT_RT补丁
wget https://cdn.kernel.org/pub/linux/kernel/projects/linux/rt/5.15/patch-5.15-rt17.patch.xz

# 2. 打补丁
cd linux-5.15
xzcat ../patch-5.15-rt17.patch.xz | patch -p1

# 3. 配置实时选项
make menuconfig
# → General Preemption Model → Fully Preemptible Kernel (RT)
# → Timer subsystem → High Resolution Timer Support
# → Processor type → Tickless System (NO_HZ_FULL)

# 4. 编译
make -j$(nproc) Image dtbs modules
```

## 关键资源

- [Linux内核源码](https://github.com/torvalds/linux)
- [Linux内核文档](https://www.kernel.org/doc/html/latest/)
- [Kernel Newbies](https://kernelnewbies.org/) - 内核新手指南
- [LWN.net](https://lwn.net/) - 内核开发新闻
- [The Linux Kernel Module Programming Guide](https://tldp.org/LDP/lkmpg/2.6/html/)

## 延伸阅读

- [嵌入式Linux概述](./01-嵌入式Linux概述.md) - 系统架构总览
- [设备树Device Tree](./06-设备树Device-Tree.md) - 硬件描述机制
- [Linux驱动模型](../05-设备驱动开发/01-Linux驱动模型.md) - 驱动框架基础
- [字符设备驱动](../05-设备驱动开发/02-字符设备驱动.md) - 驱动开发实战

## 思考题

1. 内核模块和直接编译进内核（built-in）有什么区别？在什么情况下应该选择编译为模块？
2. 解释`make menuconfig`中`[*]`、`[M]`和`[ ]`三种状态的含义。
3. 为什么内核模块必须使用`module_init()`和`module_exit()`宏？如果省略会怎样？

<details>
<summary>参考答案</summary>

1. 模块（[M]）可以在运行时动态加载/卸载，节省内存，便于调试；built-in（[*]）编译进内核镜像，启动时自动可用，略微更快。选择模块的情况：不常用的驱动（如USB设备）、需要频繁更新的代码、第三方驱动。选择built-in的情况：启动必需的驱动（如根文件系统驱动、串口控制台）、性能关键路径。

2. `[*]`表示编译进内核（built-in），代码链接到vmlinux中；`[M]`表示编译为可加载模块（.ko文件），运行时按需加载；`[ ]`表示不编译，该功能不包含在内核中。有些选项只有y/n两种状态（如核心功能），不能编译为模块。

3. `module_init()`宏将函数注册为模块加载时的初始化入口，`module_exit()`注册卸载时的清理入口。它们通过`__init`和`__exit`段属性将函数放入特殊的ELF段，内核在加载时从这些段找到入口点。如果省略，内核不知道哪个函数是入口，模块加载时不会执行任何初始化代码。对于built-in模块，`module_init()`标记的函数会在`start_kernel()`阶段被调用。

</details>
