# RTOS 概念与实时性

> 预计阅读：18 分钟 | 前置知识：计算机体系结构、中断与异常处理

---

## 什么是实时系统

实时系统的核心特征不是"快"，而是**确定性**——系统必须在规定的时间内完成响应。

### 实时性的分类

```mermaid
graph TB
    subgraph 实时性分类
        HARD["硬实时 (Hard Real-Time)<br/>错过截止时间 = 系统失败<br/>例：飞控、ABS 刹车、心脏起搏器"]
        FIRM["固实时 (Firm Real-Time)<br/>偶尔错过可接受，但结果无价值<br/>例：视频编解码、网络路由"]
        SOFT["软实时 (Soft Real-Time)<br/>偶尔错过可接受，结果仍有价值<br/>例：UI 响应、音频播放"]
    end

    HARD -->|"严格程度递减"| FIRM
    FIRM -->|"严格程度递减"| SOFT

    style HARD fill:#F44336,color:#fff
    style FIRM fill:#FF9800,color:#fff
    style SOFT fill:#4CAF50,color:#fff
```

### 硬实时 vs 软实时对比

| 特性 | 硬实时 | 软实时 |
|------|--------|--------|
| 截止时间 | 必须满足 | 尽量满足 |
| 错过后果 | 灾难性（生命/财产损失） | 性能降级（用户体验差） |
| 可预测性 | 必须确定 | 统计性保证 |
| 典型响应时间 | us - ms 级 | ms - s 级 |
| 典型应用 | 飞控、汽车、医疗 | 视频、音频、Web |

---

## RTOS vs GPOS

### 核心区别

```mermaid
graph TB
    subgraph RTOS["实时操作系统 (RTOS)"]
        R1["确定性调度"]
        R2["最小中断延迟"]
        R3["优先级抢占"]
        R4["无虚拟内存"]
        R5["静态内存管理"]
        R6["极小体积"]
    end

    subgraph GPOS["通用操作系统 (GPOS)"]
        G1["吞吐量优化"]
        G2["公平调度"]
        G3["虚拟内存"]
        G4["动态内存管理"]
        G5["丰富功能"]
        G6["大体积"]
    end

    style RTOS fill:#4CAF50,color:#fff
    style GPOS fill:#2196F3,color:#fff
```

### 全面对比表

| 特性 | RTOS | GPOS (Linux/Windows) |
|------|------|---------------------|
| 调度目标 | 确定性响应时间 | 吞吐量最大化 |
| 中断延迟 | < 10 us（典型） | 10-100 us（不可预测） |
| 调度延迟 | < 1 us | 1-10 ms |
| 内存管理 | 静态分配为主 | 虚拟内存 + 页交换 |
| 最小 RAM | 1-10 KB | 64 MB+ |
| 最小 Flash | 4-100 KB | 数百 MB |
| 任务数量 | 通常 < 100 | 数百到数千 |
| 任务切换时间 | 1-10 us | 10-100 us |
| 文件系统 | 可选 | 必须 |
| 网络协议栈 | 可选 | 必须 |
| 用户界面 | 无或简单 | 复杂 GUI |
| 典型硬件 | Cortex-M | Cortex-A / x86 |

---

## RTOS 核心架构

### RTOS 组件架构图

```mermaid
graph TB
    subgraph 应用层
        TASK1["任务 1: 传感器采集"]
        TASK2["任务 2: 飞控算法"]
        TASK3["任务 3: 通信协议"]
        TASK4["任务 4: 状态监控"]
    end

    subgraph RTOS内核
        SCH["调度器 (Scheduler)<br/>优先级抢占 + 时间片轮转"]
        IPC["同步与通信<br/>信号量/互斥锁/队列/事件"]
        MEM["内存管理<br/>静态池/堆管理"]
        TIME["时间管理<br/>系统节拍/软件定时器"]
        ISR["中断管理<br/>中断延迟处理/任务通知"]
    end

    subgraph 硬件抽象层
        ARCH["处理器架构相关代码<br/>上下文切换/中断入口"]
        TICK["系统节拍定时器<br/>SysTick / Timer"]
    end

    subgraph 硬件
        CPU["Cortex-M CPU"]
        PERIPH["外设"]
    end

    TASK1 --> SCH
    TASK2 --> SCH
    TASK3 --> IPC
    TASK4 --> IPC
    SCH --> ARCH
    IPC --> SCH
    MEM --> ARCH
    TIME --> TICK
    ARCH --> CPU
    TICK --> CPU
    ISR --> SCH

    style SCH fill:#F44336,color:#fff
    style IPC fill:#4CAF50,color:#fff
    style ARCH fill:#2196F3,color:#fff
```

---

## 调度器类型

### 1. 协作式调度（Cooperative）

```c
/*
 * 协作式调度：任务必须主动放弃 CPU
 * 优点：简单，无竞态条件
 * 缺点：一个任务不放弃 CPU，其他任务无法运行
 */

/* 协作式任务结构 */
typedef struct {
    void (*task_func)(void);
    uint32_t period_ms;
    uint32_t last_run_ms;
} coop_task_t;

void cooperative_scheduler(coop_task_t *tasks, uint32_t count)
{
    uint32_t now = get_tick_ms();
    for (uint32_t i = 0; i < count; i++) {
        if (now - tasks[i].last_run_ms >= tasks[i].period_ms) {
            tasks[i].task_func();       /* 任务运行直到返回 */
            tasks[i].last_run_ms = now;
        }
    }
}
```

### 2. 抢占式调度（Preemptive）

```c
/*
 * 抢占式调度：高优先级任务可以打断低优先级任务
 * 优点：响应快，实时性好
 * 缺点：需要互斥保护共享资源
 */

/* 任务控制块 */
typedef struct tcb {
    uint32_t *stack_ptr;       /* 当前栈指针 */
    uint8_t   priority;        /* 优先级 */
    uint8_t   state;           /* 任务状态 */
    uint16_t  time_slice;      /* 时间片 */
    struct tcb *next;          /* 链表指针 */
} tcb_t;
```

### 3. 时间片轮转（Round-Robin）

```
相同优先级的任务轮流执行，每个任务分配固定的时间片：

任务 A (优先级 3) ──┤ 5ms ├──┤    ├──┤ 5ms ├──┤    ├──
任务 B (优先级 3) ──┤      ├──┤ 5ms ├──┤      ├──┤ 5ms ├──
任务 C (优先级 5) ────────────────────────────────────────────
                 （更高优先级，可以打断 A 和 B）

时间轴: |----5ms----|----5ms----|----5ms----|----5ms----|
```

---

## 中断延迟分析

### 中断延迟的组成

```
中断响应时间 = 信号同步 + 当前指令完成 + 入栈 + 向量获取 + ISR 入口

+-----------------+------------------+----------------+----------------+----------------+
| 信号同步        | 当前指令完成     | 自动入栈       | 向量获取       | ISR 入口       |
| 1-2 周期        | 1-12 周期        | 8 周期         | 1-2 周期       | 1-3 周期       |
+-----------------+------------------+----------------+----------------+----------------+

Cortex-M4 @ 168MHz:
  最小延迟: 12 周期 = 71 ns
  典型延迟: 16 周期 = 95 ns
  最大延迟: 28 周期 = 167 ns
```

### RTOS 引入的额外延迟

```
RTOS 中断响应时间 = 硬件中断延迟 + 内核中断入口 + ISR 执行 + 调度延迟 + 上下文切换

+------------------+----------------+----------------+----------------+----------------+
| 硬件中断延迟     | 内核中断入口   | ISR 执行       | 调度延迟       | 上下文切换     |
| 12-28 周期       | 10-20 周期     | 用户代码       | 20-50 周期     | 30-60 周期     |
+------------------+----------------+----------------+----------------+----------------+

FreeRTOS 典型值:
  中断到任务切换: 约 100-200 周期 = 0.6-1.2 us @ 168MHz
```

---

## 为什么飞控需要 RTOS

### 飞控系统的任务需求

```mermaid
graph TB
    subgraph 飞控任务
        T1["IMU 数据采集<br/>优先级: 最高<br/>周期: 1ms (1kHz)<br/>截止时间: < 500us"]
        T2["姿态解算<br/>优先级: 高<br/>周期: 1ms<br/>截止时间: < 200us"]
        T3["PID 控制<br/>优先级: 高<br/>周期: 1ms<br/>截止时间: < 100us"]
        T4["电调输出<br/>优先级: 高<br/>周期: 1ms<br/>截止时间: < 50us"]
        T5["GPS 数据处理<br/>优先级: 中<br/>周期: 100ms"]
        T6["遥控器接收<br/>优先级: 中<br/>周期: 20ms"]
        T7["遥测发送<br/>优先级: 低<br/>周期: 100ms"]
        T8["日志记录<br/>优先级: 最低<br/>周期: 1000ms"]
    end

    T1 --> T2
    T2 --> T3
    T3 --> T4

    style T1 fill:#F44336,color:#fff
    style T2 fill:#FF5722,color:#fff
    style T3 fill:#FF9800,color:#fff
    style T4 fill:#FFC107,color:#000
    style T7 fill:#4CAF50,color:#fff
    style T8 fill:#2196F3,color:#fff
```

### 使用 RTOS 的优势

| 需求 | 裸机方案的困难 | RTOS 的解决方案 |
|------|---------------|----------------|
| 多任务并发 | 需要手动状态机 | 多任务自然并发 |
| 优先级管理 | 无法实现抢占 | 内核自动抢占调度 |
| 时间管理 | 需要精确计时 | SysTick 自动管理 |
| 任务间通信 | 全局变量（不安全） | 队列/信号量（安全） |
| 中断延迟处理 | 在 ISR 中处理（影响中断延迟） | 中断中通知任务处理 |
| 代码可维护性 | 一个大 while 循环 | 模块化任务 |

### 裸机 vs RTOS 代码结构对比

```c
/* ========== 裸机方案：轮询式 ========== */
int main(void)
{
    hardware_init();

    while (1) {
        /* 必须保证每个循环足够快 */
        if (imu_data_ready()) {
            read_imu();
            update_attitude();
            compute_pid();
            update_motors();
        }

        if (gps_data_ready()) {
            parse_gps();
        }

        if (rc_data_ready()) {
            parse_rc();
        }

        if (telemetry_timer_expired()) {
            send_telemetry();
        }

        /* 如果任何任务耗时过长，其他任务会被延迟 */
    }
}

/* ========== RTOS 方案：多任务 ========== */
void imu_task(void *arg)       /* 优先级 5 (最高) */
{
    while (1) {
        wait_for_imu_data();   /* 阻塞等待 IMU 数据就绪 */
        read_imu();
        update_attitude();
        compute_pid();
        update_motors();
        /* 自动让出 CPU 给低优先级任务 */
    }
}

void gps_task(void *arg)       /* 优先级 3 */
{
    while (1) {
        wait_for_gps_data();   /* 阻塞等待 GPS 数据 */
        parse_gps();
        vTaskDelay(100);       /* 主动延迟 100ms */
    }
}

void rc_task(void *arg)        /* 优先级 3 */
{
    while (1) {
        wait_for_rc_data();
        parse_rc();
    }
}

void telemetry_task(void *arg) /* 优先级 1 (最低) */
{
    while (1) {
        send_telemetry();
        vTaskDelay(100);
    }
}

int main(void)
{
    hardware_init();

    xTaskCreate(imu_task,        "IMU",  512, NULL, 5, NULL);
    xTaskCreate(gps_task,        "GPS",  256, NULL, 3, NULL);
    xTaskCreate(rc_task,         "RC",   256, NULL, 3, NULL);
    xTaskCreate(telemetry_task,  "TLM",  256, NULL, 1, NULL);

    vTaskStartScheduler();  /* 启动调度器，永不返回 */
}
```

---

## RTOS 内核服务分类

| 类别 | 服务 | 说明 |
|------|------|------|
| 任务管理 | 创建/删除/挂起/恢复 | 任务生命周期管理 |
| 调度 | 优先级抢占/时间片 | 决定哪个任务运行 |
| 时间 | 延迟/定时器/超时 | 时间相关服务 |
| 同步 | 信号量/互斥锁 | 保护共享资源 |
| 通信 | 队列/邮箱/事件 | 任务间数据传递 |
| 内存 | 堆/内存池 | 动态内存管理 |
| 中断 | ISR 入口/任务通知 | 中断处理框架 |

---

## 关键资源

- [FreeRTOS 实时性分析](https://www.freertos.org/implementation/a00004.html)
- [RT-Thread 实时性测试](https://www.rt-thread.io/)
- [ARM Cortex-M 实时性白皮书](https://developer.arm.com/documentation/)
- [Rate Monotonic Analysis (Wikipedia)](https://en.wikipedia.org/wiki/Rate-monotonic_scheduling)

## 延伸阅读

- [02-FreeRTOS核心机制](./02-FreeRTOS核心机制.md) — 最流行的 RTOS 详解
- [05-任务调度算法深度](./05-任务调度算法深度.md) — 调度算法理论
- [07-RTOS选型与对比](./07-RTOS选型与对比.md) — 如何选择 RTOS

## 思考题

1. 一个飞控系统需要以 1kHz 频率采集 IMU 数据，同时以 10Hz 频率发送遥测数据。请分析使用裸机轮询方案和 RTOS 方案各自的优缺点。
2. 什么是"优先级反转"问题？在飞控系统中，如果发生优先级反转会导致什么后果？
3. 为什么 Cortex-M 处理器的快速中断响应（12 周期）对 RTOS 的实时性至关重要？

<details>
<summary>参考答案</summary>

1. **裸机方案优点**：无 RTOS 开销（节省几 KB Flash/RAM），代码简单，执行时间完全确定。**缺点**：如果遥测发送耗时过长（如等待 UART 发送完成），会延迟 IMU 数据采集；添加新功能时需要修改主循环，可维护性差。**RTOS 方案优点**：IMU 任务可以抢占遥测任务，保证实时性；各任务独立开发和测试。**缺点**：RTOS 内核占用额外资源（FreeRTOS 约 5-10 KB Flash，几 KB RAM）；任务切换有微小开销（约 1 us）。

2. 优先级反转发生在：高优先级任务 H 等待低优先级任务 L 持有的互斥锁，而 L 被中等优先级任务 M 抢占，导致 H 间接被 M 阻塞。在飞控中，如果 IMU 任务（高优先级）等待 GPS 任务（低优先级）持有的数据缓冲区，而日志任务（中优先级）抢占了 GPS 任务，IMU 任务可能错过 1ms 的控制周期，导致飞行器不稳定。解决方案是使用优先级继承互斥锁。

3. RTOS 的实时性取决于中断到任务切换的总延迟。如果硬件中断响应慢（如 100+ 周期），内核的中断入口代码和任务切换代码的开销会被放大。Cortex-M 的 12 周期硬件中断响应加上 3 级流水线的确定性行为，使得 RTOS 可以在 1-2 us 内完成从中断触发到任务切换的全过程，满足 1kHz 控制环路的需求。

</details>
