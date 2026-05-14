# FreeRTOS 核心机制

> 预计阅读：25 分钟 | 前置知识：RTOS 概念、ARM 体系结构

---

## FreeRTOS 概述

FreeRTOS 是世界上使用最广泛的嵌入式 RTOS，被集成到 AWS IoT、STM32CubeMX 等主流平台中。

### FreeRTOS 关键数据

| 指标 | 数值 |
|------|------|
| 市场占有率 | ~40%（嵌入式 RTOS 市场） |
| 最小 ROM | ~5-10 KB |
| 最小 RAM | ~1-2 KB |
| 支持架构 | ARM Cortex-M/A, RISC-V, x86, PIC, AVR 等 |
| 许可证 | MIT（免费商用） |
| 代码行数 | ~12000 行（内核） |

---

## 任务管理

### 任务状态与转换

```mermaid
stateDiagram-v2
    [*] --> Ready: xTaskCreate()
    Ready --> Running: 调度器选择
    Running --> Ready: 被更高优先级抢占
    Running --> Blocked: vTaskDelay()<br/>等待信号量/队列
    Running --> Suspended: vTaskSuspend()
    Blocked --> Ready: 延迟到期<br/>信号量/队列可用
    Suspended --> Ready: vTaskResume()
    Running --> [*]: vTaskDelete()
```

### 任务创建

```c
#include "FreeRTOS.h"
#include "task.h"

/* 任务函数原型 */
void vTaskFunction(void *pvParameters);

/* 创建任务 */
void create_tasks(void)
{
    /* 参数说明：
     * vTaskFunction: 任务函数指针
     * "TaskName":    任务名称（调试用）
     * 256:           栈大小（单位：字，不是字节）
     * NULL:          传入参数
     * 2:             优先级（0 最低）
     * NULL:          任务句柄（可选）
     */
    xTaskCreate(vTaskFunction, "Sensor", 256, NULL, 3, NULL);
    xTaskCreate(vTaskFunction, "Control", 512, NULL, 5, NULL);
    xTaskCreate(vTaskFunction, "Comm", 256, NULL, 2, NULL);

    /* 启动调度器 */
    vTaskStartScheduler();
}

/* 任务函数实现 */
void vTaskFunction(void *pvParameters)
{
    (void)pvParameters;  /* 未使用参数 */

    /* 任务初始化代码（只执行一次） */
    hardware_init();

    /* 任务主循环（永远不返回） */
    for (;;) {
        /* 任务逻辑 */
        read_sensor_data();
        process_data();

        /* 延迟（让出 CPU） */
        vTaskDelay(pdMS_TO_TICKS(10));  /* 延迟 10ms */
    }
}
```

### 任务控制 API

```c
/* 删除任务（传入 NULL 删除自身） */
vTaskDelete(xTaskHandle);

/* 挂起任务 */
vTaskSuspend(xTaskHandle);

/* 恢复任务 */
vTaskResume(xTaskHandle);

/* 从 ISR 中恢复任务（中断安全版本） */
xTaskResumeFromISR(xTaskHandle);

/* 获取任务信息 */
TaskStatus_t task_status;
vTaskGetInfo(xTaskHandle, &task_status, pdTRUE, eInvalid);

/* 获取系统状态 */
char buffer[512];
vTaskList(buffer);  /* 输出类似：
  Sensor      R  3  256  1
  Control     B  5  512  2
  IDLE        R  0  128  0
  Tmr Svc     B  1  128  3
*/

/* 获取任务运行时间统计 */
vTaskGetRunTimeStats(buffer);
```

---

## 任务调度

### 优先级抢占式调度

```
FreeRTOS 默认使用固定优先级抢占式调度：

优先级 5 (最高): ████████████████████████████████████████
                 │  Control 任务运行  │
优先级 3:        ├──┤                ├──┤  Sensor 任务运行  │
                 │中断│               │中断│
优先级 1:        │   │               │   │      │  Comm 任务运行
                 │   │               │   │      │
优先级 0:        │   │               │   │      │      │  IDLE 任务
时间轴: ─────────────────────────────────────────────────────────→
```

### 时间片轮转

```c
/* 配置时间片 */
#define configUSE_TIME_SLICING  1    /* 启用时间片轮转 */
#define configTICK_RATE_HZ      1000 /* 系统节拍频率 1kHz */

/* 同优先级的任务轮流执行，每个任务运行 1 个 tick (1ms) */
/* 如果禁用时间片，同优先级任务按创建顺序依次运行直到主动放弃 CPU */
```

### 调度器控制

```c
/* 挂起调度器（不关中断，但阻止任务切换） */
vTaskSuspendAll();

/* 在此期间不会发生任务切换，但中断仍然响应 */
shared_variable++;
shared_variable2++;

/* 恢复调度器 */
xTaskResumeAll();  /* 如果有挂起的切换，在此执行 */

/* 临界区（关中断，最严格保护） */
taskENTER_CRITICAL();
/* 临界区代码 */
taskEXIT_CRITICAL();
```

---

## 队列（Queue）

队列是 FreeRTOS 中**最重要的任务间通信机制**。

### 队列操作

```c
/* 创建队列 */
QueueHandle_t xQueue = xQueueCreate(10, sizeof(sensor_data_t));
/* 参数：10 个元素，每个元素大小 sizeof(sensor_data_t) */

/* 发送到队列（任务中使用） */
sensor_data_t data = read_sensor();
BaseType_t ret = xQueueSend(xQueue, &data, pdMS_TO_TICKS(100));
/* 参数：队列句柄，数据指针，超时时间 */

if (ret == errQUEUE_FULL) {
    /* 队列已满，处理错误 */
}

/* 从队列接收（任务中使用） */
sensor_data_t received;
if (xQueueReceive(xQueue, &received, portMAX_DELAY) == pdPASS) {
    /* 成功接收数据 */
    process_data(&received);
}

/* 从中断发送到队列 */
void UART_IRQHandler(void)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    uint8_t byte = USART1->DR;

    xQueueSendFromISR(uart_queue, &byte, &xHigherPriorityTaskWoken);

    /* 如果接收任务的优先级更高，请求上下文切换 */
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

### 队列应用示例：UART 协议处理

```c
/* UART 接收中断 → 队列 → 协议解析任务 */

/* 数据结构 */
typedef struct {
    uint8_t command;
    uint8_t length;
    uint8_t data[64];
} protocol_packet_t;

/* 全局队列 */
static QueueHandle_t packet_queue;

/* 初始化 */
void uart_protocol_init(void)
{
    packet_queue = xQueueCreate(4, sizeof(protocol_packet_t));

    xTaskCreate(protocol_task, "Proto", 512, NULL, 3, NULL);
    xTaskCreate(command_task,  "Cmd",   256, NULL, 2, NULL);
}

/* 中断中接收字节并组装数据包 */
static uint8_t rx_buf[70];
static uint8_t rx_index = 0;
static bool receiving = false;

void USART1_IRQHandler(void)
{
    if (USART1->SR & (1 << 5)) {  /* RXNE */
        uint8_t byte = (uint8_t)USART1->DR;

        if (byte == 0xAA && !receiving) {
            receiving = true;
            rx_index = 0;
        } else if (receiving) {
            rx_buf[rx_index++] = byte;
            if (rx_index >= 2 && rx_index >= rx_buf[1] + 2) {
                /* 完整数据包 */
                protocol_packet_t pkt;
                pkt.command = rx_buf[0];
                pkt.length  = rx_buf[1];
                memcpy(pkt.data, &rx_buf[2], pkt.length);

                BaseType_t woken = pdFALSE;
                xQueueSendFromISR(packet_queue, &pkt, &woken);
                receiving = false;
                portYIELD_FROM_ISR(woken);
            }
        }
    }
}

/* 协议解析任务 */
void protocol_task(void *arg)
{
    protocol_packet_t pkt;
    while (1) {
        if (xQueueReceive(packet_queue, &pkt, portMAX_DELAY) == pdPASS) {
            switch (pkt.command) {
            case CMD_SET_MODE:
                handle_set_mode(&pkt);
                break;
            case CMD_ARM_MOTORS:
                handle_arm_motors(&pkt);
                break;
            case CMD_SET_PID:
                handle_set_pid(&pkt);
                break;
            default:
                send_nack(pkt.command);
                break;
            }
        }
    }
}
```

---

## 信号量（Semaphore）

### 二值信号量 vs 计数信号量

```c
/* 二值信号量：用于事件通知（类似标志位） */
SemaphoreHandle_t xSemaphore = xSemaphoreCreateBinary();

/* 任务中等待信号量 */
void waiting_task(void *arg)
{
    while (1) {
        /* 阻塞等待信号量 */
        if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdPASS) {
            /* 信号量被释放，处理事件 */
            process_event();
        }
    }
}

/* 中断中释放信号量 */
void EXTI0_IRQHandler(void)
{
    BaseType_t woken = pdFALSE;
    xSemaphoreGiveFromISR(xSemaphore, &woken);
    portYIELD_FROM_ISR(woken);
}

/* 计数信号量：用于资源计数 */
SemaphoreHandle_t resource_count = xSemaphoreCreateCounting(5, 0);
/* 参数：最大计数 5，初始计数 0 */

/* 生产者释放（增加计数） */
xSemaphoreGive(resource_count);

/* 消费者获取（减少计数） */
xSemaphoreTake(resource_count, portMAX_DELAY);
```

---

## 互斥锁（Mutex）

### 互斥锁使用

```c
/* 创建互斥锁 */
SemaphoreHandle_t data_mutex = xSemaphoreCreateMutex();

/* 保护共享数据 */
typedef struct {
    float latitude;
    float longitude;
    float altitude;
} gps_data_t;

static gps_data_t shared_gps;

/* GPS 任务更新数据 */
void gps_task(void *arg)
{
    while (1) {
        gps_data_t new_data = read_gps();

        if (xSemaphoreTake(data_mutex, pdMS_TO_TICKS(10)) == pdPASS) {
            shared_gps = new_data;
            xSemaphoreGive(data_mutex);
        }

        vTaskDelay(100);
    }
}

/* 飞控任务读取数据 */
void control_task(void *arg)
{
    while (1) {
        gps_data_t local_copy;

        if (xSemaphoreTake(data_mutex, pdMS_TO_TICKS(5)) == pdPASS) {
            local_copy = shared_gps;
            xSemaphoreGive(data_mutex);

            use_gps_data(&local_copy);
        }

        vTaskDelay(10);
    }
}
```

### 优先级继承

```c
/* FreeRTOS 互斥锁支持优先级继承 */
/* 当高优先级任务等待低优先级任务持有的互斥锁时，
   低优先级任务临时提升到高优先级，避免被中等优先级任务抢占 */

/* 优先级继承互斥锁（默认行为） */
SemaphoreHandle_t mutex = xSemaphoreCreateMutex();

/* 递归互斥锁（同一线程可以多次获取） */
SemaphoreHandle_t recursive_mutex = xSemaphoreCreateRecursiveMutex();

void recursive_function(void)
{
    xSemaphoreTakeRecursive(recursive_mutex, portMAX_DELAY);
    /* ... */
    xSemaphoreGiveRecursive(recursive_mutex);
}
```

---

## 软件定时器

```c
/* 创建软件定时器 */
TimerHandle_t led_timer = xTimerCreate(
    "LED_Timer",              /* 名称 */
    pdMS_TO_TICKS(500),       /* 周期 500ms */
    pdTRUE,                   /* 自动重载 */
    NULL,                     /* 定时器 ID */
    led_timer_callback        /* 回调函数 */
);

/* 定时器回调函数（在定时器服务任务中执行） */
void led_timer_callback(TimerHandle_t xTimer)
{
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
}

/* 启动定时器 */
xTimerStart(led_timer, 0);

/* 停止定时器 */
xTimerStop(led_timer, 0);

/* 改变定时器周期 */
xTimerChangePeriod(led_timer, pdMS_TO_TICKS(1000), 0);

/* 从 ISR 中启动定时器 */
xTimerStartFromISR(led_timer, &woken);
```

---

## 内存管理

### FreeRTOS 五种堆实现

| 方案 | 特点 | 适用场景 |
|------|------|---------|
| heap_1 | 只分配不释放 | 系统启动时分配，永不释放 |
| heap_2 | 允许释放，不合并碎片 | 任务创建/删除不频繁 |
| heap_3 | 封装标准 malloc/free | 有标准 C 库的系统 |
| heap_4 | 允许释放，合并相邻空闲块 | 通用嵌入式 |
| heap_5 | 允许非连续内存区域 | 内存分散的系统 |

```c
/* 配置 FreeRTOS 堆 */
#define configTOTAL_HEAP_SIZE    ((size_t)(32 * 1024))  /* 32KB 堆 */
#define configUSE_HEAP4          1  /* 使用 heap_4 */

/* 动态分配 */
void *pvPortMalloc(size_t xSize);
void vPortFree(void *pv);

/* 查看剩余堆空间 */
size_t free_heap = xPortGetFreeHeapSize();
size_t min_free  = xPortGetMinimumEverFreeHeapSize();

/* 静态任务创建（不使用堆） */
TaskHandle_t xTaskCreateStatic(
    TaskFunction_t pxTaskCode,
    const char *pcName,
    uint32_t ulStackDepth,
    void *pvParameters,
    UBaseType_t uxPriority,
    StackType_t *pxStackBuffer,    /* 静态栈缓冲区 */
    StaticTask_t *pxTaskBuffer     /* 静态任务控制块 */
);
```

---

## UAV 应用：FreeRTOS 飞控架构

```c
/* 基于 FreeRTOS 的飞控系统任务架构 */

/* 任务优先级定义 */
#define PRIORITY_IDLE       0
#define PRIORITY_LOW        1
#define PRIORITY_NORMAL     2
#define PRIORITY_HIGH       3
#define PRIORITY_CRITICAL   4
#define PRIORITY_ISR        5  /* 最高（由 ISR 通知触发） */

/* 栈大小定义 */
#define STACK_SMALL    128
#define STACK_MEDIUM   256
#define STACK_LARGE    512

/* 任务句柄 */
TaskHandle_t imu_task_handle;
TaskHandle_t control_task_handle;

/* 消息队列 */
QueueHandle_t imu_queue;
QueueHandle_t rc_queue;
QueueHandle_t gps_queue;

/* 信号量 */
SemaphoreHandle_t imu_data_sem;

void flight_controller_init(void)
{
    /* 创建通信对象 */
    imu_queue = xQueueCreate(2, sizeof(imu_data_t));
    rc_queue  = xQueueCreate(4, sizeof(rc_data_t));
    gps_queue = xQueueCreate(2, sizeof(gps_data_t));
    imu_data_sem = xSemaphoreCreateBinary();

    /* 创建任务 */
    xTaskCreate(imu_task,       "IMU",    STACK_MEDIUM,  NULL, PRIORITY_CRITICAL, &imu_task_handle);
    xTaskCreate(control_task,   "CTRL",   STACK_LARGE,   NULL, PRIORITY_CRITICAL, &control_task_handle);
    xTaskCreate(gps_task,       "GPS",    STACK_MEDIUM,  NULL, PRIORITY_NORMAL,   NULL);
    xTaskCreate(rc_task,        "RC",     STACK_SMALL,   NULL, PRIORITY_HIGH,     NULL);
    xTaskCreate(telemetry_task, "TLM",    STACK_SMALL,   NULL, PRIORITY_LOW,      NULL);
    xTaskCreate(log_task,       "LOG",    STACK_SMALL,   NULL, PRIORITY_LOW,      NULL);

    /* 启动调度器 */
    vTaskStartScheduler();
}

/* IMU 采集任务（最高优先级） */
void imu_task(void *arg)
{
    (void)arg;
    TickType_t last_wake = xTaskGetTickCount();

    while (1) {
        /* 精确 1ms 周期 */
        vTaskDelayUntil(&last_wake, pdMS_TO_TICKS(1));

        imu_data_t data;
        mpu6050_read_all(&data);

        /* 发送到队列 */
        xQueueOverwrite(imu_queue, &data);

        /* 通知控制任务 */
        xTaskNotifyGive(control_task_handle);
    }
}

/* 飞控计算任务 */
void control_task(void *arg)
{
    (void)arg;
    attitude_t attitude = {0};
    pid_controller_t pid_roll, pid_pitch, pid_yaw;

    pid_init(&pid_roll,  1.0f, 0.1f, 0.05f, 0.001f);
    pid_init(&pid_pitch, 1.0f, 0.1f, 0.05f, 0.001f);
    pid_init(&pid_yaw,   0.5f, 0.05f, 0.02f, 0.001f);

    while (1) {
        /* 等待 IMU 数据通知 */
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);

        /* 读取 IMU 数据 */
        imu_data_t imu;
        if (xQueuePeek(imu_queue, &imu, 0) == pdPASS) {
            /* 姿态解算 */
            attitude_update(&attitude, &imu);

            /* PID 控制 */
            float roll_out  = pid_update(&pid_roll,  target.roll,  attitude.roll);
            float pitch_out = pid_update(&pid_pitch, target.pitch, attitude.pitch);
            float yaw_out   = pid_update(&pid_yaw,   target.yaw,   attitude.yaw);

            /* 输出到电机 */
            motor_mixing(roll_out, pitch_out, yaw_out, target.throttle);
        }
    }
}
```

---

## 关键资源

- [FreeRTOS 官方网站](https://www.freertos.org/)
- [FreeRTOS 源码](https://github.com/FreeRTOS/FreeRTOS)
- [FreeRTOS 参考手册](https://www.freertos.org/Documentation/RTOS_book.html)
- [Mastering the FreeRTOS Real Time Kernel (电子书)](https://www.freertos.org/Documentation/RTOS_book.html)

## 延伸阅读

- [01-RTOS概念与实时性](./01-RTOS概念与实时性.md) — RTOS 基础概念
- [05-任务调度算法深度](./05-任务调度算法深度.md) — 调度算法理论
- [06-同步与通信机制](./06-同步与通信机制.md) — 同步原语详解

## 思考题

1. FreeRTOS 的 `xQueueSend` 和 `xQueueSendFromISR` 有什么区别？为什么不能在中断中使用普通版本？
2. 为什么 FreeRTOS 需要一个 IDLE 任务？如果所有用户任务都在等待（Blocked 状态），系统会发生什么？
3. 在飞控系统中，IMU 任务使用 `vTaskDelayUntil` 而不是 `vTaskDelay` 的原因是什么？两者有什么区别？

<details>
<summary>参考答案</summary>

1. `xQueueSend` 使用信号量和延迟（阻塞），会调用可能引起任务切换的 API，这些在中断中是不安全的。`xQueueSendFromISR` 是中断安全版本，不使用延迟，通过 `pxHigherPriorityTaskWoken` 参数通知是否需要切换。在中断中使用非 ISR 版本会导致未定义行为（如数据结构损坏、调度器状态不一致）。

2. IDLE 任务是 FreeRTOS 的后台任务，负责：(1) 清理已删除任务的资源（TCB 和栈）；(2) 在所有任务都阻塞时，可以选择进入低功耗模式（`configUSE_IDLE_HOOK`）；(3) 提供运行时统计的基准时间。如果没有 IDLE 任务，当所有任务阻塞时，调度器没有任务可运行，会触发断言失败。

3. `vTaskDelay(10)` 是从当前时刻开始延迟 10ms，如果任务执行耗时 2ms，实际周期是 12ms。`vTaskDelayUntil(&last_wake, 10)` 是延迟到"上次唤醒时间 + 10ms"，即使任务执行耗时 2ms，周期仍然是精确的 10ms（任务会被立即唤醒或提前唤醒）。IMU 数据采集需要精确的 1kHz 频率，使用 `vTaskDelayUntil` 可以保证稳定的采样周期。

</details>
