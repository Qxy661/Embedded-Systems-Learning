# RT-Thread 中国生态

> 预计阅读：20 分钟 | 前置知识：RTOS 概念、FreeRTOS 基础

---

## RT-Thread 概述

RT-Thread 是中国自主研发的开源 RTOS，拥有活跃的中文社区和完整的软件生态。

### RT-Thread 关键数据

| 指标 | 数值 |
|------|------|
| 诞生年份 | 2006 |
| 许可证 | Apache 2.0 |
| 支持架构 | ARM Cortex-M/A, RISC-V, MIPS, x86 |
| 软件包数量 | 450+ |
| GitHub Star | 10000+ |
| 社区语言 | 中文为主，英文支持 |

### Nano vs Standard 版本对比

| 特性 | RT-Thread Nano | RT-Thread Standard |
|------|---------------|-------------------|
| 最小 ROM | ~3 KB | ~30 KB |
| 最小 RAM | ~1 KB | ~10 KB |
| 组件 | 仅内核 | 完整组件系统 |
| 软件包 | 不支持 | 450+ 软件包 |
| FinSH Shell | 不支持 | 支持 |
| 文件系统 | 不支持 | 支持 |
| 网络协议栈 | 不支持 | 支持 |
| GUI | 不支持 | 支持 |
| 适用场景 | 极小 MCU | 复杂应用 |

---

## RT-Thread 架构

```mermaid
graph TB
    subgraph 应用层
        APP["用户应用"]
    end

    subgraph 组件层
        FINSH["FinSH Shell<br/>交互式命令行"]
        FS["文件系统<br/>FatFS/LittleFS"]
        NET["网络协议栈<br/>lwIP/SAL"]
        GUI["GUI<br/>Persimmon/LittlevGL"]
        DEVICE["设备框架<br/>统一设备驱动"]
    end

    subgraph 内核层
        THREAD["线程管理"]
        TIMER["定时器管理"]
        IPC["IPC 机制<br/>信号量/互斥锁/事件<br/>邮箱/消息队列"]
        MEM["内存管理<br/>小内存/SLAB/堆"]
        IDLE["空闲线程"]
    end

    subgraph 移植层
        ARCH["架构相关代码<br/>Cortex-M/RISC-V"]
        BOARD["板级支持包"]
    end

    APP --> FINSH
    APP --> FS
    APP --> NET
    APP --> DEVICE
    FINSH --> THREAD
    FS --> DEVICE
    NET --> DEVICE
    DEVICE --> THREAD
    THREAD --> IPC
    THREAD --> MEM
    THREAD --> ARCH
    ARCH --> BOARD

    style FINSH fill:#4CAF50,color:#fff
    style DEVICE fill:#2196F3,color:#fff
    style THREAD fill:#FF9800,color:#fff
```

---

## 内核：线程管理

### 线程创建与管理

```c
#include <rtthread.h>

/* 线程栈 */
#define THREAD_STACK_SIZE  512
static rt_uint8_t sensor_stack[THREAD_STACK_SIZE];

/* 线程控制块 */
static struct rt_thread sensor_thread;

/* 线程入口函数 */
void sensor_thread_entry(void *parameter)
{
    (void)parameter;

    while (1) {
        /* 读取传感器数据 */
        float temp = read_temperature();
        float humi = read_humidity();

        /* 处理数据 */
        process_sensor_data(temp, humi);

        /* 延迟 500ms */
        rt_thread_mdelay(500);
    }
}

/* 动态创建线程 */
int sensor_thread_init(void)
{
    rt_thread_t tid;

    tid = rt_thread_create("sensor",
                           sensor_thread_entry,
                           RT_NULL,
                           THREAD_STACK_SIZE,
                           10,    /* 优先级 */
                           10);   /* 时间片 (tick) */

    if (tid != RT_NULL) {
        rt_thread_startup(tid);
        return RT_EOK;
    }
    return -RT_ERROR;
}

/* 静态创建线程 */
int sensor_thread_init_static(void)
{
    rt_err_t result;

    result = rt_thread_init(&sensor_thread,
                            "sensor",
                            sensor_thread_entry,
                            RT_NULL,
                            &sensor_stack[0],
                            THREAD_STACK_SIZE,
                            10,   /* 优先级 */
                            10);  /* 时间片 */

    if (result == RT_EOK) {
        rt_thread_startup(&sensor_thread);
    }
    return result;
}

/* 使用宏创建线程（推荐方式） */
static struct rt_thread sensor_thread;
static rt_uint8_t sensor_stack[THREAD_STACK_SIZE];

static int sensor_init(void)
{
    rt_thread_init(&sensor_thread, "sensor", sensor_thread_entry,
                   RT_NULL, sensor_stack, sizeof(sensor_stack), 10, 10);
    rt_thread_startup(&sensor_thread);
    return RT_EOK;
}
INIT_APP_EXPORT(sensor_init);  /* 自动初始化 */
```

### 线程状态管理

```c
/* 挂起线程 */
rt_thread_suspend(thread_handle);

/* 恢复线程 */
rt_thread_resume(thread_handle);

/* 删除线程 */
rt_thread_delete(thread_handle);

/* 让出 CPU */
rt_thread_yield();

/* 获取当前线程 */
rt_thread_t self = rt_thread_self();

/* 设置线程优先级 */
rt_thread_control(thread_handle, RT_THREAD_CTRL_CHANGE_PRIORITY, &new_priority);

/* 设置线程时间片 */
rt_thread_control(thread_handle, RT_THREAD_CTRL_SET_TIME_SLICE, &new_slice);
```

---

## 内核：IPC 机制

### RT-Thread 六种 IPC 机制

| IPC 机制 | 用途 | 特点 |
|----------|------|------|
| 信号量 (Semaphore) | 事件通知、资源计数 | 计数型，可设初始值 |
| 互斥锁 (Mutex) | 保护共享资源 | 支持优先级继承 |
| 事件 (Event) | 多条件同步 | 支持"与/或"条件 |
| 邮箱 (Mailbox) | 小数据传递 | 固定 4 字节消息 |
| 消息队列 (Message Queue) | 大数据传递 | 可变长度消息 |
| 信号 (Signal) | 异步通知 | 软件中断 |

### 信号量

```c
/* 创建信号量 */
rt_sem_t sem = rt_sem_create("sem", 0, RT_IPC_FLAG_FIFO);
/* 参数：名称，初始值，FIFO/优先级排序 */

/* 获取信号量（阻塞） */
rt_err_t result = rt_sem_take(sem, RT_WAITING_FOREVER);

/* 释放信号量 */
rt_sem_release(sem);

/* 中断中释放信号量 */
rt_sem_release(sem);  /* RT-Thread 中断中也可以调用 */

/* 删除信号量 */
rt_sem_delete(sem);
```

### 事件

```c
/* 事件是 RT-Thread 特有的 IPC 机制 */
/* 支持多个条件的"与/或"同步 */

/* 创建事件 */
rt_event_t event = rt_event_create("event", RT_IPC_FLAG_FIFO);

/* 事件标志定义 */
#define EVENT_SENSOR_READY   (1 << 0)
#define EVENT_GPS_FIXED      (1 << 1)
#define EVENT_RC_CONNECTED   (1 << 2)
#define EVENT_ALL_READY      (EVENT_SENSOR_READY | EVENT_GPS_FIXED | EVENT_RC_CONNECTED)

/* 等待事件（OR 条件：任一事件发生即返回） */
rt_uint32_t received;
rt_err_t result = rt_event_recv(event,
                                 EVENT_SENSOR_READY | EVENT_GPS_FIXED,
                                 RT_EVENT_FLAG_OR | RT_EVENT_FLAG_CLEAR,
                                 RT_WAITING_FOREVER,
                                 &received);

/* 等待事件（AND 条件：所有事件都发生才返回） */
rt_event_recv(event,
              EVENT_ALL_READY,
              RT_EVENT_FLAG_AND | RT_EVENT_FLAG_CLEAR,
              RT_WAITING_FOREVER,
              &received);

/* 发送事件 */
rt_event_send(event, EVENT_SENSOR_READY);

/* 删除事件 */
rt_event_delete(event);
```

### 邮箱

```c
/* 邮箱：传递 4 字节消息（适合传递指针或小数据） */

/* 创建邮箱 */
rt_mailbox_t mb = rt_mb_create("mb", 16, RT_IPC_FLAG_FIFO);
/* 参数：名称，邮箱大小（条目数），排序方式 */

/* 发送邮箱 */
uint32_t data = 0x12345678;
rt_mb_send(mb, data);

/* 发送紧急邮件（插入队首） */
rt_mb_send_urgent(mb, data);

/* 接收邮箱 */
rt_uint32_t value;
rt_err_t result = rt_mb_recv(mb, &value, RT_WAITING_FOREVER);

/* 删除邮箱 */
rt_mb_delete(mb);
```

### 消息队列

```c
/* 消息队列：传递任意大小的消息 */

/* 创建消息队列 */
rt_mq_t mq = rt_mq_create("mq",
                            sizeof(sensor_data_t),  /* 消息大小 */
                            8,                       /* 最大消息数 */
                            RT_IPC_FLAG_FIFO);

/* 发送消息 */
sensor_data_t data = read_sensor();
rt_mq_send(mq, &data, sizeof(data));

/* 接收消息 */
sensor_data_t received;
rt_err_t result = rt_mq_recv(mq, &received, sizeof(received),
                              RT_WAITING_FOREVER);

/* 删除消息队列 */
rt_mq_delete(mq);
```

---

## FinSH Shell

FinSH 是 RT-Thread 内置的交互式命令行工具，类似于 Linux 的 Shell。

### 使用 FinSH

```c
/* 在 UART 上启用 FinSH */
/* 通常在 board.c 中配置 */

/* FinSH 内置命令 */
/* msh > list_thread        → 列出所有线程 */
/* msh > list_sem           → 列出所有信号量 */
/* msh > list_event         → 列出所有事件 */
/* msh > list_mutex         → 列出所有互斥锁 */
/* msh > list_mq            → 列出所有消息队列 */
/* msh > version            → 显示 RT-Thread 版本 */
/* msh > free               → 显示内存使用情况 */

/* 自定义 FinSH 命令 */
#include <finsh.h>

/* 导出函数到 FinSH */
void sensor_read(void)
{
    float temp = read_temperature();
    rt_kprintf("Temperature: %.2f C\n", temp);
}
MSH_CMD_EXPORT(sensor_read, read temperature sensor);

/* 带参数的命令 */
static int cmd_set_pid(int argc, char **argv)
{
    if (argc != 4) {
        rt_kprintf("Usage: set_pid <kp> <ki> <kd>\n");
        return -RT_ERROR;
    }

    float kp = atof(argv[1]);
    float ki = atof(argv[2]);
    float kd = atof(argv[3]);

    pid_set_gains(kp, ki, kd);
    rt_kprintf("PID set: Kp=%.3f Ki=%.3f Kd=%.3f\n", kp, ki, kd);

    return RT_EOK;
}
MSH_CMD_EXPORT(cmd_set_pid, set PID gains);

/* 使用示例：
 * msh > sensor_read
 * Temperature: 25.30 C
 * msh > set_pid 1.0 0.1 0.05
 * PID set: Kp=1.000 Ki=0.100 Kd=0.050
 */
```

---

## 设备框架

RT-Thread 的设备框架提供统一的设备驱动接口。

```c
/* 设备框架 API */
#include <rtdevice.h>

/* 查找设备 */
rt_device_t uart_dev = rt_device_find("uart1");

/* 打开设备 */
rt_device_open(uart_dev, RT_DEVICE_FLAG_RDWR | RT_DEVICE_FLAG_INT_RX);

/* 读取设备 */
rt_size_t len = rt_device_read(uart_dev, 0, buffer, sizeof(buffer));

/* 写入设备 */
rt_size_t written = rt_device_write(uart_dev, 0, data, data_len);

/* 控制设备 */
rt_device_control(uart_dev, RT_DEVICE_CTRL_CONFIG, &config);

/* 注册设备回调 */
rt_device_set_rx_indicate(uart_dev, rx_callback);

/* 关闭设备 */
rt_device_close(uart_dev);

/* GPIO 设备使用示例 */
#include <drv_gpio.h>

/* 配置引脚 */
rt_pin_mode(GET_PIN(A, 5), PIN_MODE_OUTPUT);

/* 控制引脚 */
rt_pin_write(GET_PIN(A, 5), PIN_HIGH);
rt_pin_write(GET_PIN(A, 5), PIN_LOW);
rt_pin_toggle(GET_PIN(A, 5));

/* 读取引脚 */
rt_int8_t value = rt_pin_read(GET_PIN(A, 0));
```

---

## 软件包生态

### 常用软件包分类

| 类别 | 软件包 | 说明 |
|------|--------|------|
| AI | TensorFlow Lite | 机器学习推理 |
| 通信 | MQTT, Modbus, CANopen | 物联网协议 |
| 驱动 | AT 组件, ULOG | 设备驱动 |
| 文件系统 | DFS, RomFS | 文件系统 |
| GUI | LVGL, Persimmon | 图形界面 |
| 多媒体 | OpenMV, FreeModbus | 图像/音频 |
| 安全 | TinyCrypt, mbedTLS | 加密库 |
| 传感器 | AHT10, BMP280, MPU6050 | 传感器驱动 |

### 使用 Env 工具管理软件包

```bash
# 安装 Env 工具（Windows）
# 下载 https://github.com/RT-Thread/env

# 进入项目目录
cd /path/to/project

# 启动 Env
# 右键 → Env Here

# 配置软件包
menuconfig
# → RT-Thread online packages
# → 选择需要的软件包

# 下载软件包
pkgs --update

# 编译项目
scons
```

---

## RT-Thread Studio IDE

RT-Thread Studio 是官方 IDE，支持：
- 图形化配置（类似 STM32CubeMX）
- 代码自动生成
- 一键编译烧录
- 内置 FinSH 调试

```c
/* RT-Thread Studio 自动生成的 main.c */
#include <rtthread.h>
#include <rtdevice.h>
#include <board.h>

/* LED 引脚定义 */
#define LED_PIN GET_PIN(A, 5)

/* 主线程 */
int main(void)
{
    /* 设置 LED 引脚模式 */
    rt_pin_mode(LED_PIN, PIN_MODE_OUTPUT);

    while (1) {
        rt_pin_write(LED_PIN, PIN_HIGH);
        rt_thread_mdelay(500);
        rt_pin_write(LED_PIN, PIN_LOW);
        rt_thread_mdelay(500);
    }

    return RT_EOK;
}
```

---

## UAV 应用：RT-Thread 在无人机中的使用

```c
/* 基于 RT-Thread 的飞控系统 */

/* 线程优先级定义 */
#define THREAD_PRIORITY_IMU        3   /* 最高 */
#define THREAD_PRIORITY_CONTROL    5
#define THREAD_PRIORITY_GPS        10
#define THREAD_PRIORITY_RC         8
#define THREAD_PRIORITY_TELEMETRY  15
#define THREAD_PRIORITY_LOG        20  /* 最低 */

/* 事件定义 */
#define EVENT_IMU_READY    (1 << 0)
#define EVENT_GPS_READY    (1 << 1)
#define EVENT_RC_READY     (1 << 2)

static rt_event_t flight_event;
static rt_mq_t imu_mq;

/* IMU 线程 */
void imu_thread_entry(void *param)
{
    (void)param;
    imu_data_t data;

    while (1) {
        /* 读取 IMU */
        mpu6050_read_all(&data);

        /* 发送到消息队列 */
        rt_mq_send(imu_mq, &data, sizeof(data));

        /* 发送事件通知 */
        rt_event_send(flight_event, EVENT_IMU_READY);

        /* 精确 1ms 周期 */
        rt_thread_mdelay(1);
    }
}

/* 飞控线程 */
void control_thread_entry(void *param)
{
    (void)param;
    rt_uint32_t received;
    imu_data_t imu_data;
    attitude_t attitude = {0};

    while (1) {
        /* 等待 IMU 数据就绪 */
        rt_event_recv(flight_event, EVENT_IMU_READY,
                      RT_EVENT_FLAG_OR | RT_EVENT_FLAG_CLEAR,
                      RT_WAITING_FOREVER, &received);

        /* 读取 IMU 数据 */
        if (rt_mq_recv(imu_mq, &imu_data, sizeof(imu_data), 0) == RT_EOK) {
            /* 姿态解算 */
            attitude_update(&attitude, &imu_data);

            /* PID 控制 */
            control_output_t output;
            pid_control(&attitude, &target, &output);

            /* 输出到电机 */
            motor_set_all(&output);
        }
    }
}

/* 系统初始化 */
int flight_controller_init(void)
{
    /* 创建 IPC 对象 */
    flight_event = rt_event_create("flight", RT_IPC_FLAG_FIFO);
    imu_mq = rt_mq_create("imu", sizeof(imu_data_t), 4, RT_IPC_FLAG_FIFO);

    /* 创建线程 */
    rt_thread_t imu_tid = rt_thread_create("imu", imu_thread_entry,
        RT_NULL, 1024, THREAD_PRIORITY_IMU, 10);
    rt_thread_t ctrl_tid = rt_thread_create("ctrl", control_thread_entry,
        RT_NULL, 2048, THREAD_PRIORITY_CONTROL, 10);

    rt_thread_startup(imu_tid);
    rt_thread_startup(ctrl_tid);

    return RT_EOK;
}
INIT_APP_EXPORT(flight_controller_init);
```

---

## 关键资源

- [RT-Thread 官方网站](https://www.rt-thread.io/)
- [RT-Thread GitHub](https://github.com/RT-Thread/rt-thread)
- [RT-Thread 编程指南](https://www.rt-thread.io/document/site/)
- [RT-Thread 软件包索引](https://packages.rt-thread.org/)
- [RT-Thread Studio 下载](https://www.rt-thread.io/page/studio)

## 延伸阅读

- [02-FreeRTOS核心机制](./02-FreeRTOS核心机制.md) — 最流行的 RTOS
- [04-Zephyr现代RTOS](./04-Zephyr现代RTOS.md) — Linux 基金会支持的现代 RTOS
- [07-RTOS选型与对比](./07-RTOS选型与对比.md) — RTOS 选型指南

## 思考题

1. RT-Thread 的事件（Event）机制相比 FreeRTOS 有什么独特优势？在飞控系统中，什么场景适合使用事件？
2. FinSH Shell 对嵌入式开发有什么价值？它与 Linux 的 Shell 有什么异同？
3. RT-Thread 的设备框架（Device Framework）如何实现驱动的可移植性？它解决了什么问题？

<details>
<summary>参考答案</summary>

1. RT-Thread 的事件支持"与/或"条件组合，可以同时等待多个条件。例如，飞控系统可以等待"IMU 数据就绪 AND GPS 数据就绪"才执行导航计算，或者等待"遥控器信号 OR 自动航线切换"来改变飞行模式。FreeRTOS 原生不支持事件组（需要额外的 Event Groups 组件），需要手动组合多个信号量实现类似功能。

2. FinSH 允许在运行时通过串口交互式地查看系统状态、调试参数、测试功能。与 Linux Shell 的异同：相同点是都支持命令执行和参数传递；不同点是 FinSH 运行在 MCU 上，资源占用极小（几 KB），命令集有限但可扩展。在开发飞控时，可以通过 FinSH 在飞行前检查传感器状态、调整 PID 参数、查看内存使用情况。

3. RT-Thread 设备框架定义了统一的设备操作接口（open/close/read/write/control），驱动开发者只需实现这些接口，上层应用代码不依赖具体硬件。例如，将 UART1 驱动改为 UART2，只需修改设备注册，应用代码无需修改。这解决了嵌入式开发中"换芯片就要重写驱动"的问题，提高了代码的可移植性。

</details>
