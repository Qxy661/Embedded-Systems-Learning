# 嵌入式Linux软件栈全景图

```mermaid
mindmap
  root((嵌入式Linux))
    硬件层
      SoC处理器
        ARM Cortex-A系列
        全志/瑞芯微/海思
        NXP i.MX系列
        TI AM335x
      存储介质
        eMMC嵌入式闪存
        NAND Flash
        NOR Flash
        SD卡
      外设接口
        GPIO
        UART
        SPI/I2C
        Ethernet MAC
        USB Host/Device
        MIPI-CSI/DSI
    Bootloader
      U-Boot
        SPL二级引导
        环境变量
        命令行操作
        设备树加载
        网络/TFTP启动
      U-Boot移植
        板级配置
        DDR初始化
        时钟配置
        设备树适配
      其他Bootloader
        Barebox
        Coreboot
        自研Bootloader
    Linux内核
      内核子系统
        进程调度CFS
        内存管理MMU
        虚拟文件系统VFS
        网络协议栈
        设备模型
      内核配置
        menuconfig
        defconfig
        Kconfig语法
        内核模块
      内核编译
        交叉编译
        Image/zImage/uImage
        DTB设备树二进制
        内核模块编译
      内核调试
        printk日志
        ftrace跟踪
        kprobe动态探针
        crash工具
    设备树
      DTS语法
        节点定义
        属性赋值
        引用与覆盖
        标签label
      设备树绑定
        绑定文档
        compatible字符串
        中断描述
        GPIO描述
      DTB操作
        DTC编译器
        dtb反编译
        dtb叠加Overlay
      实战应用
        平台设备描述
        I2C设备描述
        SPI设备描述
        引脚复用pinctrl
    设备驱动
      字符设备
        file_operations
        ioctl命令
        阻塞非阻塞IO
        异步通知fasync
      Platform驱动
        platform_device
        platform_driver
        probe/remove
        资源管理
      总线驱动
        I2C子系统
        SPI子系统
        GPIO子系统
        中断子系统
      高级驱动
        网络设备驱动
        块设备驱动
        DMA驱动
        时钟/电源管理
    根文件系统
      构建工具
        Buildroot
          简单轻量
          适合入门
          Makefile体系
          2000+软件包
        Yocto
          工业级
          层Layer架构
          Bitbake构建
          Poky参考发行版
        OpenWrt
          路由器专用
          包管理系统
          LuCI Web界面
      文件系统类型
        ext4日志文件系统
        SquashFS只读压缩
        JFFS2 NOR Flash
        UBIFS NAND Flash
        initramfs内存文件系统
      系统组件
        BusyBox工具集
        systemd初始化
        网络管理NetworkManager
        包管理opkg/dpkg
    应用开发
      系统编程
        POSIX API
        多线程pthread
        进程间通信IPC
        信号处理
      网络编程
        Socket编程
        TCP/UDP
        HTTP客户端
        MQTT客户端
      GUI开发
        Qt嵌入式
        LVGL轻量级
        Framebuffer直接操作
        Wayland/X11
      中间件
        GStreamer多媒体
        BlueZ蓝牙栈
        wpa_supplicant WiFi
        ALSA音频框架
    交叉编译环境
      工具链
        GCC交叉编译器
        sysroot系统根
        交叉编译原理
        工具链构建crosstool-NG
      调试工具
        GDB远程调试
        gdbserver
        strace系统调用
        ltrace库调用
        valgrind内存检测
      版本管理
        Git版本控制
        子模块submodule
        repo多仓管理
```

## 典型嵌入式Linux启动流程

```
上电
  |
  v
BootROM (芯片内部固化)
  |  加载SPL到SRAM
  v
SPL (Secondary Program Loader)
  |  初始化DDR、时钟
  |  加载U-Boot到DDR
  v
U-Boot
  |  加载内核镜像到DDR
  |  加载DTB到DDR
  |  设置内核启动参数
  v
Linux Kernel
  |  解压内核
  |  初始化硬件
  |  挂载根文件系统
  v
init进程 (PID 1)
  |  读取inittab/systemd配置
  |  启动系统服务
  v
用户空间应用
```

## 嵌入式Linux vs 裸机/RTOS

| 维度 | 裸机 | RTOS | 嵌入式Linux |
|------|------|------|-------------|
| 资源需求 | 最小 | 中等 | 较大（>8MB RAM） |
| 实时性 | 最好 | 好 | 一般（RT补丁可改善） |
| 网络能力 | 需协议栈 | 有限 | 完整网络栈 |
| 文件系统 | 无 | 可选 | 完整支持 |
| 驱动模型 | 直接操作 | 简单框架 | 完整驱动模型 |
| 开发效率 | 低 | 中 | 高 |
| 适用场景 | 简单控制 | 中等复杂度 | 复杂应用 |
