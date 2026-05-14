# 嵌入式系统学习路径 — 从入门到精通

<p align="center"><b>面向北航飞控自动化专业 · 系统化嵌入式工程师成长指南</b></p>

<p align="center">

![文档数量](https://img.shields.io/badge/文档-54篇-blue)
![字数](https://img.shields.io/badge/字数-~200k-green)
![许可证](https://img.shields.io/badge/License-MIT-yellow)
![更新](https://img.shields.io/badge/最后更新-2026--05-orange)
![主题](https://img.shields.io/badge/主题-嵌入式系统-purple)

</p>

<p align="center">
<a href="#学习路线图">学习路线</a> ·
<a href="#文档目录">文档目录</a> ·
<a href="#核心资源">核心资源</a> ·
<a href="#学习计划">学习计划</a> ·
<a href="#如何使用">如何使用</a>
</p>

---

## 项目简介

本项目是**嵌入式系统**的系统化学习指南，从计算机基础到嵌入式Linux、从RTOS到设备驱动、从通信协议到嵌入式AI，覆盖嵌入式工程师所需的完整知识体系。

> **定位**：与 [MCU-Learning](https://github.com/Qxy661/MCU-Learning) 互为姊妹项目。MCU-Learning 聚焦单片机硬件开发，本项目聚焦**嵌入式系统软件栈**——操作系统、驱动、协议栈、安全与AI。

### 独特价值

| 维度 | 本项目 | 传统教程 |
|------|--------|----------|
| **体系化** | 10个模块54篇，从C语言到TinyML完整覆盖 | 零散知识点 |
| **UAV结合** | 每篇融入无人机飞控/传感器/通信实例 | 通用举例 |
| **就业导向** | 含面试高频题、简历包装、行业分析 | 纯理论 |
| **深度** | RTOS内核分析、Linux驱动框架、协议栈源码 | 表面使用 |
| **前沿性** | RISC-V、TinyML、Zephyr、NASA F Prime | 仅经典内容 |

### 目标读者

| 读者类型 | 推荐路径 | 预计周期 |
|----------|----------|----------|
| ★★★ 零基础入门 | Part 01 → 02 → 03 → 09 | 8-12周 |
| ★★★ 有MCU基础 | Part 02 → 03 → 04 → 05 | 6-8周 |
| ★★★ 就业冲刺 | Part 03 → 05 → 06 → 09 | 4-6周 |
| ★★☆ 科研方向 | Part 03 → 06 → 07 → 08 | 6-10周 |
| ★☆☆ 查阅参考 | 按需选读 | 持续 |

### 前置知识

| 基础 | 要求 | 补充资源 |
|------|------|----------|
| C语言 | 掌握指针、结构体、位操作 | [MCU-Learning Part 01](https://github.com/Qxy661/MCU-Learning) |
| 计算机组成 | 了解CPU、内存、总线概念 | 本项目 Part 01 |
| 电路基础 | 了解数字电路、模拟电路 | [MCU-Learning Part 01](https://github.com/Qxy661/MCU-Learning) |
| Linux基础 | 会用命令行、了解文件系统 | 本项目 Part 04 |

---

## 学习路线图

```mermaid
graph TD
    A[Part 01: 计算机基础与C语言] --> B[Part 02: ARM体系结构]
    B --> C[Part 03: 嵌入式操作系统]
    B --> D[Part 04: 嵌入式Linux]
    C --> E[Part 05: 设备驱动开发]
    D --> E
    C --> F[Part 06: 通信协议栈]
    E --> G[Part 07: 嵌入式安全与测试]
    F --> G
    C --> H[Part 08: 嵌入式AI与TinyML]
    G --> I[Part 09: 工程实战与就业]
    H --> I
    D --> J[深入Linux内核]
    E --> J
    F --> K[物联网与车联网]
    H --> L[边缘智能]

    style A fill:#e1f5fe
    style C fill:#fff3e0
    style D fill:#fff3e0
    style E fill:#fce4ec
    style H fill:#f3e5f5
    style I fill:#e8f5e9
```

### 知识体系全景

```
┌─────────────────────────────────────────────────────────┐
│                    应用层 (Application)                    │
│   嵌入式AI/TinyML  │  GUI/LVGL  │  通信协议  │  安全    │
├─────────────────────────────────────────────────────────┤
│                   中间件层 (Middleware)                    │
│   FreeRTOS/RT-Thread/Zephyr  │  LWIP/MQTT  │  文件系统  │
├─────────────────────────────────────────────────────────┤
│                    内核层 (Kernel)                        │
│   Linux Kernel  │  设备驱动  │  设备树  │  BSP         │
├─────────────────────────────────────────────────────────┤
│                   硬件抽象层 (HAL)                        │
│   CMSIS  │  HAL库  │  寄存器操作  │  启动代码           │
├─────────────────────────────────────────────────────────┤
│                    硬件层 (Hardware)                      │
│   ARM Cortex-M/A  │  RISC-V  │  外设  │  总线          │
└─────────────────────────────────────────────────────────┘
```

---

## 文档目录

### Part 00: 导读与学习路线

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [00-嵌入式系统全景图](docs/00-导读与学习路线/00-嵌入式系统全景图.md) | 领域概述、学习路径、资源导航 | ★ 必读 |

### Part 01: 计算机基础与C语言

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [01-C语言在嵌入式中的核心地位](docs/01-计算机基础与C语言/01-C语言在嵌入式中的核心地位.md) | 为什么嵌入式必须用C、与高级语言对比 | ★ 必读 |
| [02-指针与内存管理](docs/01-计算机基础与C语言/02-指针与内存管理.md) | 指针本质、内存布局、堆栈管理、野指针防范 | ★ 必读 |
| [03-位操作与寄存器编程](docs/01-计算机基础与C语言/03-位操作与寄存器编程.md) | 位运算、掩码、volatile、内存映射I/O | ★ 必读 |
| [04-数据结构在嵌入式中的应用](docs/01-计算机基础与C语言/04-数据结构在嵌入式中的应用.md) | 环形缓冲区、链表、状态机、队列 | ● 推荐 |
| [05-编译链接与Makefile](docs/01-计算机基础与C语言/05-编译链接与Makefile.md) | 编译流程、链接脚本、Makefile编写、CMake | ★ 必读 |
| [06-计算机体系结构基础](docs/01-计算机基础与C语言/06-计算机体系结构基础.md) | CPU架构、总线、缓存、流水线、中断 | ● 推荐 |

### Part 02: ARM体系结构

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [01-ARM架构概述与Cortex-M系列](docs/02-ARM体系结构/01-ARM架构概述与Cortex-M系列.md) | ARM发展史、Cortex-M0/M3/M4/M7对比 | ★ 必读 |
| [02-Cortex-M处理器核心](docs/02-ARM体系结构/02-Cortex-M处理器核心.md) | 寄存器组、工作模式、指令集、内存模型 | ★ 必读 |
| [03-存储系统与内存映射](docs/02-ARM体系结构/03-存储系统与内存映射.md) | Flash/SRAM/外设映射、MPU、位带操作 | ★ 必读 |
| [04-中断与异常处理](docs/02-ARM体系结构/04-中断与异常处理.md) | NVIC、优先级、向量表、中断延迟分析 | ★ 必读 |
| [05-CMSIS标准与HAL库](docs/02-ARM体系结构/05-CMSIS标准与HAL库.md) | CMSIS架构、HAL/LL库对比、性能分析 | ● 推荐 |
| [06-调试技术与工具链](docs/02-ARM体系结构/06-调试技术与工具链.md) | JTAG/SWD、GDB、Trace、性能分析工具 | ● 推荐 |

### Part 03: 嵌入式操作系统

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [01-RTOS概念与实时性](docs/03-嵌入式操作系统/01-RTOS概念与实时性.md) | 实时系统定义、硬实时vs软实时、调度器 | ★ 必读 |
| [02-FreeRTOS核心机制](docs/03-嵌入式操作系统/02-FreeRTOS核心机制.md) | 任务创建、调度、队列、信号量、内存管理 | ★ 必读 |
| [03-RT-Thread中国生态](docs/03-嵌入式操作系统/03-RT-Thread中国生态.md) | 内核架构、组件系统、软件包、FinSH Shell | ● 推荐 |
| [04-Zephyr现代RTOS](docs/03-嵌入式操作系统/04-Zephyr现代RTOS.md) | 构建系统、设备模型、网络栈、安全特性 | ● 推荐 |
| [05-任务调度算法深度](docs/03-嵌入式操作系统/05-任务调度算法深度.md) | 优先级调度、时间片、EDF、调度器实现 | ○ 了解 |
| [06-同步与通信机制](docs/03-嵌入式操作系统/06-同步与通信机制.md) | 互斥锁、条件变量、事件组、消息队列深度 | ● 推荐 |
| [07-RTOS选型与对比](docs/03-嵌入式操作系统/07-RTOS选型与对比.md) | FreeRTOS vs RT-Thread vs Zephyr全面对比 | ★ 必读 |

### Part 04: 嵌入式Linux

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [01-嵌入式Linux概述](docs/04-嵌入式Linux/01-嵌入式Linux概述.md) | 与桌面Linux区别、典型应用场景、系统架构 | ★ 必读 |
| [02-交叉编译与工具链](docs/04-嵌入式Linux/02-交叉编译与工具链.md) | GCC交叉编译、sysroot、交叉编译原理 | ★ 必读 |
| [03-Buildroot与Yocto](docs/04-嵌入式Linux/03-Buildroot与Yocto.md) | 构建系统对比、实战构建最小Linux | ● 推荐 |
| [04-U-Boot引导加载](docs/04-嵌入式Linux/04-U-Boot引导加载.md) | U-Boot启动流程、命令、移植、环境变量 | ● 推荐 |
| [05-Linux内核基础](docs/04-嵌入式Linux/05-Linux内核基础.md) | 内核配置、编译、模块机制、内核调试 | ● 推荐 |
| [06-设备树Device Tree](docs/04-嵌入式Linux/06-设备树Device Tree.md) | DTS语法、绑定、实战解析、调试技巧 | ★ 必读 |

### Part 05: 设备驱动开发

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [01-Linux驱动模型](docs/05-设备驱动开发/01-Linux驱动模型.md) | 总线-设备-驱动模型、sysfs、udev | ★ 必读 |
| [02-字符设备驱动](docs/05-设备驱动开发/02-字符设备驱动.md) | file_operations、ioctl、阻塞与非阻塞I/O | ★ 必读 |
| [03-块设备与网络设备](docs/05-设备驱动开发/03-块设备与网络设备.md) | 块设备框架、网络设备驱动、sk_buff | ○ 了解 |
| [04-Platform驱动框架](docs/05-设备驱动开发/04-Platform驱动框架.md) | platform_device、resource、probe/remove | ● 推荐 |
| [05-I2C与SPI子系统](docs/05-设备驱动开发/05-I2C与SPI子系统.md) | i2c_driver、spi_driver、设备注册 | ● 推荐 |
| [06-GPIO与中断子系统](docs/05-设备驱动开发/06-GPIO与中断子系统.md) | GPIO描述符、中断申请、底半部机制 | ★ 必读 |

### Part 06: 通信协议栈

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [01-UART深度解析](docs/06-通信协议栈/01-UART深度解析.md) | 帧格式、波特率、DMA传输、错误处理 | ★ 必读 |
| [02-CAN总线与汽车电子](docs/06-通信协议栈/02-CAN总线与汽车电子.md) | CAN协议、帧格式、仲裁、无人机CAN应用 | ● 推荐 |
| [03-以太网与LWIP](docs/06-通信协议栈/03-以太网与LWIP.md) | TCP/IP协议栈、LWIP移植、socket编程 | ● 推荐 |
| [04-MQTT与物联网协议](docs/06-通信协议栈/04-MQTT与物联网协议.md) | MQTT原理、QoS、云平台对接、CoAP对比 | ● 推荐 |
| [05-USB协议栈](docs/06-通信协议栈/05-USB协议栈.md) | USB协议基础、描述符、TinyUSB实战 | ○ 了解 |
| [06-无线协议BLE/WiFi/LoRa](docs/06-通信协议栈/06-无线协议BLEWiFiLoRa.md) | 三大无线协议对比、选型指南、无人机数传 | ● 推荐 |

### Part 07: 嵌入式安全与测试

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [01-嵌入式安全概述](docs/07-嵌入式安全与测试/01-嵌入式安全概述.md) | 威胁模型、攻击面、安全架构设计 | ● 推荐 |
| [02-安全启动与固件保护](docs/07-嵌入式安全与测试/02-安全启动与固件保护.md) | Secure Boot、固件签名、加密存储 | ● 推荐 |
| [03-单元测试与集成测试](docs/07-嵌入式安全与测试/03-单元测试与集成测试.md) | Unity/CMock、Mock技术、HIL测试 | ★ 必读 |
| [04-CI/CD与自动化测试](docs/07-嵌入式安全与测试/04-CICD与自动化测试.md) | GitHub Actions、Renode仿真、自动化流水线 | ● 推荐 |
| [05-代码质量与静态分析](docs/07-嵌入式安全与测试/05-代码质量与静态分析.md) | MISRA C、Cppcheck、Coverity、代码审查 | ● 推荐 |

### Part 08: 嵌入式AI与TinyML

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [01-TinyML概述](docs/08-嵌入式AI与TinyML/01-TinyML概述.md) | 边缘AI趋势、MCU vs MPU推理、应用场景 | ● 推荐 |
| [02-TensorFlow Lite Micro](docs/08-嵌入式AI与TinyML/02-TensorFlow Lite Micro.md) | TFLM架构、模型转换、部署流程 | ● 推荐 |
| [03-CMSIS-NN与边缘推理](docs/08-嵌入式AI与TinyML/03-CMSIS-NN与边缘推理.md) | ARM NN加速、量化技术、推理优化 | ○ 了解 |
| [04-嵌入式AI项目实战](docs/08-嵌入式AI与TinyML/04-嵌入式AI项目实战.md) | 关键词检测、异常检测、传感器融合 | ● 推荐 |
| [05-无人机视觉嵌入式部署](docs/08-嵌入式AI与TinyML/05-无人机视觉嵌入式部署.md) | 目标检测模型压缩、NPU加速、实时推理 | ○ 了解 |

### Part 09: 工程实战与就业

| 文档 | 内容概要 | 推荐 |
|------|----------|------|
| [01-嵌入式项目工程化](docs/09-工程实战与就业/01-嵌入式项目工程化.md) | 项目结构、代码规范、文档管理 | ★ 必读 |
| [02-版本控制与协作](docs/09-工程实战与就业/02-版本控制与协作.md) | Git工作流、分支策略、代码审查 | ★ 必读 |
| [03-嵌入式面试高频考点](docs/09-工程实战与就业/03-嵌入式面试高频考点.md) | C语言、操作系统、驱动、协议面试题 | ★ 必读 |
| [04-简历与项目经验](docs/09-工程实战与就业/04-简历与项目经验.md) | 简历模板、项目包装、STAR法则 | ● 推荐 |
| [05-行业趋势与职业规划](docs/09-工程实战与就业/05-行业趋势与职业规划.md) | 薪资水平、公司分类、发展路径 | ● 推荐 |
| [06-NASA F Prime飞控框架](docs/09-工程实战与就业/06-NASA F Prime飞控框架.md) | F Prime架构、组件模型、无人机应用 | ○ 了解 |

---

## 核心资源

### 经典书籍

| 书名 | 作者 | 主题 | 推荐 |
|------|------|------|------|
| 《嵌入式系统设计与实践》 | Elecia White | 系统设计方法论 | ★★★ |
| 《ARM Cortex-M权威指南》 | Joseph Yiu | ARM体系结构 | ★★★ |
| 《Linux设备驱动程序》 | Corbet等 | Linux驱动开发 | ★★★ |
| 《Advanced Programming in UNIX》 | Stevens | 系统编程 | ★★★ |
| 《Linux内核设计与实现》 | Robert Love | 内核原理 | ★★☆ |
| 《嵌入式实时操作系统》 | Jean Labrosse | RTOS原理 | ★★☆ |

### GitHub高分项目

| 项目 | Stars | 主题 |
|------|-------|------|
| [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr) | 15.2k | Zephyr RTOS |
| [RT-Thread/rt-thread](https://github.com/RT-Thread/rt-thread) | 12k | RT-Thread RTOS |
| [FreeRTOS/FreeRTOS](https://github.com/FreeRTOS/FreeRTOS) | 7.3k | FreeRTOS |
| [nasa/fprime](https://github.com/nasa/fprime) | 10.9k | NASA飞控框架 |
| [bootlin/training-materials](https://github.com/bootlin/training-materials) | 775 | 嵌入式Linux培训 |
| [tinyclub/linux-lab](https://github.com/tinyclub/linux-lab) | 1.2k | Linux内核学习 |
| [cpq/bare-metal-programming-guide](https://github.com/cpq/bare-metal-programming-guide) | 4.6k | 裸机编程指南 |
| [libopencm3/libopencm3](https://github.com/libopencm3/libopencm3) | 3.6k | 开源ARM库 |

### 中文教程资源

| 资源 | 网址 | 特色 |
|------|------|------|
| 韦东山百问网 | 100ask.net | 嵌入式Linux驱动 |
| 正点原子 | openedv.com | STM32+Linux |
| 野火 | embedfire.com | STM32+RTOS |
| RT-Thread文档 | rt-thread.io | 国产RTOS |

---

## 学习计划

### 8周速成计划（有MCU基础）

```
Week 1: Part 02 ARM体系结构 (6篇)
        └── 理解Cortex-M架构、中断、CMSIS

Week 2: Part 03 嵌入式操作系统 (7篇)
        └── 掌握FreeRTOS/RT-Thread，完成RTOS对比

Week 3: Part 04 嵌入式Linux (6篇)
        └── 交叉编译、Buildroot、设备树

Week 4: Part 05 设备驱动开发 (6篇)
        └── 字符设备、Platform驱动、I2C/SPI子系统

Week 5: Part 06 通信协议栈 (6篇)
        └── UART深度、CAN总线、MQTT、无线协议

Week 6: Part 07 嵌入式安全与测试 (5篇)
        └── 安全启动、单元测试、CI/CD

Week 7: Part 08 嵌入式AI (5篇)
        └── TinyML概述、TFLM、CMSIS-NN

Week 8: Part 09 工程实战与就业 (6篇)
        └── 面试准备、简历包装、NASA F Prime
```

### 12周深入计划（零基础）

```
Week 1-2:  Part 01 计算机基础与C语言 (6篇)
           └── 打牢C语言和计算机体系基础

Week 3-4:  Part 02 ARM体系结构 (6篇)
           └── 深入理解ARM Cortex-M

Week 5-6:  Part 03 嵌入式操作系统 (7篇)
           └── 掌握RTOS核心概念和三大RTOS

Week 7-8:  Part 04 嵌入式Linux (6篇)
           └── 构建嵌入式Linux系统

Week 9:    Part 05 设备驱动开发 (6篇)
           └── Linux驱动开发实战

Week 10:   Part 06 通信协议栈 (6篇)
           └── 掌握常用通信协议

Week 11:   Part 07 + 08 安全与AI (10篇)
           └── 嵌入式安全和AI前沿

Week 12:   Part 09 工程实战与就业 (6篇)
           └── 面试准备和职业规划
```

---

## 如何使用

### 按角色进入

**零基础新手** → 从 [Part 01](docs/01-计算机基础与C语言/) 开始，配合 [MCU-Learning](https://github.com/Qxy661/MCU-Learning) 的硬件基础

**有MCU经验** → 直接进入 [Part 02 ARM架构](docs/02-ARM体系结构/) 或 [Part 03 RTOS](docs/03-嵌入式操作系统/)

**求职者** → 重点阅读 [Part 09 面试指南](docs/09-工程实战与就业/)，配合 [Part 03](docs/03-嵌入式操作系统/) 和 [Part 05](docs/05-设备驱动开发/) 复习

**科研方向** → [Part 07 安全](docs/07-嵌入式安全与测试/) + [Part 08 AI](docs/08-嵌入式AI与TinyML/) + [NASA F Prime](docs/09-工程实战与就业/06-NASA F Prime飞控框架.md)

---

## 引用

```bibtex
@misc{embedded-systems-learning-2026,
  title={Embedded Systems Learning: A Comprehensive Guide},
  author={Qxy661},
  year={2026},
  howpublished={\url{https://github.com/Qxy661/Embedded-Systems-Learning}},
  note={54 documents covering ARM, RTOS, Linux, drivers, protocols, security, and TinyML}
}
```

---

## 致谢

> 感谢 RT-Thread、Zephyr、FreeRTOS 开源社区的贡献。
> 感谢韦东山、正点原子、野火等中文嵌入式教育者的持续输出。
> 感谢 NASA JPL 开源 F Prime 飞控框架。

---

<p align="center">
<b>如果这个项目对你有帮助，请给一个 Star ⭐</b>
</p>
