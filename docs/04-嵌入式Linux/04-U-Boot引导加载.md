# U-Boot引导加载

> 预计阅读：18 分钟 | 前置知识：ARM体系结构基础、嵌入式Linux概述

---

## 启动序列概述

嵌入式Linux系统的启动是一个多阶段过程，从芯片上电到用户程序运行，经历多个引导阶段。

```mermaid
graph LR
    subgraph "嵌入式Linux启动序列"
        POWER["上电/复位"] --> ROM["ROM Boot<br/>芯片固化代码"]
        ROM --> SPL["SPL<br/>二级引导"]
        SPL --> UBOOT["U-Boot<br/>主引导程序"]
        UBOOT --> KERNEL["Linux Kernel<br/>内核启动"]
        KERNEL --> INIT["init进程<br/>用户空间"]
        INIT --> APP["应用程序"]
    end
```

### 各阶段职责

| 阶段 | 运行位置 | 主要职责 | 大小 |
|------|---------|---------|------|
| **ROM Boot** | 片内ROM | 读取启动引脚，加载SPL | 固化 |
| **SPL** | SRAM | 初始化DDR，加载U-Boot | <128KB |
| **U-Boot** | DDR | 硬件初始化，加载内核 | 256KB-1MB |
| **Kernel** | DDR | 系统初始化，挂载rootfs | 2-10MB |
| **init** | DDR | 启动服务，用户空间初始化 | - |

## U-Boot简介

U-Boot（Universal Bootloader）是嵌入式领域最流行的引导加载程序，支持ARM、MIPS、RISC-V、x86等多种架构。

### U-Boot架构

```mermaid
graph TB
    subgraph "U-Boot架构"
        ARCH["架构层<br/>ARM / MIPS / RISC-V"]
        BOARD["板级层<br/>具体开发板支持"]
        CMD["命令行<br/>Shell命令"]
        DRV["驱动框架<br/>MMC / USB / NET / SPI"]
        FS["文件系统<br/>FAT / ext4 / UBIFS"]
        NET["网络协议<br/>TFTP / NFS / DHCP"]
        ENV["环境变量<br/>运行时配置"]
    end

    ARCH --> BOARD
    BOARD --> CMD
    BOARD --> DRV
    CMD --> FS
    CMD --> NET
    CMD --> ENV
```

### U-Boot源码树

```
u-boot/
├── arch/              # 架构相关代码
│   ├── arm/           # ARM架构
│   │   ├── cpu/       # CPU初始化
│   │   ├── dts/       # 设备树
│   │   └── mach-*/    # 具体SoC支持
│   └── riscv/
├── board/             # 板级支持
│   └── vendor/board/
├── cmd/               # U-Boot命令实现
├── common/            # 通用代码
├── drivers/           # 设备驱动
├── env/               # 环境变量存储
├── fs/                # 文件系统支持
├── include/           # 头文件
├── lib/               # 通用库
├── net/               # 网络协议
├── scripts/           # 构建脚本
├── Kconfig            # 配置入口
└── Makefile           # 顶层Makefile
```

## U-Boot环境变量

环境变量是U-Boot的运行时配置机制，控制启动行为。

### 常用环境变量

```bash
# 查看所有环境变量
=> printenv

# 常用环境变量示例
baudrate=115200
bootargs=console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait
bootcmd=load mmc 0:1 ${loadaddr} zImage; load mmc 0:1 ${fdtaddr} dtb; bootz ${loadaddr} - ${fdtaddr}
bootdelay=3
loadaddr=0x42000000
fdtaddr=0x43000000
ipaddr=192.168.1.100
serverip=192.168.1.1
```

### 环境变量操作

```bash
# 设置环境变量
=> setenv bootargs "console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait"

# 保存到永久存储
=> saveenv

# 删除环境变量
=> setenv myvar

# 恢复默认环境
=> env default -a
=> saveenv
```

## U-Boot常用命令

### 内存操作

```bash
# 查看内存（32位显示）
=> md 0x42000000 10
42000000: 00000000 00000000 00000000 00000000    ................
42000010: 00000000 00000000 00000000 00000000    ................

# 修改内存
=> mm 0x42000000
42000000: 00000000 ? 0x12345678
42000004: 00000000 ? q

# 内存复制
=> cp 0x42000000 0x43000000 0x1000

# 内存填充
=> mw 0x42000000 0xFF 100
```

### 存储操作

```bash
# MMC/SD卡操作
=> mmc list
=> mmc info
=> mmc read 0x42000000 0x800 0x2000  # 读取到内存
=> mmc write 0x42000000 0x800 0x2000 # 写入到SD卡

# NAND操作
=> nand info
=> nand read 0x42000000 0x0 0x200000
=> nand write 0x42000000 0x0 0x200000

# 文件系统操作
=> fatls mmc 0:1                    # 列出FAT分区文件
=> fatload mmc 0:1 0x42000000 zImage # 加载文件到内存
=> ext4ls mmc 0:2 /boot             # 列出ext4分区
=> ext4load mmc 0:2 0x42000000 /boot/zImage
```

### 网络操作

```bash
# 网络配置
=> setenv ipaddr 192.168.1.100
=> setenv serverip 192.168.1.1
=> setenv netmask 255.255.255.0

# TFTP下载
=> tftp 0x42000000 zImage
=> tftp 0x43000000 board.dtb

# NFS挂载
=> setenv bootargs "console=ttyS0 root=/dev/nfs nfsroot=192.168.1.1:/nfsroot ip=dhcp"

# Ping测试
=> ping 192.168.1.1
```

### 启动命令

```bash
# 从内存启动内核
=> bootz 0x42000000 - 0x43000000
# (内核地址)      (initrd) (设备树地址)

# 启动zImage
=> bootz ${loadaddr} - ${fdtaddr}

# 自动启动（执行bootcmd）
=> boot

# 停止自动启动
# 上电后在倒计时结束前按任意键
```

## U-Boot启动脚本

### boot.scr启动脚本

```bash
# boot.cmd - U-Boot启动脚本源文件
# 设置超时时间
setenv bootdelay 3

# 内核启动参数
setenv bootargs "console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait earlycon"

# 从SD卡加载内核和设备树
echo "Loading kernel..."
load mmc 0:1 ${loadaddr} zImage

echo "Loading device tree..."
load mmc 0:1 ${fdtaddr} ${fdtfile}

# 启动内核
echo "Booting Linux..."
bootz ${loadaddr} - ${fdtaddr}
```

```bash
# 编译启动脚本
mkimage -A arm -O linux -T script -C none -a 0 -e 0 \
    -n "boot script" -d boot.cmd boot.scr

# 将boot.scr放到SD卡FAT分区
cp boot.scr /media/sdcard/
```

### 多启动源脚本

```bash
# boot.cmd - 支持多种启动源
setenv bootargs_common "console=ttyS0,115200 rootwait"

# 检测启动源
if test -e mmc 0:1 zImage; then
    echo "Booting from SD card..."
    setenv bootargs "${bootargs_common} root=/dev/mmcblk0p2"
    load mmc 0:1 ${loadaddr} zImage
    load mmc 0:1 ${fdtaddr} ${fdtfile}
elif test -e mmc 1:1 zImage; then
    echo "Booting from eMMC..."
    setenv bootargs "${bootargs_common} root=/dev/mmcblk1p2"
    load mmc 1:1 ${loadaddr} zImage
    load mmc 1:1 ${fdtaddr} ${fdtfile}
else
    echo "Fallback: TFTP boot..."
    setenv bootargs "${bootargs_common} root=/dev/nfs nfsroot=${serverip}:/nfsroot ip=dhcp"
    tftp ${loadaddr} zImage
    tftp ${fdtaddr} ${fdtfile}
fi

bootz ${loadaddr} - ${fdtaddr}
```

## 移植U-Boot到新板卡

### 移植步骤

```mermaid
graph TD
    A["1. 选择参考板<br/>相似SoC的已有板卡"] --> B["2. 创建板级文件<br/>board/vendor/myboard/"]
    B --> C["3. 创建配置头文件<br/>include/configs/myboard.h"]
    C --> D["4. 添加defconfig<br/>configs/myboard_defconfig"]
    D --> E["5. 添加设备树<br/>arch/arm/dts/myboard.dts"]
    E --> F["6. 配置编译测试<br/>make myboard_defconfig"]
    F --> G["7. 调试串口输出"]
    G --> H["8. 逐个外设验证"]
```

### 板级配置文件示例

```c
/* include/configs/myboard.h */
#ifndef __MYBOARD_CONFIG_H
#define __MYBOARD_CONFIG_H

#include <linux/sizes.h>

/* 环境变量 */
#define CONFIG_EXTRA_ENV_SETTINGS \
    "loadaddr=0x42000000\0" \
    "fdtaddr=0x43000000\0" \
    "fdtfile=myboard.dtb\0" \
    "bootargs=console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait\0"

/* MMC配置 */
#define CONFIG_SYS_MMC_MAX_DEVICE 2

/* 网络配置 */
#define CONFIG_ETHADDR          00:11:22:33:44:55
#define CONFIG_IPADDR           192.168.1.100
#define CONFIG_SERVERIP         192.168.1.1

/* DRAM配置 */
#define CONFIG_SYS_SDRAM_BASE   0x40000000
#define CONFIG_SYS_MALLOC_LEN   SZ_16M

#endif /* __MYBOARD_CONFIG_H */
```

## 无人机应用：U-Boot环境配置

```bash
# 无人机伴随计算机的U-Boot配置
# 支持从SD卡启动，备用TFTP网络启动

setenv bootargs_uav "console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait \
    cma=256M gpu_mem=256"

setenv bootcmd_uav "
    load mmc 0:1 ${loadaddr} zImage;
    load mmc 0:1 ${fdtaddr} ${fdtfile};
    bootz ${loadaddr} - ${fdtaddr}
"

setenv bootcmd_recovery "
    setenv bootargs ${bootargs_uav} single;
    load mmc 0:1 ${loadaddr} zImage;
    load mmc 0:1 ${fdtaddr} ${fdtfile};
    bootz ${loadaddr} - ${fdtaddr}
"

setenv bootcmd ${bootcmd_uav}
saveenv
```

## 关键资源

- [U-Boot官方文档](https://u-boot.readthedocs.io/)
- [U-Boot源码](https://github.com/u-boot/u-boot)
- [Das U-Boot - Universal Bootloader](https://www.denx.de/wiki/U-Boot)
- [Buildroot U-Boot集成](https://buildroot.org/downloads/manual/manual.html#_u_boot)

## 延伸阅读

- [嵌入式Linux概述](./01-嵌入式Linux概述.md) - 系统架构总览
- [Linux内核基础](./05-Linux内核基础.md) - U-Boot加载的内核
- [设备树Device Tree](./06-设备树Device-Tree.md) - U-Boot传递的设备树

## 思考题

1. 解释SPL（Secondary Program Loader）的作用。为什么不能直接从ROM加载U-Boot？
2. U-Boot的`bootargs`环境变量如何影响Linux内核的启动行为？列举3个常用内核启动参数。
3. 如果你的开发板没有网络接口，如何通过U-Boot更新系统镜像？

<details>
<summary>参考答案</summary>

1. SPL运行在SRAM中（通常几十KB），负责初始化DDR内存。U-Boot本身较大（几百KB到几MB），无法直接在ROM→SRAM的路径中加载。SPL先初始化DDR，然后从存储介质加载完整U-Boot到DDR运行。这是"链式加载"思想，解决了启动时内存受限的问题。

2. bootargs传递给内核作为命令行参数：(1) `console=ttyS0,115200` - 指定控制台设备和波特率；(2) `root=/dev/mmcblk0p2` - 指定根文件系统设备；(3) `rootwait` - 等待根设备就绪；(4) `init=/sbin/init` - 指定init程序；(5) `mem=512M` - 限制可用内存。

3. 可以通过SD卡更新：(1) 将新镜像文件放到SD卡FAT分区；(2) U-Boot中使用`fatload`加载到内存；(3) 使用`mmc write`写入到eMMC对应分区。也可以通过USB更新：U-Boot支持`usb start`和`fatload usb`命令。还可以使用DFU（Device Firmware Upgrade）通过USB直接刷写。

</details>
