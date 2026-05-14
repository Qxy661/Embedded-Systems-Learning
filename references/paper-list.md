# 嵌入式系统参考文献与资源清单

> 本文档整理了嵌入式系统领域的关键论文、书籍和技术参考，按主题分类。

---

## 一、ARM架构与处理器

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| ARM Cortex-M3 Technical Reference Manual | ARM Holdings | 2010 | ARM架构 | Cortex-M3处理器官方技术参考手册 |
| ARM Cortex-M4 Technical Reference Manual | ARM Holdings | 2010 | ARM架构 | Cortex-M4处理器技术参考，含DSP和FPU |
| The Definitive Guide to ARM Cortex-M3/Cortex-M4 | Joseph Yiu | 2014 | ARM权威指南 | ARM Cortex-M系列最权威的中文参考书 |
| ARM Architecture Reference Manual (ARMv7-M) | ARM Holdings | 2018 | 指令集架构 | ARMv7-M架构参考手册，中断/异常模型 |
| CMSIS-NN: Efficient Neural Network Kernels for ARM Cortex-M | Lai et al. (ARM) | 2018 | 神经网络加速 | ARM官方CMSIS-NN库论文，MCU上的NN推理优化 |
| ARM TrustZone Technology for ARMv8-M | ARM Holdings | 2020 | 安全扩展 | ARMv8-M TrustZone安全技术白皮书 |

## 二、实时操作系统（RTOS）

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| FreeRTOS Reference Manual | Richard Barry | 2020 | FreeRTOS | FreeRTOS官方参考手册 |
| RT-Thread Programming Guide | RT-Thread Community | 2024 | RT-Thread | RT-Thread编程指南，含内核和组件 |
| Zephyr Project Documentation | Zephyr Project | 2024 | Zephyr | Zephyr官方文档，含设备模型和网络栈 |
| Real-Time Systems | Jane W. S. Liu | 2000 | 实时系统理论 | 实时系统调度理论的经典教材 |
| Rate Monotonic Analysis for Real-Time Systems | Sha et al. | 2009 | 调度分析 | 速率单调调度（RMS）的理论基础和分析方法 |
| An Earliest Deadline First Scheduling Algorithm | Mok & Dertouzos | 1978 | EDF调度 | 最早截止期限优先调度算法的原始论文 |
| A Comparison of RTOS: FreeRTOS, RT-Thread, and Zephyr | Various | 2023 | RTOS对比 | 三大RTOS在性能、资源占用、生态方面的对比分析 |
| SafeRTOS Certification | Wittenstein | 2019 | 安全RTOS | SafeRTOS通过IEC 61508认证的技术文档 |

## 三、Linux内核与嵌入式Linux

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| Linux Kernel Development | Robert Love | 2010 | 内核设计 | Linux内核设计与实现，进程/内存/文件系统 |
| Linux Device Drivers (3rd Edition) | Corbet, Rubini, Kroah-Hartman | 2005 | 设备驱动 | Linux设备驱动开发的"圣经" |
| Understanding the Linux Kernel (3rd Edition) | Bovet & Cesati | 2005 | 内核深入 | 深入理解Linux内核实现细节 |
| Device Tree Specification | Devicetree.org | 2023 | 设备树 | 设备树规范官方文档 |
| Buildroot Manual | Buildroot Community | 2024 | 构建系统 | Buildroot嵌入式Linux构建系统文档 |
| Yocto Project Documentation | Yocto Project | 2024 | 构建系统 | Yocto项目官方文档，BitBake和Poky |
| U-Boot Documentation | DENX | 2024 | Bootloader | U-Boot官方文档和移植指南 |
| Real-Time Linux | Linux Foundation | 2023 | PREEMPT_RT | Linux实时补丁PREEMPT_RT技术文档 |

## 四、嵌入式安全

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| The IoT Security Foundation Best Practice Guidelines | IoTSF | 2023 | IoT安全 | 物联网安全最佳实践指南 |
| Secure Boot for Embedded Systems | WolfSSL | 2022 | 安全启动 | 嵌入式安全启动实现方案白皮书 |
| Firmware Security: Methods, Limitations, and Future | Almakhdhub et al. | 2020 | 固件安全 | 固件安全分析方法和攻击面综述 |
| MISRA C:2012 Guidelines | MISRA | 2012 | 编码规范 | MISRA C:2012编码规范，嵌入式C安全编码 |
| IoT Security Maturity Model | IoT Security Foundation | 2023 | 安全成熟度 | IoT安全成熟度评估模型 |
| PSA Certified Security Framework | ARM | 2022 | 平台安全 | ARM平台安全架构PSA认证框架 |

## 五、嵌入式AI与TinyML

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| TensorFlow Lite Micro: Embedded ML on MCUs | Google | 2021 | TFLM | TensorFlow Lite Micro架构和部署 |
| CMSIS-NN: Efficient Neural Network Kernels | Lai et al. | 2018 | NN加速 | ARM Cortex-M上的NN推理优化 |
| TinyML: Machine Learning with TensorFlow Lite | Warden & Situnayake | 2019 | TinyML入门 | TinyML领域的入门经典书籍 |
| MCUNet: Tiny Deep Learning on IoT Devices | Lin et al. | 2020 | 模型压缩 | MCU上的深度学习模型设计与部署 |
| Edge Impulse Documentation | Edge Impulse | 2024 | 边缘AI平台 | Edge Impulse边缘AI开发平台文档 |
| ONNX Runtime for Embedded Devices | Microsoft | 2023 | 推理引擎 | ONNX Runtime在嵌入式设备上的部署 |
| Visual Wake Words Dataset and Models | Chowdhery et al. | 2019 | 视觉关键词 | TinyML基准任务：视觉唤醒词 |

## 六、通信协议

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| MQTT Version 5.0 Specification | OASIS | 2019 | MQTT协议 | MQTT 5.0协议规范官方文档 |
| CAN Specification Version 2.0 | Robert Bosch GmbH | 1991 | CAN总线 | CAN总线协议原始规范 |
| Bluetooth Core Specification v5.3 | Bluetooth SIG | 2021 | BLE协议 | 蓝牙5.3核心规范 |
| LoRaWAN Specification | LoRa Alliance | 2021 | LoRa协议 | LoRaWAN网络协议规范 |
| USB 2.0 Specification | USB-IF | 2000 | USB协议 | USB 2.0协议规范 |
| LwIP - A Lightweight TCP/IP Stack | Adam Dunkels | 2001 | TCP/IP | 轻量级TCP/IP协议栈设计论文 |
| CoAP: Constrained Application Protocol | IETF RFC 7252 | 2014 | CoAP协议 | 受限应用协议规范，物联网专用 |

## 七、工程实践与工具

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| Pro Git (2nd Edition) | Scott Chacon | 2014 | Git版本控制 | Git权威教程，免费在线阅读 |
| Test-Driven Development for Embedded C | James Grenning | 2011 | TDD | 嵌入式C的测试驱动开发实践 |
| Making Embedded Systems (2nd Edition) | Elecia White | 2023 | 系统设计 | 嵌入式系统设计与实践，工程方法论 |
| Continuous Integration for Embedded Systems | Various | 2022 | CI/CD | 嵌入式CI/CD最佳实践 |
| Renode - Virtual Development Framework | Antmicro | 2024 | 仿真平台 | Renode嵌入式仿真平台文档 |
| NASA F Prime: A Flight Software Framework | NASA JPL | 2023 | 飞控框架 | NASA开源飞控软件框架F Prime |

## 八、学术期刊与会议

| 期刊/会议 | 简称 | 影响因子 | 主题 |
|----------|------|---------|------|
| ACM Transactions on Embedded Computing Systems | TECS | 2.0 | 嵌入式计算 |
| IEEE Transactions on Industrial Electronics | TIE | 7.7 | 工业电子 |
| IEEE Internet of Things Journal | IoT-J | 8.2 | 物联网 |
| Real-Time Systems Journal | RTS | 2.0 | 实时系统 |
| Design Automation Conference | DAC | - | 设计自动化 |
| Embedded Systems Week | ESWEEK | - | 嵌入式系统 |
| International Conference on Embedded Software | EMSOFT | - | 嵌入式软件 |

## 九、中文推荐书籍

| 书名 | 作者 | 出版社 | 主题 |
|------|------|--------|------|
| 《嵌入式系统设计与实践》 | Elecia White | 机械工业出版社 | 系统设计方法论 |
| 《ARM Cortex-M3权威指南》 | 宋岩（译） | 北京航空航天大学出版社 | ARM架构入门 |
| 《Linux设备驱动程序》 | 魏永明（译） | 中国电力出版社 | Linux驱动开发 |
| 《深入理解Linux内核》 | 陈莉君（译） | 中国电力出版社 | 内核原理 |
| 《嵌入式实时操作系统》 | 刘火良 | 机械工业出版社 | FreeRTOS实战 |
| 《RT-Thread内核实现与应用开发》 | RT-Thread社区 | 机械工业出版社 | RT-Thread实战 |
| 《STM32库开发实战指南》 | 刘火良 | 机械工业出版社 | STM32开发 |

---

## 使用建议

1. **入门阶段**：先读中文书籍建立基础，再读英文文档深入
2. **中级阶段**：精读官方文档（ARM TRM、Linux Device Drivers）
3. **高级阶段**：关注学术论文和行业白皮书
4. **持续学习**：订阅IEEE/ACM期刊，关注嵌入式领域会议
