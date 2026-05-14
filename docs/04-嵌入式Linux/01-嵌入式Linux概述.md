# 嵌入式Linux概述

> 预计阅读：15 分钟 | 前置知识：基本操作系统概念、计算机体系结构基础

---

## 什么是嵌入式Linux

嵌入式Linux是指将Linux内核裁剪、定制后运行在嵌入式设备上的操作系统。与桌面Linux（如Ubuntu、Fedora）不同，嵌入式Linux通常针对特定硬件平台进行优化，资源占用更小，启动更快。

```mermaid
graph TB
    subgraph "嵌入式Linux系统架构"
        APP["应用程序层<br/>Application Layer"]
        LIB["库文件层<br/>C库 / 系统库"]
        BUSYBOX["BusyBox / 工具集<br/>Shell / Coreutils"]
        KERNEL["Linux内核<br/>Kernel"]
        BOOT["引导加载程序<br/>U-Boot / Barebox"]
        HW["硬件平台<br/>SoC / 外设"]

        APP --> LIB
        LIB --> BUSYBOX
        BUSYBOX --> KERNEL
        KERNEL --> BOOT
        BOOT --> HW
    end
```

## 嵌入式Linux vs 桌面Linux vs RTOS

| 特性 | 嵌入式Linux | 桌面Linux | RTOS (FreeRTOS/Zephyr) |
|------|------------|-----------|------------------------|
| **内核大小** | 1-10 MB | 50-100 MB | 10-100 KB |
| **RAM需求** | 8 MB - 1 GB | 2-16 GB | 1-256 KB |
| **启动时间** | 1-30 秒 | 15-60 秒 | 微秒级 |
| **实时性** | 软实时（可打RT补丁） | 非实时 | 硬实时 |
| **文件系统** | 可选 | 必须 | 通常不需要 |
| **驱动生态** | 丰富 | 非常丰富 | 有限 |
| **网络协议栈** | 完整TCP/IP | 完整TCP/IP | 轻量级 |
| **开发复杂度** | 中等 | 低 | 低 |
| **适用场景** | 网关、HMI、相机 | PC、工作站 | 传感器、电机控制 |

## 何时选择嵌入式Linux vs RTOS

```mermaid
graph TD
    START["选择操作系统"] --> Q1{"需要复杂GUI?"}
    Q1 -->|是| LINUX["选择嵌入式Linux"]
    Q1 -->|否| Q2{"需要网络协议栈?<br/>如HTTP/MQTT/TLS"}
    Q2 -->|是| Q3{"MCU资源 > 1MB Flash?"}
    Q2 -->|否| Q4{"硬实时要求?<br/>微秒级响应"}
    Q3 -->|是| LINUX
    Q3 -->|否| Q5{"需要文件系统?"}
    Q4 -->|是| RTOS["选择RTOS"]
    Q4 -->|否| RTOS
    Q5 -->|是| LINUX
    Q5 -->|否| RTOS

    style LINUX fill:#4CAF50,color:#fff
    style RTOS fill:#2196F3,color:#fff
```

### 选择嵌入式Linux的场景
- 需要运行复杂应用程序（如计算机视觉、Web服务）
- 需要完整的网络协议栈（HTTP/HTTPS、SSH、VPN）
- 需要多进程/多用户支持
- 需要丰富的文件系统支持（ext4、FAT、NFS）
- 硬件资源充足（>32MB RAM，>256MB Flash）

### 选择RTOS的场景
- 硬实时要求（微秒级确定性）
- 资源极度受限（<1MB Flash，<256KB RAM）
- 简单的控制任务（电机、传感器采集）
- 安全关键系统（需要认证的系统）
- 超低功耗应用（电池供电传感器）

## 典型嵌入式Linux系统组成

```mermaid
graph LR
    subgraph "启动流程"
        ROM["ROM Boot"] --> SPL["SPL/U-Boot SPL"]
        SPL --> UBOOT["U-Boot"]
        UBOOT --> KERNEL["Linux Kernel"]
        KERNEL --> ROOTFS["Root Filesystem"]
    end
```

### 1. 引导加载程序（Bootloader）
- **U-Boot**：最流行的嵌入式Linux引导加载程序
- 负责硬件初始化、内核加载、传递设备树
- 支持多种启动介质：NAND、eMMC、SD卡、网络

### 2. Linux内核（Kernel）
- 提供进程管理、内存管理、设备驱动、网络协议栈
- 通过配置裁剪不需要的功能
- 支持可加载模块（LKM）

### 3. 根文件系统（Root Filesystem）
- 包含用户空间程序、库、配置文件
- 常见格式：ext4、squashfs、JFFS2、UBIFS
- 最小系统：BusyBox提供基本命令

### 4. 设备树（Device Tree）
- 描述硬件拓扑结构
- 使内核与硬件解耦
- DTS/DTSI源文件 → DTB二进制文件

## 主流嵌入式Linux平台

| 平台 | SoC | 架构 | RAM | 特点 | 价格区间 |
|------|-----|------|-----|------|---------|
| **Raspberry Pi 4B** | BCM2711 | Cortex-A72 | 1-8GB | 社区庞大，GPIO丰富 | $35-75 |
| **Raspberry Pi 5** | BCM2712 | Cortex-A76 | 4-8GB | PCIe 2.0，性能强劲 | $60-80 |
| **BeagleBone Black** | AM3358 | Cortex-A8 | 512MB | PRU实时协处理器 | $55 |
| **Allwinner H616** | H616 | Cortex-A53 | 1-4GB | 低成本，4K解码 | $15-30 |
| **i.MX 8M Mini** | i.MX8MM | Cortex-A53 | 1-4GB | 工业级，长期供货 | $30-100 |
| **RK3568** | RK3568 | Cortex-A55 | 2-8GB | NPU 0.8TOPS，PCIe | $40-80 |
| **STM32MP1** | STM32MP157 | Cortex-A7+M4 | 512MB | 双核异构，A7+M4 | $20-50 |

## 无人机应用：伴随计算机

在无人机系统中，嵌入式Linux常作为"伴随计算机"（Companion Computer）运行，负责高层任务处理：

```mermaid
graph TB
    subgraph "无人机系统架构"
        FC["飞控（Pixhawk）<br/>RTOS: PX4/ArduPilot"]
        CC["伴随计算机<br/>嵌入式Linux"]
        CAM["摄像头"]
        LIDAR["激光雷达"]
        GPS["GPS模块"]
        TELEM["数传电台"]

        CC -->|"MAVLink"| FC
        CC --> CAM
        CC --> LIDAR
        FC --> GPS
        FC --> TELEM

        subgraph "伴随计算机任务"
            CV["计算机视觉"]
            SLAM["SLAM建图"]
            PATH["路径规划"]
            AI["AI推理"]
        end

        CC --- CV
        CC --- SLAM
        CC --- PATH
        CC --- AI
    end
```

### 典型伴随计算机方案

| 方案 | 硬件 | OS | 优势 | 适用场景 |
|------|------|-----|------|---------|
| **Raspberry Pi 4** | BCM2711 | Raspberry Pi OS | 低成本，社区支持 | 教学、原型开发 |
| **NVIDIA Jetson Nano** | Tegra X1 | JetPack (Ubuntu) | GPU加速，AI推理 | 视觉导航、目标检测 |
| **NVIDIA Jetson Orin** | Orin | JetPack (Ubuntu) | 275TOPS AI性能 | 自主飞行、多传感器融合 |
| **Qualcomm Flight** | Snapdragon | Linux | 低功耗，集成ISP | 轻量级视觉任务 |
| **Khadas VIM4** | A311D2 | Ubuntu | NPU 7.8TOPS | 边缘AI推理 |

### 代码示例：RPi伴随计算机读取MAVLink

```python
# 使用pymavlink连接飞控
from pymavlink import mavutil

# 建立串口连接（飞控通过UART连接到RPi）
master = mavutil.mavlink_connection('/dev/serial0', baud=57600)

# 等待心跳包
master.wait_heartbeat()
print(f"连接成功: 系统ID {master.target_system}")

# 请求数据流
master.mav.request_data_stream_send(
    master.target_system,
    master.target_component,
    mavutil.mavlink.MAV_DATA_STREAM_ALL,
    10,  # 10 Hz
    1    # 开始发送
)

# 读取GPS位置
while True:
    msg = master.recv_match(type='GLOBAL_POSITION_INT', blocking=True)
    lat = msg.lat / 1e7
    lon = msg.lon / 1e7
    alt = msg.relative_alt / 1000.0
    print(f"GPS: {lat:.6f}, {lon:.6f}, 高度: {alt:.1f}m")
```

## 嵌入式Linux开发工具链概览

```mermaid
graph LR
    subgraph "开发主机 (Host)"
        GCC["交叉编译器<br/>aarch64-linux-gnu-gcc"]
        BUILD["构建系统<br/>Buildroot / Yocto"]
        DEBUG["调试工具<br/>GDB / OpenOCD"]
    end

    subgraph "目标设备 (Target)"
        APP["应用程序"]
        KERNEL["Linux内核"]
        ROOTFS["根文件系统"]
    end

    GCC -->|"编译"| APP
    BUILD -->|"生成"| ROOTFS
    BUILD -->|"配置编译"| KERNEL
    DEBUG -->|"远程调试"| APP
```

## 关键资源

- [Linux Kernel源码](https://github.com/torvalds/linux) - 官方Linux内核仓库
- [U-Boot源码](https://github.com/u-boot/u-boot) - U-Boot引导加载程序
- [Buildroot](https://buildroot.org/) - 嵌入式Linux构建系统
- [Yocto Project](https://www.yoctoproject.org/) - 嵌入式Linux构建框架
- [Raspberry Pi文档](https://www.raspberrypi.com/documentation/) - 官方文档
- [PX4 Autopilot](https://github.com/PX4/PX4-Autopilot) - 无人机飞控固件

## 延伸阅读

- [交叉编译与工具链](./02-交叉编译与工具链.md) - 深入了解交叉编译
- [Buildroot与Yocto](./03-Buildroot与Yocto.md) - 构建系统对比
- [U-Boot引导加载](./04-U-Boot引导加载.md) - 引导加载程序详解
- [Linux内核基础](./05-Linux内核基础.md) - 内核配置与编译
- [设备树Device Tree](./06-设备树Device-Tree.md) - 硬件描述机制

## 思考题

1. 为什么无人机飞控（如Pixhawk）通常运行RTOS而不是嵌入式Linux？在什么情况下应该在无人机上使用嵌入式Linux？
2. 对比Raspberry Pi和Jetson Nano作为无人机伴随计算机的优缺点。
3. 如果要设计一个工业网关设备，需要支持以太网、WiFi、Modbus和MQTT，你会选择嵌入式Linux还是RTOS？请说明理由。

<details>
<summary>参考答案</summary>

1. 飞控需要硬实时响应（PWM输出频率400Hz+），RTOS（如NuttX）提供微秒级确定性。嵌入式Linux适合需要复杂计算的任务（视觉、AI、路径规划），当需要运行OpenCV、ROS2等框架时应使用Linux。

2. RPi优势：成本低（$35-75）、社区庞大、接口丰富；劣势：无GPU加速，AI推理慢。Jetson Nano优势：128核Maxwell GPU、支持TensorRT、适合视觉AI；劣势：功耗较高（5-10W）、成本更高（$99+）、发热大。轻量级任务选RPi，AI推理选Jetson。

3. 应选择嵌入式Linux。理由：需要完整的TCP/IP协议栈和TLS支持（MQTT over TLS）；需要文件系统存储配置和日志；需要多进程隔离不同协议栈；Modbus库（如libmodbus）在Linux上成熟。可选择Buildroot构建定制系统，使用i.MX6或RK3328等SoC。

</details>
