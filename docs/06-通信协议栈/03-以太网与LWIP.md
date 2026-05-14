# 以太网与LWIP

> 预计阅读：20 分钟 | 前置知识：网络基础、TCP/IP概念、嵌入式C语言

---

## 以太网基础

### MAC与PHY

```mermaid
graph LR
    subgraph "以太网硬件架构"
        MCU_E["MCU/SoC"]
        MAC["MAC控制器<br/>Media Access Control"]
        PHY2["PHY芯片<br/>Physical Layer"]
        MAG["网络变压器<br/>Magnetics"]
        RJ45["RJ45接口"]
        CABLE["网线<br/>双绞线"]

        MCU_E --> MAC
        MAC -->|"MII/RMII"| PHY2
        PHY2 --> MAG
        MAG --> RJ45
        RJ45 --> CABLE
    end
```

| 层级 | 组件 | 功能 |
|------|------|------|
| **MAC** | MCU内部 | 帧封装/解封装、CRC校验、DMA |
| **MII/RMII** | 接口总线 | MAC与PHY之间的通信接口 |
| **PHY** | 外部芯片 | 编解码、时钟恢复、自协商 |
| **Magnetics** | 网络变压器 | 电气隔离、阻抗匹配 |
| **RJ45** | 接插件 | 物理连接 |

### MII与RMII接口

| 特性 | MII | RMII | RGMII |
|------|-----|------|-------|
| **数据线数** | 14 | 6 | 12 |
| **参考时钟** | 25MHz | 50MHz | 125MHz |
| **最大速率** | 100Mbps | 100Mbps | 1Gbps |
| **引脚数** | 18 | 9 | 16 |
| **适用场景** | 百兆以太网 | 引脚受限的百兆 | 千兆以太网 |

## TCP/IP协议栈概览

```mermaid
graph TB
    subgraph "TCP/IP协议栈"
        APP_LAYER["应用层<br/>HTTP/MQTT/DNS/DHCP"]
        TRANS_LAYER["传输层<br/>TCP/UDP"]
        NET_LAYER["网络层<br/>IP/ICMP/ARP"]
        LINK_LAYER["链路层<br/>以太网/WiFi"]

        APP_LAYER --> TRANS_LAYER
        TRANS_LAYER --> NET_LAYER
        NET_LAYER --> LINK_LAYER
    end
```

### 各层功能

| 层级 | 协议 | 功能 | 关键数据结构 |
|------|------|------|-------------|
| **应用层** | HTTP, MQTT, DNS | 应用数据处理 | 消息/请求 |
| **传输层** | TCP, UDP | 端到端通信、可靠性 | 段(Segment) |
| **网络层** | IP, ICMP, ARP | 路由、寻址 | 包(Packet) |
| **链路层** | Ethernet | 帧传输、MAC寻址 | 帧(Frame) |

## LWIP简介

LWIP（Light Weight IP）是专为嵌入式系统设计的轻量级TCP/IP协议栈。

### LWIP特点

| 特性 | 说明 |
|------|------|
| **内存占用** | ~40KB ROM, ~几KB RAM |
| **协议支持** | TCP, UDP, ICMP, IGMP, ARP, DHCP, DNS |
| **API模式** | Raw API, Sequential API, Socket API |
| **操作系统** | 可在裸机或RTOS上运行 |
| **许可证** | BSD许可 |

### LWIP架构

```mermaid
graph TB
    subgraph "LWIP架构"
        APP_LWIP["应用程序"]
        LWIP_CORE["LWIP核心<br/>TCP/IP协议栈"]
        NETIF["网络接口层<br/>netif"]
        DRIVER["以太网驱动<br/>EMAC/ETH"]
        PHY3["PHY硬件"]

        APP_LWIP --> LWIP_CORE
        LWIP_CORE --> NETIF
        NETIF --> DRIVER
        DRIVER --> PHY3
    end
```

### API模式对比

| API | 特点 | 适用场景 | 阻塞 |
|-----|------|---------|------|
| **Raw API** | 回调函数，非阻塞 | 裸机、RTOS | 否 |
| **Sequential API** | 类似BSD socket | RTOS | 是 |
| **Socket API** | 标准socket接口 | Linux/RTOS | 是 |

## Raw API示例

```c
/* LWIP Raw API - TCP客户端 */
#include "lwip/tcp.h"
#include "lwip/ip.h"

static err_t tcp_client_connected(void *arg, struct tcp_pcb *tpcb, err_t err)
{
    if (err != ERR_OK) {
        printf("Connection failed: %d\n", err);
        return err;
    }

    printf("Connected to server\n");

    /* 发送数据 */
    const char *msg = "Hello from LWIP!";
    tcp_write(tpcb, msg, strlen(msg), TCP_WRITE_FLAG_COPY);

    return ERR_OK;
}

static err_t tcp_client_recv(void *arg, struct tcp_pcb *tpcb,
                              struct pbuf *p, err_t err)
{
    if (p == NULL) {
        /* 连接关闭 */
        tcp_close(tpcb);
        return ERR_OK;
    }

    /* 处理接收到的数据 */
    printf("Received: %.*s\n", p->len, (char *)p->payload);

    /* 确认接收 */
    tcp_recved(tpcb, p->len);
    pbuf_free(p);

    return ERR_OK;
}

void tcp_client_init(void)
{
    struct tcp_pcb *pcb;
    ip_addr_t server_ip;

    /* 创建TCP PCB */
    pcb = tcp_new();
    if (!pcb) {
        printf("Failed to create PCB\n");
        return;
    }

    /* 设置回调 */
    tcp_recv(pcb, tcp_client_recv);

    /* 连接服务器 */
    IP4_ADDR(&server_ip, 192, 168, 1, 100);
    tcp_connect(pcb, &server_ip, 8080, tcp_client_connected);
}
```

## TCP服务器示例

```c
/* LWIP Raw API - TCP服务器 */
#include "lwip/tcp.h"

static err_t server_recv(void *arg, struct tcp_pcb *tpcb,
                          struct pbuf *p, err_t err)
{
    if (p == NULL) {
        tcp_close(tpcb);
        return ERR_OK;
    }

    /* 回显数据 */
    tcp_write(tpcb, p->payload, p->len, TCP_WRITE_FLAG_COPY);
    tcp_recved(tpcb, p->len);
    pbuf_free(p);

    return ERR_OK;
}

static err_t server_accept(void *arg, struct tcp_pcb *newpcb, err_t err)
{
    /* 设置新连接的回调 */
    tcp_recv(newpcb, server_recv);
    printf("New client connected\n");

    return ERR_OK;
}

void tcp_server_init(void)
{
    struct tcp_pcb *pcb;

    pcb = tcp_new();
    tcp_bind(pcb, IP_ADDR_ANY, 8080);
    pcb = tcp_listen(pcb);
    tcp_accept(pcb, server_accept);

    printf("TCP server listening on port 8080\n");
}
```

## UDP示例

```c
/* LWIP Raw API - UDP */
#include "lwip/udp.h"

static void udp_recv_callback(void *arg, struct udp_pcb *pcb,
                               struct pbuf *p, const ip_addr_t *addr,
                               u16_t port)
{
    printf("UDP received from %s:%d: %.*s\n",
           ip4addr_ntoa(addr), port, p->len, (char *)p->payload);

    /* 回复 */
    struct pbuf *tx_p = pbuf_alloc(PBUF_TRANSPORT, p->len, PBUF_RAM);
    memcpy(tx_p->payload, p->payload, p->len);
    udp_sendto(pcb, tx_p, addr, port);
    pbuf_free(tx_p);
    pbuf_free(p);
}

void udp_echo_init(void)
{
    struct udp_pcb *pcb;

    pcb = udp_new();
    udp_bind(pcb, IP_ADDR_ANY, 7);
    udp_recv(pcb, udp_recv_callback, NULL);

    printf("UDP echo server on port 7\n");
}
```

## LWIP移植到STM32

### 移植步骤

```mermaid
graph TD
    A["1. 配置lwipopts.h<br/>内存/协议选项"] --> B["2. 实现以太网驱动<br/>EMAC初始化/收发"]
    B --> C["3. 实现sys_arch.c<br/>RTOS信号量/邮箱"]
    C --> D["4. 初始化netif<br/>IP/MAC配置"]
    D --> E["5. 创建协议栈线程<br/>tcpip_thread"]
    E --> F["6. 测试ping/telnet"]
```

### lwipopts.h配置

```c
/* lwipopts.h - LWIP配置 */
#ifndef LWIPOPTS_H
#define LWIPOPTS_H

/* 内存配置 */
#define MEM_ALIGNMENT           4
#define MEM_SIZE                (16 * 1024)   /* 16KB堆内存 */
#define MEMP_NUM_PBUF           16
#define MEMP_NUM_TCP_PCB        10
#define MEMP_NUM_TCP_SEG        16

/* TCP配置 */
#define LWIP_TCP                1
#define TCP_TTL                 255
#define TCP_QUEUE_OOSEQ         0
#define TCP_MSS                 1460
#define TCP_SND_BUF             (4 * TCP_MSS)
#define TCP_SND_QUEUELEN        (2 * TCP_SND_BUF / TCP_MSS)

/* UDP配置 */
#define LWIP_UDP                1
#define UDP_TTL                 255

/* DHCP配置 */
#define LWIP_DHCP               1

/* DNS配置 */
#define LWIP_DNS                1

/* 回调模式（无操作系统） */
#define NO_SYS                  1
#define LWIP_NETCONN            0
#define LWIP_SOCKET             0

/* 调试 */
#define LWIP_DEBUG              1
#define TCP_DEBUG               LWIP_DBG_ON
#define ETHARP_DEBUG            LWIP_DBG_ON

#endif /* LWIPOPTS_H */
```

### 以太网驱动初始化

```c
/* STM32以太网驱动初始化 */
#include "lwip/netif.h"
#include "lwip/ip_addr.h"
#include "netif/etharp.h"

static struct netif gnetif;

/* 网络接口初始化 */
static err_t ethernetif_init(struct netif *netif)
{
    netif->output = etharp_output;
    netif->linkoutput = low_level_output;

    /* 初始化MAC地址 */
    netif->hwaddr_len = ETHARP_HWADDR_LEN;
    netif->hwaddr[0] = 0x00;
    netif->hwaddr[1] = 0x11;
    netif->hwaddr[2] = 0x22;
    netif->hwaddr[3] = 0x33;
    netif->hwaddr[4] = 0x44;
    netif->hwaddr[5] = 0x55;

    netif->mtu = 1500;
    netif->flags = NETIF_FLAG_BROADCAST | NETIF_FLAG_ETHARP;

    /* 初始化以太网硬件 */
    ETH_Init();

    return ERR_OK;
}

/* 主循环中的轮询处理 */
void lwip_periodic_handle(void)
{
    /* ARP定时处理 */
    etharp_tmr();

    /* TCP定时处理 */
    tcp_tmr();

    /* 检查接收数据包 */
    if (ETH_CheckFrameReceived()) {
        ethernetif_input(&gnetif);
    }
}

int main(void)
{
    ip_addr_t ipaddr, netmask, gw;

    /* 初始化LWIP */
    lwip_init();

    /* 配置IP地址 */
    IP4_ADDR(&ipaddr, 192, 168, 1, 100);
    IP4_ADDR(&netmask, 255, 255, 255, 0);
    IP4_ADDR(&gw, 192, 168, 1, 1);

    /* 添加网络接口 */
    netif_add(&gnetif, &ipaddr, &netmask, &gw,
              NULL, ethernetif_init, ethernet_input);
    netif_set_default(&gnetif);
    netif_set_up(&gnetif);

    /* 初始化应用 */
    tcp_server_init();

    /* 主循环 */
    while (1) {
        lwip_periodic_handle();
    }
}
```

## 无人机应用

```mermaid
graph TB
    subgraph "无人机以太网应用"
        COMPANION["伴随计算机<br/>Linux"]
        ETH_LINK["以太网<br/>100Mbps"]
        FPV["图传模块<br/>视频流"]
        GCS["地面站<br/>MAVLink/UDP"]
        COMPANION --> ETH_LINK
        ETH_LINK --> FPV
        ETH_LINK --> GCS
    end
```

| 应用 | 协议 | 用途 |
|------|------|------|
| **视频传输** | UDP/RTP | FPV视频流 |
| **MAVLink** | UDP | 飞控通信 |
| **SSH** | TCP | 远程管理 |
| **ROS2** | UDP/TCP | 节点通信 |
| **OTA升级** | TCP/HTTP | 固件更新 |

## 关键资源

- [LWIP官方文档](https://www.nongnu.org/lwip/)
- [LWIP源码](https://git.savannah.nongnu.org/cgit/lwip.git)
- [STM32以太网应用笔记](https://www.st.com/resource/en/application_note/an3966-lwip-tcpip-stack-demonstration-for-stm32f7x7-microcontrollers-stmicroelectronics.pdf)

## 延伸阅读

- [MQTT与物联网协议](./04-MQTT与物联网协议.md) - 应用层协议
- [无线协议BLEWiFiLoRa](./06-无线协议BLEWiFiLoRa.md) - 无线通信
- [以太网驱动](../05-设备驱动开发/03-块设备与网络设备.md) - 网络设备驱动

## 思考题

1. LWIP的Raw API、Sequential API和Socket API各有什么优缺点？在裸机环境下应该选择哪种？
2. 解释LWIP中`netif`结构体的作用。为什么需要`low_level_output`和`low_level_input`函数？
3. 在无人机系统中，为什么视频传输通常使用UDP而不是TCP？

<details>
<summary>参考答案</summary>

1. Raw API：回调函数模式，非阻塞，资源占用最少，适合裸机和实时系统，但代码结构复杂（状态机）。Sequential API：阻塞式，代码结构清晰，需要RTOS支持。Socket API：标准POSIX接口，可移植性好，但资源占用最大。裸机环境选择Raw API。

2. `netif`是LWIP的网络接口抽象，包含IP地址、MAC地址、MTU等配置，以及驱动函数指针。`low_level_output`负责将LWIP的pbuf数据通过以太网MAC发送出去；`low_level_input`负责从MAC读取数据包并封装为pbuf。这两个函数是LWIP与硬件驱动之间的桥梁，移植LWIP时必须实现。

3. UDP适合视频传输的原因：(1)实时性要求高，UDP无重传延迟；(2)视频流可以容忍少量丢包（解码器可插值）；(3)UDP头部开销小（8字节 vs TCP 20字节）；(4)可配合RTP/RTCP实现流控制。TCP的重传机制会导致延迟抖动，不适合实时视频。地面站控制命令则使用可靠的TCP/UDP+确认机制。

</details>
