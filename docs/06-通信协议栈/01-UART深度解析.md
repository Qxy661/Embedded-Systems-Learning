# UART深度解析

> 预计阅读：18 分钟 | 前置知识：串行通信概念、嵌入式C语言基础

---

## UART帧格式

UART（Universal Asynchronous Receiver/Transmitter）是最常用的异步串行通信接口。

```mermaid
graph LR
    subgraph "UART帧格式"
        IDLE["空闲<br/>高电平"] --> START["起始位<br/>0"]
        START --> D0["D0"]
        D0 --> D1["D1"]
        D1 --> D2["D2"]
        D2 --> D3["D3"]
        D3 --> D4["D4"]
        D4 --> D5["D5"]
        D5 --> D6["D6"]
        D6 --> D7["D7"]
        D7 --> PARITY["校验位<br/>(可选)"]
        PARITY --> STOP["停止位<br/>1/1.5/2"]
        STOP --> IDLE2["空闲<br/>高电平"]
    end
```

### 帧参数

| 参数 | 可选值 | 说明 |
|------|--------|------|
| **数据位** | 5, 6, 7, 8, 9 | 每帧有效数据位数 |
| **校验位** | None, Even, Odd | 错误检测 |
| **停止位** | 1, 1.5, 2 | 帧结束标志 |
| **波特率** | 9600, 115200, 921600等 | 每秒传输的符号数 |

### 波特率与比特率

```
比特率 = 波特率 × 每符号位数

对于UART（二进制调制）:
比特率 = 波特率 (1 bit per symbol)

示例: 115200 bps, 8N1
每帧 = 1(起始) + 8(数据) + 0(校验) + 1(停止) = 10 bits
有效数据率 = 115200 × 8/10 = 92160 bps = ~11.5 KB/s
```

## 波特率生成

### 时钟分频原理

```mermaid
graph LR
    CLK["参考时钟<br/>f_clk"] --> DIV["分频器<br/>BRR寄存器"] --> BAUD["波特率<br/>f_baud"]

    BRR["BRR = f_clk / (16 × f_baud)<br/>或<br/>BRR = f_clk / (8 × f_baud)<br/>过采样模式"]
```

```c
/* 波特率计算示例 */
/* 假设参考时钟为72MHz，目标波特率115200 */

/* 16倍过采样 */
#define UART_CLK    72000000
#define BAUD_RATE   115200
#define OVERSAMPLE  16

uint16_t brr = UART_CLK / (OVERSAMPLE * BAUD_RATE);
/* brr = 72000000 / (16 * 115200) = 39.0625 ≈ 39 */

/* 8倍过采样（更高精度） */
#define OVERSAMPLE8 8
uint16_t brr8 = UART_CLK / (OVERSAMPLE8 * BAUD_RATE);
/* brr8 = 72000000 / (8 * 115200) = 78.125 ≈ 78 */
```

## UART硬件架构

```mermaid
graph TB
    subgraph "UART硬件架构"
        TX_FIFO["发送FIFO"]
        TX_SHIFT["发送移位寄存器"]
        RX_SHIFT["接收移位寄存器"]
        RX_FIFO["接收FIFO"]
        BAUD_GEN["波特率发生器"]
        CTRL["控制寄存器"]
        STATUS["状态寄存器"]

        CPU["CPU/总线"] --> TX_FIFO
        TX_FIFO --> TX_SHIFT
        TX_SHIFT --> TX_PIN["TX引脚"]
        RX_PIN["RX引脚"] --> RX_SHIFT
        RX_SHIFT --> RX_FIFO
        RX_FIFO --> CPU
        BAUD_GEN --> TX_SHIFT
        BAUD_GEN --> RX_SHIFT
        CTRL --> TX_FIFO
        CTRL --> RX_FIFO
    end
```

## FIFO与DMA

### FIFO模式

FIFO（First In First Out）缓冲区减少CPU中断次数，提高吞吐量。

```c
/* FIFO配置示例 */
#define UART_FCR    0x08  /* FIFO控制寄存器 */

/* 启用FIFO，设置触发级别 */
uint8_t fcr = 0x01;  /* 启用FIFO */
fcr |= (0x02 << 6); /* 触发级别: 16字节 */
writel(fcr, base + UART_FCR);

/* FIFO触发级别选择 */
typedef enum {
    FIFO_TRIGGER_1  = 0x00,  /* 1字节触发 */
    FIFO_TRIGGER_4  = 0x40,  /* 4字节触发 */
    FIFO_TRIGGER_8  = 0x80,  /* 8字节触发 */
    FIFO_TRIGGER_14 = 0xC0,  /* 14字节触发 */
} fifo_trigger_t;
```

### DMA模式

DMA（Direct Memory Access）允许UART直接与内存交换数据，无需CPU参与。

```mermaid
graph LR
    subgraph "UART DMA传输"
        UART_RX["UART RX"] -->|"DMA通道"| MEM_RX["接收缓冲区<br/>(内存)"]
        MEM_TX["发送缓冲区<br/>(内存)"] -->|"DMA通道"| UART_TX["UART TX"]
        CPU2["CPU"] -.->|"配置DMA"| MEM_RX
        CPU2 -.->|"配置DMA"| MEM_TX
    end
```

```c
/* UART DMA接收配置 */
struct uart_dma {
    struct dma_chan *rx_chan;
    struct dma_chan *tx_chan;
    dma_addr_t rx_dma_addr;
    dma_addr_t tx_dma_addr;
    char rx_buf[4096];
    char tx_buf[4096];
};

/* 配置DMA接收 */
static int uart_dma_rx_setup(struct uart_dma *dma)
{
    struct dma_slave_config config = {
        .direction = DMA_DEV_TO_MEM,
        .src_addr = UART_RX_REG,      /* UART数据寄存器地址 */
        .src_addr_width = DMA_SLAVE_BUSWIDTH_1_BYTE,
        .src_maxburst = 16,            /* FIFO触发级别 */
    };

    dmaengine_slave_config(dma->rx_chan, &config);

    /* 启动DMA接收 */
    dmaengine_prep_slave_single(dma->rx_chan,
                                 dma->rx_dma_addr,
                                 sizeof(dma->rx_buf),
                                 DMA_DEV_TO_MEM,
                                 DMA_PREP_INTERRUPT | DMA_CTRL_ACK);

    return 0;
}
```

## 流控制

### 硬件流控制（RTS/CTS）

```mermaid
graph LR
    subgraph "硬件流控制 RTS/CTS"
        DEV_A["设备A"] -->|"RTS (Request to Send)"| DEV_B["设备B"]
        DEV_B -->|"CTS (Clear to Send)"| DEV_A
        DEV_A -->|"TX数据"| DEV_B
    end
```

```c
/* 硬件流控制配置 */
#define UART_MCR    0x04  /* Modem控制寄存器 */

/* 启用RTS/CTS自动流控制 */
uint8_t mcr = readl(base + UART_MCR);
mcr |= (1 << 1);  /* RTS */
mcr |= (1 << 7);  /* 自动流控制使能 */
writel(mcr, base + UART_MCR);
```

### 软件流控制（XON/XOFF）

```c
/* 软件流控制 */
#define XON  0x11   /* Ctrl+Q */
#define XOFF 0x13   /* Ctrl+S */

/* 发送XOFF暂停对方发送 */
static void uart_send_xoff(struct uart_port *port)
{
    uart_write(port, XOFF);
}

/* 发送XON恢复对方发送 */
static void uart_send_xon(struct uart_port *port)
{
    uart_write(port, XON);
}
```

## 错误检测

### UART错误类型

| 错误类型 | 原因 | 检测方式 |
|---------|------|---------|
| **帧错误 (Framing Error)** | 停止位为低电平 | 硬件自动检测 |
| **校验错误 (Parity Error)** | 校验位不匹配 | 硬件自动检测 |
| **溢出错误 (Overrun Error)** | FIFO满，数据丢失 | 硬件自动检测 |
| **噪声错误 (Noise Error)** | 信号干扰 | 硬件自动检测（部分UART） |

```c
/* 错误状态检查 */
#define UART_LSR    0x00  /* 线路状态寄存器 */

uint8_t lsr = readl(base + UART_LSR);

if (lsr & (1 << 1))  /* OE - 溢出错误 */
    pr_err("UART: Overrun error\n");
if (lsr & (1 << 2))  /* PE - 校验错误 */
    pr_err("UART: Parity error\n");
if (lsr & (1 << 3))  /* FE - 帧错误 */
    pr_err("UART: Framing error\n");
if (lsr & (1 << 4))  /* BI - 间隔检测 */
    pr_err("UART: Break interrupt\n");
```

## Linux UART驱动

### 串口子系统架构

```mermaid
graph TB
    subgraph "Linux串口子系统"
        USER_APP["用户空间<br/>应用程序"]
        TTY_LAYER["TTY层<br/>/dev/ttySx"]
        SERIAL_CORE["串口核心<br/>uart_port/uart_driver"]
        UART_DRV["UART驱动<br/>硬件操作"]
        HW_UART["UART硬件"]

        USER_APP -->|"open/read/write"| TTY_LAYER
        TTY_LAYER --> SERIAL_CORE
        SERIAL_CORE --> UART_DRV
        UART_DRV --> HW_UART
    end
```

### 简化UART驱动

```c
/* 简化的UART驱动框架 */
static struct uart_ops my_uart_ops = {
    .startup  = my_uart_startup,
    .shutdown = my_uart_shutdown,
    .tx_empty = my_uart_tx_empty,
    .set_termios = my_uart_set_termios,
    .start_tx = my_uart_start_tx,
    .stop_tx  = my_uart_stop_tx,
    .stop_rx  = my_uart_stop_rx,
    .type     = my_uart_type,
};

static struct uart_driver my_uart_driver = {
    .owner       = THIS_MODULE,
    .driver_name = "my_uart",
    .dev_name    = "ttyMY",
    .nr          = 1,
    .cons        = &my_uart_console,
};
```

## 无人机应用：UART通信

```mermaid
graph TB
    subgraph "无人机UART通信架构"
        FC["飞控SoC"]
        GPS_UART["UART1<br/>GPS模块<br/>9600bps"]
        TELEM_UART["UART2<br/>数传电台<br/>57600bps"]
        DEBUG_UART["UART3<br/>调试串口<br/>115200bps"]
        RC_UART["UART4<br/>接收机<br/>115200bps"]

        FC --> GPS_UART
        FC --> TELEM_UART
        FC --> DEBUG_UART
        FC --> RC_UART
    end
```

| UART | 连接设备 | 波特率 | 协议 | 数据格式 |
|------|---------|--------|------|---------|
| UART1 | GPS模块 | 9600-115200 | NMEA/UBX | 8N1 |
| UART2 | 数传电台 | 57600 | MAVLink | 8N1 |
| UART3 | 调试串口 | 115200 | Shell | 8N1 |
| UART4 | RC接收机 | 115200 | CRSF/SBUS | 8E2/8N1 |
| UART5 | 备用 | - | - | - |

```c
/* 无人机GPS UART配置 */
static void gps_uart_init(void __iomem *base)
{
    /* 波特率: 9600 */
    uint16_t brr = UART_CLK / (16 * 9600);
    writew(brr, base + UART_BRR);

    /* 8N1, 启用接收中断 */
    writel(0x0C, base + UART_CR1);  /* TE + RE */
    writel(0x20, base + UART_CR1);  /* RXNE中断使能 */
}
```

## 关键资源

- [Linux串口文档](https://www.kernel.org/doc/html/latest/driver-api/serial/serial-rs485.html)
- [UART Wikipedia](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter)
- [MAX3232电平转换器](https://datasheets.maximintegrated.com/en/ds/MAX3222-MAX3232.pdf)

## 延伸阅读

- [CAN总线与汽车电子](./02-CAN总线与汽车电子.md) - 另一种串行协议
- [设备树Device Tree](../04-嵌入式Linux/06-设备树Device-Tree.md) - UART节点定义
- [字符设备驱动](../05-设备驱动开发/02-字符设备驱动.md) - 驱动开发基础

## 思考题

1. UART的波特率误差容限是多少？为什么115200bps比9600bps更容易出现通信错误？
2. 在什么场景下应该使用DMA模式而不是中断模式接收UART数据？
3. 解释UART硬件流控制（RTS/CTS）的工作原理。与软件流控制相比有什么优势？

<details>
<summary>参考答案</summary>

1. 通常UART波特率误差容限约为2-3%。115200bps更容易出错的原因：(1)每位持续时间短（约8.7us vs 104us），时钟抖动影响更大；(2)高波特率对时钟精度要求更高；(3)长距离传输时信号衰减和干扰更明显。选择非标准波特率时需计算实际误差是否在容限内。

2. DMA适合：(1)高波特率（>460800bps）大数据量传输；(2)持续数据流（如GPS NMEA数据）；(3)需要CPU做其他实时任务。中断适合：(1)低波特率少量数据；(2)命令-响应模式通信；(3)需要逐字节处理的协议。DMA减少了CPU中断开销，但配置复杂且需要额外硬件支持。

3. 硬件流控制：接收方FIFO快满时拉低RTS信号，发送方检测到CTS无效后停止发送。接收方处理完数据后恢复RTS，发送方继续发送。优势：(1)硬件信号响应快（微秒级）；(2)不占用数据带宽；(3)可靠性高。软件流控制：发送XOFF/XON字符控制，缺点是会占用数据通道且不能传输XON/XOFF字符。

</details>
