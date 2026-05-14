# CMSIS 标准与 HAL 库

> 预计阅读：20 分钟 | 前置知识：ARM 体系结构、中断与异常处理

---

## CMSIS 架构概述

CMSIS（Cortex Microcontroller Software Interface Standard）是 ARM 定义的**硬件抽象层标准**，
目标是让软件在不同厂商的 Cortex-M 芯片之间可移植。

### CMSIS 组件架构

```mermaid
graph TB
    subgraph 应用层
        APP["用户应用程序"]
    end

    subgraph CMSIS组件
        CORE["CMSIS-Core<br/>处理器核心访问<br/>NVIC/SysTick/MPU"]
        DSP["CMSIS-DSP<br/>DSP 数学函数库<br/>FIR/FFT/矩阵运算"]
        NN["CMSIS-NN<br/>神经网络推理<br/>卷积/全连接/激活"]
        RTOS2["CMSIS-RTOS2<br/>RTOS API 抽象层<br/>统一的任务/队列/信号量接口"]
        DRIVER["CMSIS-Driver<br/>外设驱动接口<br/>SPI/I2C/UART/ADC"]
        SVD["CMSIS-SVD<br/>外设寄存器描述<br/>用于调试工具"]
        ZONE["CMSIS-Zone<br/>资源分区管理<br/>用于 TrustZone"]
    end

    subgraph 厂商层
        HAL["STM32 HAL 库<br/>NXP MCUXpresso<br/>TI DriverLib"]
        LL["STM32 LL 库<br/>底层轻量级驱动"]
        BSP["板级支持包<br/>评估板初始化"]
    end

    subgraph 硬件层
        HW["Cortex-M 处理器 + 外设"]
    end

    APP --> CORE
    APP --> DSP
    APP --> RTOS2
    APP --> DRIVER
    APP --> HAL
    CORE --> HW
    HAL --> CORE
    LL --> CORE
    DSP --> CORE
    NN --> DSP
    DRIVER --> HAL

    style CORE fill:#4CAF50,color:#fff
    style DSP fill:#2196F3,color:#fff
    style RTOS2 fill:#FF9800,color:#fff
    style HAL fill:#9C27B0,color:#fff
```

### CMSIS-Core 核心头文件

```c
/* CMSIS-Core 提供的标准化接口 */

/* 1. 中断控制 */
static inline void __NVIC_EnableIRQ(IRQn_Type IRQn);
static inline void __NVIC_DisableIRQ(IRQn_Type IRQn);
static inline void __NVIC_SetPriority(IRQn_Type IRQn, uint32_t priority);
static inline uint32_t __NVIC_GetPriority(IRQn_Type IRQn);
static inline void __NVIC_SetPendingIRQ(IRQn_Type IRQn);
static inline void __NVIC_ClearPendingIRQ(IRQn_Type IRQn);

/* 2. 系统控制 */
static inline void __NVIC_SystemReset(void);
static inline void __set_PRIMASK(uint32_t priMask);
static inline uint32_t __get_PRIMASK(void);
static inline void __set_BASEPRI(uint32_t basePri);
static inline uint32_t __get_BASEPRI(void);

/* 3. 特殊指令 */
static inline void __NOP(void);
static inline void __WFI(void);
static inline void __WFE(void);
static inline void __DSB(void);
static inline void __ISB(void);
static inline void __DMB(void);

/* 4. 位操作 */
static inline uint32_t __CLZ(uint32_t value);
static inline uint32_t __RBIT(uint32_t value);
static inline uint32_t __REV(uint32_t value);

/* 5. FPU 控制 */
static inline void __set_FPSCR(uint32_t fpscr);
static inline uint32_t __get_FPSCR(void);
```

---

## HAL 库 vs LL 库

### 设计理念对比

| 特性 | HAL 库 | LL 库 |
|------|--------|-------|
| 设计目标 | 可移植性、易用性 | 性能、小体积 |
| 抽象级别 | 高层（函数调用） | 低层（接近寄存器） |
| 代码体积 | 大（约 2-5x LL） | 小 |
| 执行速度 | 较慢（函数调用开销） | 快（内联优化） |
| 可移植性 | 跨 STM32 系列 | 跨 STM32 系列 |
| 学习曲线 | 平缓 | 陡峭 |
| 阻塞/非阻塞 | 支持 DMA/中断/轮询 | 主要轮询 |
| 代码生成 | STM32CubeMX 生成 | 手动编写 |
| 适用场景 | 快速开发、原型验证 | 性能关键、空间受限 |

### GPIO 操作对比

```c
/* ============================================================
 * HAL 库方式：高抽象，可读性好，但有函数调用开销
 * ============================================================ */

#include "stm32f4xx_hal.h"

void hal_gpio_example(void)
{
    /* 初始化 GPIO */
    GPIO_InitTypeDef GPIO_InitStruct = {0};
    GPIO_InitStruct.Pin   = GPIO_PIN_5;
    GPIO_InitStruct.Mode  = GPIO_MODE_OUTPUT_PP;
    GPIO_InitStruct.Pull  = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_HIGH;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

    /* 控制 GPIO */
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);

    /* 读取 GPIO */
    GPIO_PinState state = HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_5);
}

/* ============================================================
 * LL 库方式：接近寄存器，性能好，适合性能关键代码
 * ============================================================ */

#include "stm32f4xx_ll_gpio.h"

void ll_gpio_example(void)
{
    /* 初始化 GPIO */
    LL_GPIO_SetPinMode(GPIOA, LL_GPIO_PIN_5, LL_GPIO_MODE_OUTPUT);
    LL_GPIO_SetPinOutputType(GPIOA, LL_GPIO_PIN_5, LL_GPIO_OUTPUT_PUSHPULL);
    LL_GPIO_SetPinSpeed(GPIOA, LL_GPIO_PIN_5, LL_GPIO_SPEED_FREQ_HIGH);
    LL_GPIO_SetPinPull(GPIOA, LL_GPIO_PIN_5, LL_GPIO_PULL_NO);

    /* 控制 GPIO - 编译为单条 STR 指令 */
    LL_GPIO_SetOutputPin(GPIOA, LL_GPIO_PIN_5);
    LL_GPIO_ResetOutputPin(GPIOA, LL_GPIO_PIN_5);
    LL_GPIO_TogglePin(GPIOA, LL_GPIO_PIN_5);

    /* 读取 GPIO */
    uint32_t state = LL_GPIO_ReadInputPort(GPIOA) & LL_GPIO_PIN_5;
}

/* ============================================================
 * 直接寄存器操作：极致性能，无可移植性
 * ============================================================ */

void direct_register_example(void)
{
    #define GPIOA_BSRR  (*(volatile uint32_t *)0x40020018)

    GPIOA_BSRR = (1 << 5);       /* 设置 PA5 */
    GPIOA_BSRR = (1 << 21);      /* 清除 PA5 */
    GPIOA_ODR  ^= (1 << 5);      /* 翻转 PA5 */
}
```

### UART 操作对比

```c
/* HAL 库 UART 发送 */
HAL_StatusTypeDef hal_uart_send(uint8_t *data, uint16_t size, uint32_t timeout)
{
    return HAL_UART_Transmit(&huart1, data, size, timeout);
}

/* HAL 库 UART 中断接收 */
void hal_uart_receive_it(void)
{
    HAL_UART_Receive_IT(&huart1, &rx_byte, 1);
}

/* 接收完成回调（HAL 库的回调机制） */
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1) {
        ring_buf_put(&rx_buf, rx_byte);
        HAL_UART_Receive_IT(&huart1, &rx_byte, 1);  /* 重新使能接收 */
    }
}

/* LL 库 UART 发送（轮询方式） */
void ll_uart_send(uint8_t *data, uint16_t size)
{
    for (uint16_t i = 0; i < size; i++) {
        while (!LL_USART_IsActiveFlag_TXE(USART1));
        LL_USART_TransmitData8(USART1, data[i]);
    }
    while (!LL_USART_IsActiveFlag_TC(USART1));
}
```

---

## 性能基准测试

### GPIO 翻转速度对比

| 方式 | 翻转一次耗时 | 相对速度 | 生成代码大小 |
|------|-------------|---------|------------|
| HAL_GPIO_TogglePin | ~80 ns | 1x (基准) | ~60 字节 |
| LL_GPIO_TogglePin | ~12 ns | 6.7x | ~4 字节 |
| 直接寄存器操作 | ~6 ns | 13.3x | ~4 字节 |
| 位带操作 | ~6 ns | 13.3x | ~8 字节 |

*测试环境：STM32F407 @ 168 MHz, -O2 优化*

### 代码体积对比

| 外设 | HAL 库体积 | LL 库体积 | 比例 |
|------|-----------|----------|------|
| GPIO | ~2 KB | ~0.5 KB | 4:1 |
| UART | ~8 KB | ~2 KB | 4:1 |
| SPI | ~6 KB | ~1.5 KB | 4:1 |
| TIM | ~12 KB | ~3 KB | 4:1 |
| 全部外设 | ~100 KB | ~25 KB | 4:1 |

---

## STM32 HAL 库结构

### HAL 库文件组织

```
STM32F4xx_HAL_Driver/
├── Inc/
│   ├── stm32f4xx_hal.h           /* HAL 主头文件 */
│   ├── stm32f4xx_hal_gpio.h      /* GPIO 驱动 */
│   ├── stm32f4xx_hal_uart.h      /* UART 驱动 */
│   ├── stm32f4xx_hal_spi.h       /* SPI 驱动 */
│   ├── stm32f4xx_hal_i2c.h       /* I2C 驱动 */
│   ├── stm32f4xx_hal_tim.h       /* 定时器驱动 */
│   └── ...
├── Src/
│   ├── stm32f4xx_hal.c           /* HAL 核心实现 */
│   ├── stm32f4xx_hal_gpio.c      /* GPIO 实现 */
│   ├── stm32f4xx_hal_uart.c      /* UART 实现 */
│   └── ...
```

### HAL 库句柄（Handle）模式

```c
/* HAL 库使用句柄结构体管理外设状态 */
typedef struct {
    USART_TypeDef           *Instance;    /* 外设寄存器基地址 */
    UART_InitTypeDef        Init;         /* 初始化参数 */
    uint8_t                 *pTxBuffPtr;  /* 发送缓冲区指针 */
    uint16_t                TxXferSize;   /* 发送数据大小 */
    __IO uint16_t           TxXferCount;  /* 发送计数器 */
    uint8_t                 *pRxBuffPtr;  /* 接收缓冲区指针 */
    uint16_t                RxXferSize;   /* 接收数据大小 */
    __IO uint16_t           RxXferCount;  /* 接收计数器 */
    DMA_HandleTypeDef       *hdmatx;      /* DMA 发送句柄 */
    DMA_HandleTypeDef       *hdmarx;      /* DMA 接收句柄 */
    HAL_LockTypeDef         Lock;         /* 锁状态 */
    __IO HAL_UART_StateTypeDef gState;    /* 全局状态 */
    __IO HAL_UART_StateTypeDef RxState;   /* 接收状态 */
    __IO uint32_t           ErrorCode;    /* 错误代码 */
} UART_HandleTypeDef;

/* 全局 UART 句柄 */
UART_HandleTypeDef huart1;

/* 初始化 UART */
void MX_USART1_UART_Init(void)
{
    huart1.Instance          = USART1;
    huart1.Init.BaudRate     = 115200;
    huart1.Init.WordLength   = UART_WORDLENGTH_8B;
    huart1.Init.StopBits     = UART_STOPBITS_1;
    huart1.Init.Parity       = UART_PARITY_NONE;
    huart1.Init.Mode         = UART_MODE_TX_RX;
    huart1.Init.HwFlowCtl    = UART_HWCONTROL_NONE;
    huart1.Init.OverSampling = UART_OVERSAMPLING_16;
    HAL_UART_Init(&huart1);
}
```

---

## CMSIS-RTOS2 抽象层

### 统一的 RTOS API

```c
/* CMSIS-RTOS2 定义了统一的 RTOS 接口 */
/* 同一套 API 可以运行在 FreeRTOS、RT-Thread、Zephyr 上 */

#include "cmsis_os2.h"

/* 任务创建 */
osThreadId_t task_id;
osThreadAttr_t task_attr = {
    .name       = "sensor_task",
    .stack_size = 1024,
    .priority   = osPriorityNormal,
};

void sensor_task(void *argument)
{
    while (1) {
        read_sensors();
        osDelay(10);  /* 延迟 10ms */
    }
}

/* 消息队列 */
osMessageQueueId_t msg_queue;

void producer_task(void *argument)
{
    sensor_data_t data;
    while (1) {
        data = read_sensor();
        osMessageQueuePut(msg_queue, &data, 0, osWaitForever);
    }
}

void consumer_task(void *argument)
{
    sensor_data_t data;
    while (1) {
        osMessageQueueGet(msg_queue, &data, NULL, osWaitForever);
        process_data(&data);
    }
}

/* 信号量 */
osSemaphoreId_t sem;

void isr_handler(void)
{
    osSemaphoreRelease(sem);  /* 中断中释放信号量 */
}

void waiting_task(void *argument)
{
    while (1) {
        osSemaphoreAcquire(sem, osWaitForever);
        /* 信号量获取成功，处理事件 */
    }
}

/* 主函数 */
int main(void)
{
    osKernelInitialize();

    msg_queue = osMessageQueueNew(8, sizeof(sensor_data_t), NULL);
    sem = osSemaphoreNew(1, 0, NULL);
    task_id = osThreadNew(sensor_task, NULL, &task_attr);

    osKernelStart();
}
```

---

## CMSIS-DSP 库

### 常用 DSP 函数

```c
#include "arm_math.h"

/* 1. 向量运算 */
float32_t a[4] = {1.0f, 2.0f, 3.0f, 4.0f};
float32_t b[4] = {5.0f, 6.0f, 7.0f, 8.0f};
float32_t result[4];

arm_add_f32(a, b, result, 4);     /* result = a + b */
arm_sub_f32(a, b, result, 4);     /* result = a - b */
arm_mult_f32(a, b, result, 4);    /* result = a * b */
arm_dot_prod_f32(a, b, 4, &result[0]);  /* result[0] = a . b (点积) */

/* 2. 矩阵运算 */
arm_matrix_instance_f32 mat_a, mat_b, mat_c;
float32_t data_a[3][3] = {{1,2,3},{4,5,6},{7,8,9}};
float32_t data_b[3][3] = {{9,8,7},{6,5,4},{3,2,1}};
float32_t data_c[3][3];

arm_mat_init_f32(&mat_a, 3, 3, (float32_t *)data_a);
arm_mat_init_f32(&mat_b, 3, 3, (float32_t *)data_b);
arm_mat_init_f32(&mat_c, 3, 3, (float32_t *)data_c);

arm_mat_mult_f32(&mat_a, &mat_b, &mat_c);  /* C = A × B */

/* 3. FIR 滤波器 */
#define FIR_TAP_NUM  16
arm_fir_instance_f32 fir_instance;
float32_t fir_state[FIR_TAP_NUM + 4];
float32_t fir_coeffs[FIR_TAP_NUM] = { /* 滤波器系数 */ };

arm_fir_init_f32(&fir_instance, FIR_TAP_NUM, fir_coeffs, fir_state, 1);

float32_t input_sample, output_sample;
arm_fir_f32(&fir_instance, &input_sample, &output_sample, 1);

/* 4. FFT */
#define FFT_SIZE  256
arm_cfft_radix4_instance_f32 fft_instance;
float32_t fft_input[FFT_SIZE * 2];  /* 交替存放实部和虚部 */

arm_cfft_radix4_init_f32(&fft_instance, FFT_SIZE, 0, 1);
arm_cfft_radix4_f32(&fft_instance, fft_input);

/* 计算幅值 */
float32_t fft_magnitude[FFT_SIZE / 2];
arm_cmplx_mag_f32(fft_input, fft_magnitude, FFT_SIZE / 2);
```

---

## UAV 应用：CMSIS-DSP 在飞控中的使用

```c
/* 使用 CMSIS-DSP 进行 IMU 数据滤波 */

/* 低通滤波器（一阶 IIR） */
typedef struct {
    float alpha;     /* 滤波系数 */
    float prev;      /* 上一次输出 */
} lowpass_filter_t;

float lowpass_update(lowpass_filter_t *f, float input)
{
    f->prev = f->alpha * input + (1.0f - f->alpha) * f->prev;
    return f->prev;
}

/* 使用 CMSIS-DSP 的滑动平均滤波器 */
#define MAV_FILTER_SIZE  8
arm_fir_instance_f32 accel_filter;
float32_t filter_state[MAV_FILTER_SIZE + 1];
float32_t filter_coeffs[MAV_FILTER_SIZE];  /* 全 1/N */

void imu_filter_init(void)
{
    for (int i = 0; i < MAV_FILTER_SIZE; i++) {
        filter_coeffs[i] = 1.0f / MAV_FILTER_SIZE;
    }
    arm_fir_init_f32(&accel_filter, MAV_FILTER_SIZE,
                     filter_coeffs, filter_state, 1);
}

float filter_accel(float raw_value)
{
    float filtered;
    arm_fir_f32(&accel_filter, &raw_value, &filtered, 1);
    return filtered;
}
```

---

## 关键资源

- [CMSIS 官方文档](https://arm-software.github.io/CMSIS_5/)
- [CMSIS GitHub 仓库](https://github.com/ARM-software/CMSIS_5)
- [STM32CubeF4 HAL 库](https://github.com/STMicroelectronics/STM32CubeF4)
- [CMSIS-DSP 函数参考](https://arm-software.github.io/CMSIS_5/DSP/html/index.html)

## 延伸阅读

- [01-ARM架构概述与Cortex-M系列](./01-ARM架构概述与Cortex-M系列.md) — ARM 生态系统
- [06-调试技术与工具链](./06-调试技术与工具链.md) — 开发工具
- [04-中断与异常处理](./04-中断与异常处理.md) — NVIC 的 CMSIS 抽象

## 思考题

1. 在一个 Flash 只有 64KB 的项目中，你会选择 HAL 库还是 LL 库？为什么？
2. CMSIS-RTOS2 的优势是什么？如果项目确定只使用 FreeRTOS，是否还需要 CMSIS-RTOS2 抽象层？
3. CMSIS-DSP 的 FIR 滤波器函数使用了哪些 Cortex-M4 的 DSP 指令来加速运算？

<details>
<summary>参考答案</summary>

1. 应选择 LL 库。64KB Flash 非常紧张，HAL 库的全部外设驱动可能占用 100KB+，超出 Flash 容量。LL 库体积约为 HAL 的 1/4，且 LL 函数大多内联编译为直接寄存器操作，不会产生额外的函数调用开销。如果连 LL 库都太大，可以直接使用寄存器操作。

2. CMSIS-RTOS2 的优势是**可移植性**：同一套 API 可以在 FreeRTOS、RT-Thread、Zephyr 等不同 RTOS 上运行。如果项目确定只使用 FreeRTOS，使用 CMSIS-RTOS2 仍然有好处：(1) API 设计更现代化（支持超时、属性参数）；(2) 未来迁移 RTOS 的成本低；(3) 与 CMSIS 生态其他组件集成更好。但如果追求极致性能和最小体积，直接使用 FreeRTOS 原生 API 更合适。

3. CMSIS-DSP 的 FIR 滤波器主要使用了 `SMLAD`（双 16 位乘加）和 `SMLALD`（双 16 位乘加累加到 64 位）指令。这些指令在单周期内完成两次 16 位乘法和一次 32 位加法，吞吐量是普通 `MLA` 指令的 2 倍。对于 32 位浮点运算，使用 `VMLA.F32` 和 `VMLS.F32` 等 FPU 指令。

</details>
