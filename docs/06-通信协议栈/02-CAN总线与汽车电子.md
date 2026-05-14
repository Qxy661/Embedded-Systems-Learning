# CAN总线与汽车电子

> 预计阅读：20 分钟 | 前置知识：串行通信基础、嵌入式系统概念

---

## CAN协议基础

CAN（Controller Area Network）是ISO 11898标准定义的串行通信协议，广泛应用于汽车、工业自动化和无人机系统。

```mermaid
graph TB
    subgraph "CAN总线拓扑"
        NODE1["节点1<br/>飞控ECU"]
        NODE2["节点2<br/>电机控制器"]
        NODE3["节点3<br/>电池管理"]
        NODE4["节点4<br/>传感器模块"]
        BUS_CAN["CAN总线<br/>差分双绞线<br/>CAN_H + CAN_L"]
        TERM1["120Ω终端电阻"]
        TERM2["120Ω终端电阻"]

        NODE1 --> BUS_CAN
        NODE2 --> BUS_CAN
        NODE3 --> BUS_CAN
        NODE4 --> BUS_CAN
        TERM1 --> BUS_CAN
        TERM2 --> BUS_CAN
    end
```

### 差分信号

```mermaid
graph LR
    subgraph "CAN差分信号"
        CANH["CAN_H<br/>显性: 3.5V<br/>隐性: 2.5V"]
        CANL["CAN_L<br/>显性: 1.5V<br/>隐性: 2.5V"]
        DIFF["差分电压<br/>显性: 2V<br/>隐性: 0V"]
    end

    CANH --> DIFF
    CANL --> DIFF
```

| 信号状态 | CAN_H | CAN_L | 差分电压 | 逻辑值 |
|---------|-------|-------|---------|--------|
| **显性 (Dominant)** | 3.5V | 1.5V | 2V | 0 |
| **隐性 (Recessive)** | 2.5V | 2.5V | 0V | 1 |

## CAN帧格式

### 标准帧（11位ID）

```mermaid
graph LR
    subgraph "CAN标准帧格式"
        SOF["SOF<br/>1位"] --> ID["标识符<br/>11位"] --> RTR["RTR<br/>1位"] --> IDE["IDE<br/>1位"] --> r0["r0<br/>1位"] --> DLC["DLC<br/>4位"] --> DATA["数据<br/>0-8字节"] --> CRC["CRC<br/>15位"] --> ACK["ACK<br/>2位"] --> EOF2["EOF<br/>7位"] --> IFS["IFS<br/>3位"]
    end
```

### 扩展帧（29位ID）

```mermaid
graph LR
    subgraph "CAN扩展帧格式"
        SOF2["SOF<br/>1位"] --> BASE_ID["基本ID<br/>11位"] --> SRR["SRR<br/>1位"] --> IDE2["IDE<br/>1位"] --> EXT_ID["扩展ID<br/>18位"] --> RTR2["RTR<br/>1位"] --> r1["r1<br/>1位"] --> r0_2["r0<br/>1位"] --> DLC2["DLC<br/>4位"] --> DATA2["数据<br/>0-8字节"] --> CRC2["CRC<br/>15位"] --> ACK2["ACK<br/>2位"] --> EOF3["EOF<br/>7位"]
    end
```

### 帧类型

| 帧类型 | 用途 | 特点 |
|--------|------|------|
| **数据帧** | 传输数据 | 包含0-8字节数据 |
| **远程帧** | 请求数据 | 无数据字段，DLC指定请求长度 |
| **错误帧** | 报告错误 | 由检测到错误的节点发送 |
| **过载帧** | 请求延迟 | 请求两个数据帧之间的延迟 |

## 仲裁机制：CSMA/CD+AMP

CAN使用载波侦听多路访问/碰撞检测 + 优先级仲裁（CSMA/CD+AMP）。

```mermaid
sequenceDiagram
    participant N1 as 节点1 (ID=0x100)
    participant N2 as 节点2 (ID=0x200)
    participant BUS as CAN总线

    Note over N1,N2: 同时开始发送
    N1->>BUS: SOF + ID bit 0 (显性)
    N2->>BUS: SOF + ID bit 0 (隐性)
    BUS->>N2: 总线为显性，N2丢失仲裁
    Note over N2: N2退出，转为接收
    N1->>BUS: 继续发送剩余位
    BUS->>N1: 发送完成
```

### 仲裁规则

1. 所有节点同时开始发送
2. 发送节点同时监测总线电平
3. 发送隐性位但检测到显性位 → 丢失仲裁，退出发送
4. ID值越小，优先级越高（显性0优先于隐性1）
5. 仲裁失败的节点自动重试

```c
/* 仲裁示例 */
节点1 ID = 0x100 = 000 0001 0000
节点2 ID = 0x200 = 000 0010 0000

位比较:
位0-2: 都是0，继续
位3:  节点1=0(显性)，节点2=0(显性)，继续
位4:  节点1=0(显性)，节点2=1(隐性)
      → 节点2丢失仲裁，节点1继续发送
```

## CAN FD（Flexible Data-rate）

CAN FD是CAN协议的扩展，支持更高的数据速率和更大的数据场。

| 特性 | 经典CAN | CAN FD |
|------|---------|--------|
| **最大数据长度** | 8字节 | 64字节 |
| **最大比特率** | 1 Mbps | 8 Mbps |
| **数据场比特率** | 与仲裁段相同 | 可独立配置 |
| **CRC** | 15位 | 17/21位 |
| **协议兼容** | - | 向后兼容经典CAN |

```mermaid
graph LR
    subgraph "CAN FD帧结构"
        SOF_FD["SOF"] --> ID_FD["ID"] --> FDF["FDF<br/>标志"] --> BRS["BRS<br/>速率切换"] --> ESI["ESI<br/>错误状态"] --> DLC_FD["DLC"] --> DATA_FD["数据<br/>0-64字节"] --> CRC_FD["CRC<br/>17/21位"] --> ACK_FD["ACK"] --> EOF_FD["EOF"]
    end
```

## DroneCAN（UAVCAN）

DroneCAN（原名UAVCAN）是专为无人机和机器人设计的CAN总线高层协议。

```mermaid
graph TB
    subgraph "DroneCAN协议栈"
        APP_UAV["应用层<br/>传感器/执行器/状态"]
        UAVCAN["DroneCAN协议层<br/>消息编解码/DSDL"]
        CAN_IF["CAN接口层<br/>SocketCAN/驱动"]
        CAN_HW["CAN硬件<br/>CAN控制器"]

        APP_UAV --> UAVCAN
        UAVCAN --> CAN_IF
        CAN_IF --> CAN_HW
    end
```

### DroneCAN特点

| 特性 | 说明 |
|------|------|
| **消息类型** | 发布-订阅模式 |
| **服务类型** | 请求-响应模式 |
| **节点发现** | 自动节点发现和枚举 |
| **固件更新** | 支持CAN总线OTA |
| **数据类型** | DSDL（数据结构描述语言） |

### 常见DroneCAN消息

```c
/* DroneCAN消息ID定义 */
#define UAVCAN_EQUIPMENT_ESC_STATUS          1034
#define UAVCAN_EQUIPMENT_GNSS_FIX            1063
#define UAVCAN_EQUIPMENT_IMU_MAGNETIC        1067
#define UAVCAN_EQUIPMENT_AIR_DATA            1027
#define UAVCAN_PROTOCOL_NODESTATUS           341

/* ESC状态消息结构 */
typedef struct {
    uint32_t error_count;
    float voltage;          /* 电压 (V) */
    float current;          /* 电流 (A) */
    float temperature;      /* 温度 (K) */
    float rpm;              /* 转速 (RPM) */
    uint8_t power_rating_pct; /* 功率百分比 */
} esc_status_t;
```

## Linux CAN子系统

### SocketCAN

Linux内核提供了SocketCAN接口，将CAN设备作为网络设备管理。

```c
/* SocketCAN编程 */
#include <linux/can.h>
#include <linux/can/raw.h>
#include <sys/socket.h>
#include <net/if.h>

/* 创建CAN socket */
int s = socket(PF_CAN, SOCK_RAW, CAN_RAW);

/* 绑定到CAN接口 */
struct sockaddr_can addr;
struct ifreq ifr;

strcpy(ifr.ifr_name, "can0");
ioctl(s, SIOCGIFINDEX, &ifr);

addr.can_family = AF_CAN;
addr.can_ifindex = ifr.ifr_ifindex;
bind(s, (struct sockaddr *)&addr, sizeof(addr));

/* 发送CAN帧 */
struct can_frame frame;
frame.can_id = 0x123;
frame.can_dlc = 8;
memcpy(frame.data, "\x01\x02\x03\x04\x05\x06\x07\x08", 8);
write(s, &frame, sizeof(frame));

/* 接收CAN帧 */
read(s, &frame, sizeof(frame));
printf("ID: 0x%X, DLC: %d, Data: ", frame.can_id, frame.can_dlc);
```

### CAN设备配置

```bash
# 配置CAN接口
ip link set can0 type can bitrate 500000
ip link set can0 up

# 发送CAN消息
cansend can0 123#0102030405060708

# 接收CAN消息
candump can0

# CAN FD配置
ip link set can0 type can bitrate 500000 dbitrate 2000000 fd on
```

## CAN驱动框架

```c
/* 简化的CAN驱动框架 */
#include <linux/can/dev.h>
#include <linux/can/error.h>

static int my_can_open(struct net_device *dev)
{
    struct my_can_priv *priv = netdev_priv(dev);

    /* 配置CAN控制器 */
    my_can_hw_init(priv);

    /* 启动CAN控制器 */
    my_can_start(priv);

    netif_start_queue(dev);
    return 0;
}

static netdev_tx_t my_can_start_xmit(struct sk_buff *skb,
                                      struct net_device *dev)
{
    struct my_can_priv *priv = netdev_priv(dev);
    struct can_frame *cf = (struct can_frame *)skb->data;

    /* 将CAN帧写入发送邮箱 */
    my_can_write_frame(priv, cf);

    netif_stop_queue(dev);
    return NETDEV_TX_OK;
}

/* 接收中断处理 */
static irqreturn_t my_can_rx_irq(int irq, void *dev_id)
{
    struct my_can_priv *priv = dev_id;
    struct sk_buff *skb;
    struct can_frame *cf;

    skb = alloc_can_skb(priv->dev, &cf);
    if (!skb)
        return IRQ_HANDLED;

    /* 从硬件读取CAN帧 */
    my_can_read_frame(priv, cf);

    netif_rx(skb);
    return IRQ_HANDLED;
}
```

## 无人机CAN总线应用

```mermaid
graph TB
    subgraph "无人机CAN总线架构"
        FC_CAN["飞控CAN节点<br/>ID: 1"]
        ESC1["电调1<br/>ID: 10-13"]
        ESC2["电调2<br/>ID: 10-13"]
        BAT["电池管理<br/>ID: 20"]
        GPS2["GPS模块<br/>ID: 30"]
        MAG2["磁力计<br/>ID: 40"]

        FC_CAN <-->|"CAN总线"| ESC1
        FC_CAN <-->|"CAN总线"| ESC2
        FC_CAN <-->|"CAN总线"| BAT
        FC_CAN <-->|"CAN总线"| GPS2
        FC_CAN <-->|"CAN总线"| MAG2
    end
```

## 关键资源

- [CAN协议规范](https://www.can-cia.org/can-knowledge/)
- [SocketCAN文档](https://www.kernel.org/doc/html/latest/networking/can.html)
- [DroneCAN项目](https://dronecan.github.io/)
- [libcanard](https://github.com/UAVCAN/libcanard) - 轻量级DroneCAN库

## 延伸阅读

- [UART深度解析](./01-UART深度解析.md) - 另一种串行协议
- [以太网与LWIP](./03-以太网与LWIP.md) - 网络通信
- [MQTT与物联网协议](./04-MQTT与物联网协议.md) - 高层通信协议

## 思考题

1. CAN总线的仲裁机制如何保证高优先级消息的实时性？如果总线负载过高会怎样？
2. CAN FD相比经典CAN有哪些改进？为什么无人机系统需要CAN FD？
3. 解释DroneCAN的发布-订阅模型与传统CAN的ID过滤方式有什么区别。

<details>
<summary>参考答案</summary>

1. CAN仲裁基于"线与"机制：显性位(0)覆盖隐性位(1)。高优先级（小ID）的节点在仲裁阶段胜出，低优先级节点检测到仲裁失败后自动退出并重试。这保证了高优先级消息的确定性延迟。但如果总线负载过高（>70%），低优先级消息可能长时间无法发送，导致延迟增大甚至超时。需要合理分配消息优先级和总线带宽。

2. CAN FD改进：(1)数据场最大64字节（vs 8字节），减少帧数量；(2)数据段可达8Mbps，提高吞吐量；(3)改进的CRC算法提高可靠性。无人机需要CAN FD的原因：(1)ESC状态数据量大（电流、电压、温度、转速）；(2)需要高频率更新（>100Hz）；(3)多传感器融合需要高带宽。

3. 传统CAN通过硬件ID过滤器选择性接收消息，需要预先配置过滤规则。DroneCAN在应用层实现发布-订阅：节点发布特定消息类型，订阅者按消息类型（而非ID）接收。这使得节点可以动态加入/退出网络，支持自动节点发现，更适合复杂的无人机系统架构。

</details>
