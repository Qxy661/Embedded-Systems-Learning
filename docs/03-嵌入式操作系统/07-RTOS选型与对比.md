# RTOS 选型与对比

> 预计阅读：22 分钟 | 前置知识：RTOS 概念、FreeRTOS/RT-Thread/Zephyr 基础

---

## 主流 RTOS 总览

### 五大 RTOS 对比表

| 特性 | FreeRTOS | RT-Thread | Zephyr | NuttX | ThreadX |
|------|----------|-----------|--------|-------|---------|
| **诞生年份** | 2003 | 2006 | 2016 | 2007 | 1997 |
| **许可证** | MIT | Apache 2.0 | Apache 2.0 | BSD | MIT (2023) |
| **维护者** | Amazon | RT-Thread 社区 | Linux 基金会 | Apache | Microsoft |
| **最小 ROM** | ~5 KB | ~3 KB (Nano) | ~8 KB | ~8 KB | ~2 KB |
| **最小 RAM** | ~1 KB | ~1 KB | ~2 KB | ~2 KB | ~1 KB |
| **架构支持** | 40+ | 10+ | 20+ | 15+ | 10+ |
| **认证** | IEC 61508, ISO 26262 | - | - | - | IEC 61508 |
| **POSIX 兼容** | 部分 | 部分 | 部分 | 完整 | 部分 |
| **中文社区** | 一般 | 活跃 | 一般 | 小 | 小 |
| **软件包** | 有限 | 450+ | 丰富 | 丰富 | 有限 |
| **网络栈** | lwIP | lwIP/SAL | 原生 | 原生 | NetX |
| **文件系统** | 第三方 | 内置 | LittleFS | 多种 | FileX |
| **GUI** | 第三方 | LVGL | LVGL | LVGL | GUIX |
| **UAV 使用** | 教育项目 | 国内无人机 | IoT | PX4 | 较少 |

---

## 详细特性对比

### 内核特性

| 特性 | FreeRTOS | RT-Thread | Zephyr | NuttX | ThreadX |
|------|----------|-----------|--------|-------|---------|
| 抢占式调度 | 是 | 是 | 是 | 是 | 是 |
| 时间片轮转 | 是 | 是 | 是 | 是 | 是 |
| 同优先级 FIFO | 否 | 是 | 是 | 是 | 否 |
| 信号量 | 是 | 是 | 是 | 是 | 是 |
| 互斥锁 | 是 | 是 | 是 | 是 | 是 |
| 事件组 | 组件 | 是 | 是 | 是 | 是 |
| 消息队列 | 是 | 是 | 是 | 是 | 是 |
| 邮箱 | 否 | 是 | 否 | 否 | 是 |
| 管道 | 否 | 否 | 是 | 是 | 否 |
| 软件定时器 | 是 | 是 | 是 | 是 | 是 |
| 任务通知 | 是 | 否 | 否 | 否 | 否 |
| 内存池 | 否 | 是 | 是 | 是 | 是 |
| 优先级继承 | 是 | 是 | 是 | 是 | 是 |
| 优先级天花板 | 否 | 否 | 是 | 是 | 否 |

### 集成功能

| 功能 | FreeRTOS | RT-Thread | Zephyr | NuttX | ThreadX |
|------|----------|-----------|--------|-------|---------|
| TCP/IP | lwIP | lwIP/SAL | 原生 | 原生 | NetX |
| BLE | 第三方 | NimBLE | 原生 | 第三方 | - |
| WiFi | 第三方 | 组件 | 原生 | 原生 | - |
| USB | 第三方 | 组件 | 原生 | 原生 | USBX |
| Shell | 第三方 | FinSH | Shell | NSH | - |
| 日志 | 第三方 | ULOG | LOG | syslog | - |
| 设备模型 | 无 | 完整 | Devicetree | 完整 | 无 |
| OTA | 第三方 | 组件 | MCUboot | 第三方 | - |
| 安全 | - | - | PSA/MCUboot | - | - |

---

## RTOS 选型决策树

```mermaid
graph TD
    START["选择 RTOS"] --> Q1{"Flash/RAM 极度受限?<br/>(< 16KB Flash)"}

    Q1 -->|"是"| THREADX["ThreadX<br/>最小 2KB ROM"]
    Q1 -->|"否"| Q2{"需要完整 POSIX 兼容?"}

    Q2 -->|"是"| NUTTX["NuttX<br/>POSIX 兼容最好"]
    Q2 -->|"否"| Q3{"需要丰富生态和社区?"}

    Q3 -->|"中国生态优先"| RTTHREAD["RT-Thread<br/>450+ 软件包<br/>活跃中文社区"]
    Q3 -->|"国际生态优先"| Q4{"需要安全认证?"}

    Q4 -->|"是 (IEC/ISO)"| FREERTOS["FreeRTOS<br/>AWS 支持<br/>安全认证"]
    Q4 -->|"否"| Q5{"需要 BLE/WiFi?"}

    Q5 -->|"是"| ZEPHYR["Zephyr<br/>原生 BLE/WiFi<br/>Devicetree"]
    Q5 -->|"否"| Q6{"项目复杂度?"}

    Q6 -->|"简单"| FREERTOS2["FreeRTOS<br/>最简单"]
    Q6 -->|"复杂"| ZEPHYR2["Zephyr 或 RT-Thread<br/>功能丰富"]

    style FREERTOS fill:#FF9800,color:#fff
    style RTTHREAD fill:#4CAF50,color:#fff
    style ZEPHYR fill:#2196F3,color:#fff
    style NUTTX fill:#9C27B0,color:#fff
    style THREADX fill:#F44336,color:#fff
```

---

## 飞控系统 RTOS 选择

### 开源飞控的 RTOS 选择

| 飞控系统 | RTOS | 选择原因 |
|----------|------|---------|
| PX4 | NuttX | POSIX 兼容，代码可移植到 Linux |
| ArduPilot | ChibiOS | 极小开销，实时性好 |
| Betaflight | 无 (裸机) | 极致性能，16kHz 控制环路 |
| iNav | 无 (裸机) | 类似 Betaflight |
| Cleanflight | 无 (裸机) | 早期飞控 |

### 飞控 RTOS 选型分析

```c
/* 飞控系统 RTOS 选型考量 */

/*
 * 1. 实时性要求
 *    - 姿态控制环路: 1kHz (1ms 周期)
 *    - 最坏情况延迟: < 100us
 *    - 所有 RTOS 都能满足
 *
 * 2. 资源占用
 *    - STM32F407: 1MB Flash, 192KB RAM
 *    - 完整飞控固件: 500KB-800KB Flash
 *    - RTOS 内核开销:
 *      FreeRTOS:  ~10KB Flash, ~2KB RAM
 *      RT-Thread: ~30KB Flash, ~10KB RAM
 *      NuttX:     ~50KB Flash, ~20KB RAM
 *
 * 3. 驱动生态
 *    - IMU (MPU6050/ICM20948)
 *    - GPS (u-blox)
 *    - 气压计 (BMP280)
 *    - 磁力计 (QMC5883L)
 *    - 电调 (DShot/BLHeli)
 *    - 遥控器 (SBUS/CRSF)
 *
 * 4. 通信协议
 *    - MAVLink (PX4 生态)
 *    - CRSF (TBS 遥控器)
 *    - MSP (Betaflight 兼容)
 */
```

### 无人机选型建议

| 无人机类型 | 推荐 RTOS | 理由 |
|-----------|----------|------|
| 教育/研究无人机 | FreeRTOS | 学习资源多，简单易用 |
| 工业级无人机 | RT-Thread 或 NuttX | 生态丰富，功能完整 |
| 竞速穿越机 | 裸机 | 极致性能，无 RTOS 开销 |
| IoT 无人机 | Zephyr | 原生 BLE/WiFi，网络能力强 |
| 安全关键无人机 | FreeRTOS (认证版) | IEC 61508 认证 |

---

## RTOS 迁移指南

### FreeRTOS 到 RT-Thread 迁移

```c
/* FreeRTOS API → RT-Thread API 对照表 */

/* 任务创建 */
/* FreeRTOS: */
xTaskCreate(task_func, "name", stack_size, param, priority, &handle);
/* RT-Thread: */
rt_thread_create("name", task_func, param, stack_size, priority, 10);

/* 延迟 */
/* FreeRTOS: */
vTaskDelay(pdMS_TO_TICKS(100));
/* RT-Thread: */
rt_thread_mdelay(100);

/* 信号量 */
/* FreeRTOS: */
SemaphoreHandle_t sem = xSemaphoreCreateBinary();
xSemaphoreTake(sem, portMAX_DELAY);
xSemaphoreGive(sem);
/* RT-Thread: */
rt_sem_t sem = rt_sem_create("sem", 0, RT_IPC_FLAG_FIFO);
rt_sem_take(sem, RT_WAITING_FOREVER);
rt_sem_release(sem);

/* 互斥锁 */
/* FreeRTOS: */
SemaphoreHandle_t mutex = xSemaphoreCreateMutex();
xSemaphoreTake(mutex, portMAX_DELAY);
xSemaphoreGive(mutex);
/* RT-Thread: */
rt_mutex_t mutex = rt_mutex_create("mutex", RT_IPC_FLAG_FIFO);
rt_mutex_take(mutex, RT_WAITING_FOREVER);
rt_mutex_release(mutex);

/* 消息队列 */
/* FreeRTOS: */
QueueHandle_t q = xQueueCreate(10, sizeof(msg_t));
xQueueSend(q, &msg, pdMS_TO_TICKS(100));
xQueueReceive(q, &msg, portMAX_DELAY);
/* RT-Thread: */
rt_mq_t mq = rt_mq_create("mq", sizeof(msg_t), 10, RT_IPC_FLAG_FIFO);
rt_mq_send(mq, &msg, sizeof(msg));
rt_mq_recv(mq, &msg, sizeof(msg), RT_WAITING_FOREVER);
```

### 代码结构迁移

```c
/* FreeRTOS 风格 */
void task_func(void *param)
{
    while (1) {
        do_work();
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}

int main(void)
{
    hardware_init();
    xTaskCreate(task_func, "Task", 256, NULL, 2, NULL);
    vTaskStartScheduler();
}

/* RT-Thread 风格 */
void task_entry(void *param)
{
    while (1) {
        do_work();
        rt_thread_mdelay(10);
    }
}

int main(void)
{
    rt_thread_t tid = rt_thread_create("Task", task_entry, NULL,
                                        512, 10, 10);
    rt_thread_startup(tid);
    return 0;
}

/* 或使用自动初始化 */
static int task_init(void)
{
    rt_thread_create("Task", task_entry, NULL, 512, 10, 10);
    return 0;
}
INIT_APP_EXPORT(task_init);
```

---

## 性能基准测试

### 上下文切换时间

| RTOS | Cortex-M4 @ 168MHz | 说明 |
|------|-------------------|------|
| FreeRTOS | ~1 us | 基本上下文切换 |
| RT-Thread | ~1.5 us | 含优先级查找 |
| Zephyr | ~1.2 us | 含位图调度 |
| NuttX | ~1.3 us | POSIX 兼容开销 |
| ThreadX | ~0.8 us | 最小开销 |

*注：实际时间取决于具体配置和优化级别*

### 内存占用

| RTOS | 最小配置 ROM | 最小配置 RAM | 典型配置 ROM | 典型配置 RAM |
|------|------------|------------|------------|------------|
| FreeRTOS | 5 KB | 1 KB | 15 KB | 5 KB |
| RT-Thread Nano | 3 KB | 1 KB | 10 KB | 3 KB |
| RT-Thread Standard | 30 KB | 10 KB | 100 KB | 30 KB |
| Zephyr | 8 KB | 2 KB | 50 KB | 20 KB |
| NuttX | 8 KB | 2 KB | 40 KB | 15 KB |
| ThreadX | 2 KB | 1 KB | 8 KB | 3 KB |

---

## 评估清单

### RTOS 选型评估清单

```
□ 内核特性
  □ 抢占式调度
  □ 时间片轮转
  □ 优先级继承
  □ 中断延迟 < 10us

□ 资源占用
  □ Flash 占用 < 可用空间的 30%
  □ RAM 占用 < 可用空间的 20%
  □ 栈大小可配置

□ 驱动生态
  □ 目标 MCU 原生支持
  □ 外设驱动完善（UART/SPI/I2C/GPIO）
  □ DMA 支持

□ 通信协议
  □ TCP/IP 栈
  □ BLE/WiFi（如需要）
  □ USB（如需要）

□ 开发工具
  □ IDE 支持
  □ 调试器支持
  □ 文档质量

□ 社区与支持
  □ 活跃的社区
  □ 中文支持（如需要）
  □ 商业支持选项

□ 认证与安全
  □ 功能安全认证（如需要）
  □ 安全启动（如需要）
  □ OTA 升级支持

□ 长期维护
  □ 版本更新频率
  □ 向后兼容性
  □ 许可证友好
```

---

## 关键资源

- [FreeRTOS vs Zephyr 对比 (Zephyr 官方)](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)
- [RT-Thread vs FreeRTOS (RT-Thread 社区)](https://www.rt-thread.io/)
- [RTOS 选型指南 (Embedded Artistry)](https://embeddedartistry.com/)
- [NuttX vs Zephyr (Apache NuttX)](https://nuttx.apache.org/)

## 延伸阅读

- [01-RTOS概念与实时性](./01-RTOS概念与实时性.md) — 实时性基础
- [02-FreeRTOS核心机制](./02-FreeRTOS核心机制.md) — FreeRTOS 详解
- [03-RT-Thread中国生态](./03-RT-Thread中国生态.md) — RT-Thread 详解
- [04-Zephyr现代RTOS](./04-Zephyr现代RTOS.md) — Zephyr 详解

## 思考题

1. 如果你正在开发一个面向中国市场的 IoT 产品，需要 BLE 连接和 OTA 升级，你会选择哪个 RTOS？请给出理由。
2. PX4 飞控选择 NuttX 而不是 FreeRTOS 的主要原因是什么？这对飞控系统的开发有什么影响？
3. ThreadX 在 2023 年开源后（MIT 许可证），它对嵌入式 RTOS 市场格局会产生什么影响？

<details>
<summary>参考答案</summary>

1. 推荐 RT-Thread。理由：(1) 中国社区最活跃，中文文档和支持最完善；(2) 450+ 软件包中有丰富的 IoT 组件（MQTT、BLE、OTA）；(3) RT-Thread Studio IDE 降低了开发门槛；(4) Apache 2.0 许可证对商业友好。Zephyr 也是好选择（原生 BLE 支持更强），但中文社区不如 RT-Thread。

2. PX4 选择 NuttX 的主要原因是 POSIX 兼容性。PX4 的很多算法模块（如 EKF、路径规划）最初在 Linux 上开发和测试，NuttX 的 POSIX 兼容使这些代码可以直接移植到嵌入式平台，无需重写。此外，NuttX 的完整 Unix-like API（open/read/write/ioctl）使驱动开发模式与 Linux 一致，降低了开发者的学习成本。

3. ThreadX 开源的影响：(1) 最小的 RTOS（2KB ROM）现在可以免费商用，对资源受限项目有吸引力；(2) Microsoft 的背书增强了其可信度；(3) 与 Azure IoT 的集成对云连接项目有利；(4) 但 ThreadX 的生态（软件包、社区）远不如 FreeRTOS 和 Zephyr，短期内不会大幅改变市场格局；(5) 长期来看，可能会吸引更多对资源占用敏感的开发者。

</details>
