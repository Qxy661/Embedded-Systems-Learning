# Cortex-M 处理器核心

> 预计阅读：20 分钟 | 前置知识：ARM 架构概述、计算机体系结构基础

---

## 寄存器组

### Cortex-M 寄存器全览

Cortex-M 处理器有 **16 个通用寄存器 + 若干特殊寄存器**：

```
+--------------------------------------------------+
|  通用寄存器 (General-Purpose Registers)            |
+--------------------------------------------------+
|  R0  | 通用，函数第1个参数/返回值                    |
|  R1  | 通用，函数第2个参数                          |
|  R2  | 通用，函数第3个参数                          |
|  R3  | 通用，函数第4个参数                          |
|  R4  | 通用（callee-saved）                        |
|  R5  | 通用（callee-saved）                        |
|  R6  | 通用（callee-saved）                        |
|  R7  | 通用（callee-saved）/ Thumb 帧指针           |
|  R8  | 通用（callee-saved）                        |
|  R9  | 通用（callee-saved，平台相关）                |
|  R10 | 通用（callee-saved）                        |
|  R11 | 通用（callee-saved）                        |
|  R12 | 通用（scratch，IP 寄存器）                    |
|  R13 | SP (Stack Pointer) - 主栈/进程栈              |
|  R14 | LR (Link Register) - 函数返回地址             |
|  R15 | PC (Program Counter) - 当前执行地址           |
+--------------------------------------------------+
|  特殊寄存器 (Special Registers)                    |
+--------------------------------------------------+
| xPSR | 组合程序状态寄存器                          |
|      | - APSR: 应用程序标志 (N,Z,C,V,Q)           |
|      | - IPSR: 中断/异常编号                       |
|      | - EPSR: 执行状态 (Thumb位, IT/IF块)         |
| PRIMASK | 中断屏蔽（关中断）                        |
| FAULTMASK | 故障屏蔽                               |
| BASEPRI | 基础优先级屏蔽                            |
| CONTROL | 控制寄存器（栈选择、特权级别）               |
+--------------------------------------------------+
```

### ARM 调用约定（AAPCS）

```c
/* 函数调用时寄存器使用规则 */
void function_example(int a, int b, int c, int d, int e)
/*                     R0     R1     R2     R3     栈上传递 */

{
    /* a → R0, b → R1, c → R2, d → R3 */
    /* e 通过栈传递（第5个及以后的参数） */

    int local1 = a + b;     /* 使用 R0-R3（caller-saved） */
    int local2 = c * d;     /* 编译器可能分配到 R4-R11（callee-saved） */

    callee_function(local1, local2);

    /* 返回值通过 R0 传递（64位值用 R0+R1） */
}
```

| 寄存器 | 用途 | 调用约定 |
|--------|------|---------|
| R0-R3 | 参数传递 / 返回值 / 临时变量 | Caller-saved（调用者保存） |
| R4-R11 | 局部变量 | Callee-saved（被调用者保存） |
| R12 (IP) | 链接器临时寄存器 | Caller-saved |
| R13 (SP) | 栈指针 | 特殊，由硬件管理 |
| R14 (LR) | 函数返回地址 | 由 BL 指令自动设置 |
| R15 (PC) | 程序计数器 | 可读写，写入触发跳转 |

---

## 操作模式与特权级别

### 两种操作模式

```mermaid
graph TB
    subgraph 操作模式
        THREAD["Thread 模式<br/>(线程模式)<br/>执行应用代码"]
        HANDLER["Handler 模式<br/>(处理模式)<br/>执行异常/中断处理"]
    end

    subgraph 特权级别
        PRIV["特权级<br/>可访问所有资源<br/>可修改 NVIC/MPU"]
        UNPRIV["非特权级<br/>受限访问<br/>不能修改系统配置"]
    end

    THREAD -->|"可配置"| PRIV
    THREAD -->|"可配置"| UNPRIV
    HANDLER -->|"始终"| PRIV

    PRIV -->|"上电复位后"| THREAD
    HANDLER -->|"中断触发"| HANDLER

    style THREAD fill:#4CAF50,color:#fff
    style HANDLER fill:#F44336,color:#fff
    style PRIV fill:#2196F3,color:#fff
    style UNPRIV fill:#FF9800,color:#fff
```

### CONTROL 寄存器

```c
/* CONTROL 寄存器位定义 */
/*
 * bit[0]: SPSEL
 *   0 = 使用 MSP (Main Stack Pointer) - Handler 模式始终使用
 *   1 = 使用 PSP (Process Stack Pointer) - Thread 模式可选
 *
 * bit[1]: nPRIV (仅 Thread 模式)
 *   0 = 特权级
 *   1 = 非特权级
 *
 * bit[2]: FPCA (Cortex-M4F/M7)
 *   0 = FPU 上下文未使用
 *   1 = FPU 上下文已使用（入栈时需保存 FPU 寄存器）
 */

/* 切换到 PSP（用于 RTOS 任务栈隔离） */
static inline void switch_to_psp(void)
{
    __asm__ volatile (
        "MRS  R0, CONTROL\n"   /* 读取 CONTROL */
        "ORR  R0, R0, #2\n"    /* 设置 SPSEL = 1 (使用 PSP) */
        "MSR  CONTROL, R0\n"   /* 写回 CONTROL */
        "ISB\n"                 /* 指令同步屏障 */
        ::: "r0"
    );
}

/* 设置 PSP 栈指针 */
static inline void set_psp(uint32_t stack_addr)
{
    __asm__ volatile ("MSR PSP, %0" : : "r"(stack_addr));
}
```

---

## 指令集：Thumb 与 Thumb-2

### 指令集演进

| 指令集 | 位宽 | 状态 | 说明 |
|--------|------|------|------|
| ARM | 32 位 | ARM 状态 | 高性能，代码密度低（Cortex-M 不支持） |
| Thumb | 16 位 | Thumb 状态 | 代码密度高，功能有限 |
| Thumb-2 | 16/32 位混合 | Thumb 状态 | 最佳平衡，Cortex-M3+ 使用 |

### 常用 Thumb-2 指令

```asm
; ============================================================
; 数据处理指令
; ============================================================

MOV  R0, #42          ; R0 = 42（立即数）
MOV  R1, R0           ; R1 = R0（寄存器传送）
MOVS R2, #0           ; R2 = 0，并更新标志位

ADD  R0, R1, R2       ; R0 = R1 + R2
ADD  R0, R0, #10      ; R0 = R0 + 10
SUB  R0, R1, R2       ; R0 = R1 - R2
MUL  R0, R1, R2       ; R0 = R1 * R2
UDIV R0, R1, R2       ; R0 = R1 / R2（无符号除法，Cortex-M3+）

AND  R0, R1, R2       ; R0 = R1 & R2
ORR  R0, R1, R2       ; R0 = R1 | R2
EOR  R0, R1, R2       ; R0 = R1 ^ R2
BIC  R0, R1, R2       ; R0 = R1 & ~R2（位清除）

LSL  R0, R1, #4       ; R0 = R1 << 4（逻辑左移）
LSR  R0, R1, #4       ; R0 = R1 >> 4（逻辑右移）
ASR  R0, R1, #4       ; R0 = R1 >> 4（算术右移，保留符号）

; ============================================================
; 访存指令
; ============================================================

LDR  R0, [R1]         ; R0 = *R1（加载字）
LDR  R0, [R1, #4]     ; R0 = *(R1 + 4)（带偏移加载）
LDRB R0, [R1]         ; R0 = *(uint8_t*)R1（加载字节）
LDRH R0, [R1]         ; R0 = *(uint16_t*)R1（加载半字）
LDR  R0, [R1, R2]     ; R0 = *(R1 + R2)（寄存器偏移）

STR  R0, [R1]         ; *R1 = R0（存储字）
STRB R0, [R1]         ; *(uint8_t*)R1 = R0（存储字节）

; 批量加载/存储（栈操作常用）
PUSH {R4-R7, LR}      ; 保存寄存器到栈
POP  {R4-R7, PC}      ; 恢复寄存器并返回

; ============================================================
; 分支指令
; ============================================================

B    label             ; 无条件跳转
BEQ  label             ; 相等时跳转（Z=1）
BNE  label             ; 不相等时跳转（Z=0）
BLT  label             ; 小于时跳转（有符号）
BGT  label             ; 大于时跳转（有符号）

BL   function          ; 调用函数（LR = 返回地址）
BX   LR                ; 函数返回
BLX  R0                ; 调用函数指针

; ============================================================
; 系统指令
; ============================================================

MRS  R0, PRIMASK       ; 读取中断屏蔽寄存器
MSR  PRIMASK, R0       ; 写入中断屏蔽寄存器
CPSID I                ; 关中断
CPSIE I                ; 开中断

SEV                    ; 发送事件
WFE                    ; 等待事件（低功耗）
WFI                    ; 等待中断（低功耗）
DSB                    ; 数据同步屏障
ISB                    ; 指令同步屏障
DMB                    ; 数据内存屏障

SVC  #0                ; 系统服务调用
BKPT #0                ; 断点（调试用）
NOP                    ; 空操作
```

---

## 内存模型

### 统一地址空间

Cortex-M 使用 **4 GB 统一地址空间**，各区域功能固定：

```
地址范围                  大小     用途
0x00000000-0x1FFFFFFF   512 MB   Code (Flash/SRAM 映射)
0x20000000-0x3FFFFFFF   512 MB   SRAM
0x40000000-0x5FFFFFFF   512 MB   外设 (APB/AHB)
0x60000000-0x9FFFFFFF   1 GB     外部 RAM (SDRAM)
0xA0000000-0xDFFFFFFF   1 GB     外部设备
0xE0000000-0xE00FFFFF   1 MB     私有外设总线 (NVIC, SysTick, MPU)
0xE0100000-0xFFFFFFFF   ~511 MB  厂商定义区域
```

### Bit-Banding（位带操作）

Bit-Banding 允许**原子性地**读写单个比特，无需 Read-Modify-Write：

```c
/*
 * Bit-Banding 原理：
 * 将 SRAM 或外设地址空间中的每一个比特，映射到一个 32 位字地址。
 * 写入该字地址的最低位，等价于原子性地设置/清除原始地址中的对应比特。
 *
 * 映射公式：
 * bit_word_addr = bit_band_base + (byte_offset × 32) + (bit_number × 4)
 *
 * SRAM 位带：
 *   位带别名: 0x22000000 - 0x23FFFFFF
 *   位带区域: 0x20000000 - 0x200FFFFF
 *
 * 外设位带：
 *   位带别名: 0x42000000 - 0x43FFFFFF
 *   位带区域: 0x40000000 - 0x400FFFFF
 */

/* 位带地址计算宏 */
#define SRAM_BITBAND_BASE   0x22000000U
#define SRAM_BASE           0x20000000U
#define PERIPH_BITBAND_BASE 0x42000000U
#define PERIPH_BASE         0x40000000U

#define BITBAND_SRAM(addr, bit)    \
    (SRAM_BITBAND_BASE + (((uint32_t)(addr) - SRAM_BASE) * 32) + ((bit) * 4))

#define BITBAND_PERIPH(addr, bit)  \
    (PERIPH_BITBAND_BASE + (((uint32_t)(addr) - PERIPH_BASE) * 32) + ((bit) * 4))

/* 使用示例：原子性操作 GPIO */
#define GPIOA_ODR  (*(volatile uint32_t *)0x40020014)

/* 原子设置 PA5 */
volatile uint32_t *pa5_set = (volatile uint32_t *)BITBAND_PERIPH(&GPIOA_ODR, 5);
*pa5_set = 1;   /* 原子操作，无需关中断 */

/* 原子清除 PA5 */
*pa5_set = 0;

/* 在多线程/中断环境中使用位带的优势 */
static volatile uint32_t flag;
#define FLAG_BIT  0

void set_flag(void)
{
    volatile uint32_t *p = (volatile uint32_t *)BITBAND_SRAM(&flag, FLAG_BIT);
    *p = 1;   /* 原子操作 */
}

void clear_flag(void)
{
    volatile uint32_t *p = (volatile uint32_t *)BITBAND_SRAM(&flag, FLAG_BIT);
    *p = 0;   /* 原子操作 */
}

bool check_flag(void)
{
    volatile uint32_t *p = (volatile uint32_t *)BITBAND_SRAM(&flag, FLAG_BIT);
    return *p != 0;
}
```

---

## 内联汇编示例

### 关键操作的内联汇编

```c
/* 1. 临界区保护 */
static inline uint32_t enter_critical(void)
{
    uint32_t primask;
    __asm__ volatile (
        "MRS  %0, PRIMASK\n"
        "CPSID I\n"
        "DSB\n"
        "ISB\n"
        : "=r"(primask)
        :
        : "memory"
    );
    return primask;
}

static inline void exit_critical(uint32_t primask)
{
    __asm__ volatile (
        "MSR  PRIMASK, %0\n"
        "DSB\n"
        "ISB\n"
        :
        : "r"(primask)
        : "memory"
    );
}

/* 2. 前导零计数（CLZ）- 用于调度器查找最高优先级任务 */
static inline uint32_t clz(uint32_t value)
{
    uint32_t result;
    __asm__ volatile ("CLZ %0, %1" : "=r"(result) : "r"(value));
    return result;
}

/* 3. 字节序交换 */
static inline uint32_t swap_bytes(uint32_t value)
{
    uint32_t result;
    __asm__ volatile ("REV %0, %1" : "=r"(result) : "r"(value));
    return result;
}

/* 4. 内存屏障 */
#define DSB()  __asm__ volatile ("DSB" ::: "memory")
#define ISB()  __asm__ volatile ("ISB" ::: "memory")
#define DMB()  __asm__ volatile ("DMB" ::: "memory")

/* 5. 等待中断（低功耗） */
#define WFI()  __asm__ volatile ("WFI")
#define WFE()  __asm__ volatile ("WFE")

/* 6. 读取 MSP 和 PSP */
static inline uint32_t get_msp(void)
{
    uint32_t msp;
    __asm__ volatile ("MRS %0, MSP" : "=r"(msp));
    return msp;
}

static inline uint32_t get_psp(void)
{
    uint32_t psp;
    __asm__ volatile ("MRS %0, PSP" : "=r"(psp));
    return psp;
}
```

---

## UAV 应用：Cortex-M 核心特性在飞控中的使用

```c
/* 飞控系统中的 Cortex-M 核心特性应用 */

/* 1. 使用 FPU 进行姿态四元数运算 */
void quaternion_multiply(float *result, const float *q1, const float *q2)
{
    /* Cortex-M4F 的 FPU 使这些浮点运算仅需 1 周期 */
    result[0] = q1[0]*q2[0] - q1[1]*q2[1] - q1[2]*q2[2] - q1[3]*q2[3];
    result[1] = q1[0]*q2[1] + q1[1]*q2[0] + q1[2]*q2[3] - q1[3]*q2[2];
    result[2] = q1[0]*q2[2] - q1[1]*q2[3] + q1[2]*q2[0] + q1[3]*q2[1];
    result[3] = q1[0]*q2[3] + q1[1]*q2[2] - q1[2]*q2[1] + q1[3]*q2[0];
}

/* 2. 使用 DSP 指令进行传感器滤波 */
int32_t fir_filter(const int16_t *coeffs, const int16_t *samples, uint32_t len)
{
    int32_t sum = 0;
    for (uint32_t i = 0; i < len; i++) {
        /* SMLAD 指令：双 16 位乘加，单周期完成 */
        __asm__ volatile (
            "SMLAD %0, %1, %2, %0"
            : "+r"(sum)
            : "r"(((uint32_t)samples[i] << 16) | (uint32_t)samples[i+1]),
              "r"(((uint32_t)coeffs[i] << 16) | (uint32_t)coeffs[i+1])
        );
    }
    return sum;
}

/* 3. 使用 WFI 进入低功耗等待 */
void idle_task(void)
{
    while (1) {
        /* 所有任务就绪后，进入低功耗等待下一个中断 */
        __asm__ volatile ("WFI");
    }
}
```

---

## 关键资源

- [ARM Cortex-M4 技术参考手册](https://developer.arm.com/documentation/dui0553/)
- [ARMv7-M 架构参考手册](https://developer.arm.com/documentation/ddi0403/)
- [CMSIS-Core 头文件](https://github.com/ARM-software/CMSIS_5)
- [Cortex-M 指令集速查卡](https://developer.arm.com/documentation/dui0497/)

## 延伸阅读

- [01-ARM架构概述与Cortex-M系列](./01-ARM架构概述与Cortex-M系列.md) — 架构全景
- [03-存储系统与内存映射](./03-存储系统与内存映射.md) — 深入内存模型
- [04-中断与异常处理](./04-中断与异常处理.md) — NVIC 详解

## 思考题

1. 为什么 Cortex-M 处理器不支持 ARM 指令集（32 位），只支持 Thumb/Thumb-2？这对代码密度和性能有什么影响？
2. 在 RTOS 中，每个任务需要独立的栈。Cortex-M 的双栈指针（MSP/PSP）是如何支持这种需求的？
3. 解释 `CPSID I` 和 `PRIMASK` 的关系。在什么场景下需要使用 `BASEPRI` 而不是 `PRIMASK` 来屏蔽中断？

<details>
<summary>参考答案</summary>

1. Cortex-M 面向微控制器市场，代码密度比极致性能更重要。Thumb-2 的 16/32 位混合编码可以在保持接近 ARM 指令集性能的同时，将代码大小减少约 30%。在 Flash 容量有限（64KB-2MB）的 MCU 中，代码密度直接影响芯片成本（更小的 Flash = 更低的价格）。此外，省略 ARM 指令解码器可以大幅简化硬件设计，减少门电路数量和功耗。

2. Cortex-M 有两个栈指针：MSP（主栈指针）和 PSP（进程栈指针）。上电后默认使用 MSP。RTOS 启动后，Handler 模式（中断/异常处理）始终使用 MSP，而 Thread 模式可以配置为使用 PSP。每个任务创建时分配独立的栈空间，任务运行时 PSP 指向该任务的栈。任务切换时，RTOS 保存当前任务的 PSP 值，加载下一个任务的 PSP 值，实现栈隔离。

3. `CPSID I` 是一条指令，它将 PRIMASK 寄存器置 1，从而屏蔽所有可配置异常（中断）。两者效果相同，`CPSID I` 是 `MSR PRIMASK, #1` 的快捷写法。`BASEPRI` 允许只屏蔽优先级低于某个阈值的中断，保留高优先级中断（如故障处理）。例如，飞控系统中将 IMU 数据采集中断设为最高优先级，使用 `BASEPRI` 可以只屏蔽低优先级的 UART/LED 中断，而不影响 IMU 中断。

</details>
