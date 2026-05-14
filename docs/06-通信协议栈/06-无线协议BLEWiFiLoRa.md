# 无线协议：BLE、WiFi、LoRa

> 预计阅读：22 分钟 | 前置知识：通信协议基础、嵌入式系统概念

---

## 无线协议概览

```mermaid
graph LR
    subgraph "无线协议对比"
        BLE["BLE<br/>低功耗蓝牙"]
        WIFI["WiFi<br/>无线局域网"]
        LORA["LoRa<br/>远距离低功耗"]
        ZIGBEE["Zigbee<br/>网状网络"]

        BLE -->|"距离: ~100m<br/>速率: 1-2Mbps"| WIFI
        WIFI -->|"距离: ~100m<br/>速率: 150Mbps+"| LORA
        LORA -->|"距离: 15km+<br/>速率: 0.3-50kbps"| ZIGBEE
    end
```

## BLE（低功耗蓝牙）

### BLE协议栈

```mermaid
graph TB
    subgraph "BLE协议栈"
        APP_BLE["应用层<br/>Application"]
        GATT["GATT层<br/>通用属性配置"]
        ATT["ATT层<br/>属性协议"]
        SMP["SMP层<br/>安全管理"]
        GAP2["GAP层<br/>通用访问配置"]
        L2CAP["L2CAP<br/>逻辑链路控制"]
        HCI["HCI<br/>主机控制器接口"]
        LL["链路层<br/>Link Layer"]
        PHY_BLE["物理层<br/>2.4GHz"]

        APP_BLE --> GATT
        GATT --> ATT
        GATT --> SMP
        GAP2 --> L2CAP
        L2CAP --> HCI
        HCI --> LL
        LL --> PHY_BLE
    end
```

### GAP与GATT

| 概念 | 全称 | 功能 |
|------|------|------|
| **GAP** | Generic Access Profile | 定义设备角色、发现、连接 |
| **GATT** | Generic Attribute Profile | 定义数据组织和交换方式 |

### BLE设备角色

```mermaid
graph LR
    subgraph "BLE GAP角色"
        CENTRAL["Central<br/>中心设备<br/>扫描/发起连接"]
        PERIPHERAL["Peripheral<br/>外围设备<br/>广播/接受连接"]
        OBSERVER["Observer<br/>观察者<br/>只扫描"]
        BROADCASTER["Broadcaster<br/>广播者<br/>只广播"]
    end

    CENTRAL <-->|"连接"| PERIPHERAL
    OBSERVER -.->|"扫描"| BROADCASTER
```

### GATT数据模型

```c
/* GATT数据组织 */
/* Service（服务） → Characteristic（特征） → Value（值） */

/* 示例：心率服务 */
Heart Rate Service (0x180D)
├── Heart Rate Measurement (0x2A37)  ← Notify
│   └── Value: [Flags, Heart Rate, RR-Interval]
├── Body Sensor Location (0x2A38)    ← Read
│   └── Value: Chest
└── Heart Rate Control Point (0x2A39) ← Write
    └── Value: Reset Energy Expended
```

### BLE广播

```c
/* BLE广播数据格式 */
static uint8_t adv_data[] = {
    /* Flags */
    0x02, 0x01, 0x06,

    /* Complete Local Name */
    0x0A, 0x09, 'D', 'r', 'o', 'n', 'e', '_', 'B', 'L', 'E',

    /* Manufacturer Specific Data */
    0x05, 0xFF, 0x01, 0x02, 0x03, 0x04,
};
```

## WiFi（802.11）

### WiFi标准对比

| 标准 | 频段 | 最大速率 | 特点 |
|------|------|---------|------|
| 802.11b | 2.4GHz | 11Mbps | 最早标准 |
| 802.11g | 2.4GHz | 54Mbps | OFDM调制 |
| 802.11n (WiFi 4) | 2.4/5GHz | 600Mbps | MIMO |
| 802.11ac (WiFi 5) | 5GHz | 6.9Gbps | MU-MIMO |
| 802.11ax (WiFi 6) | 2.4/5GHz | 9.6Gbps | OFDMA |

### STA与AP模式

```mermaid
graph TB
    subgraph "WiFi工作模式"
        STA["STA模式<br/>Station<br/>连接到路由器"]
        AP["AP模式<br/>Access Point<br/>创建热点"]
        STA_AP["STA+AP模式<br/>同时连接和创建热点"]
    end

        ROUTER["WiFi路由器"] <--> STA
        AP <--> PHONE["手机/电脑"]
```

### ESP32 WiFi示例

```c
/* ESP32 WiFi STA模式 */
#include <wifi_provisioning/manager.h>
#include <esp_wifi.h>

/* WiFi事件处理 */
static void wifi_event_handler(void *arg, esp_event_base_t base,
                                int32_t event_id, void *event_data)
{
    if (event_id == WIFI_EVENT_STA_START) {
        esp_wifi_connect();
    } else if (event_id == WIFI_EVENT_STA_DISCONNECTED) {
        esp_wifi_connect();  /* 自动重连 */
    } else if (event_id == IP_EVENT_STA_GOT_IP) {
        ip_event_got_ip_t *event = (ip_event_got_ip_t *)event_data;
        ESP_LOGI(TAG, "Got IP: " IPSTR, IP2STR(&event->ip_info.ip));
    }
}

void wifi_init_sta(void)
{
    /* 初始化网络接口 */
    esp_netif_init();
    esp_event_loop_create_default();
    esp_netif_create_default_wifi_sta();

    /* WiFi配置 */
    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    esp_wifi_init(&cfg);

    /* 注册事件处理 */
    esp_event_handler_register(WIFI_EVENT, ESP_EVENT_ANY_ID,
                                wifi_event_handler, NULL);
    esp_event_handler_register(IP_EVENT, IP_EVENT_STA_GOT_IP,
                                wifi_event_handler, NULL);

    /* 连接配置 */
    wifi_config_t wifi_config = {
        .sta = {
            .ssid = "MyNetwork",
            .password = "MyPassword",
            .threshold.authmode = WIFI_AUTH_WPA2_PSK,
        },
    };

    esp_wifi_set_mode(WIFI_MODE_STA);
    esp_wifi_set_config(WIFI_IF_STA, &wifi_config);
    esp_wifi_start();
}
```

### WiFi AP模式

```c
/* ESP32 WiFi AP模式 */
void wifi_init_softap(void)
{
    esp_netif_create_default_wifi_ap();

    wifi_config_t wifi_config = {
        .ap = {
            .ssid = "Drone_AP",
            .ssid_len = strlen("Drone_AP"),
            .channel = 1,
            .password = "drone123",
            .max_connection = 4,
            .authmode = WIFI_AUTH_WPA2_PSK,
        },
    };

    esp_wifi_set_mode(WIFI_MODE_AP);
    esp_wifi_set_config(WIFI_IF_AP, &wifi_config);
    esp_wifi_start();
}
```

## LoRa

### LoRa调制原理

LoRa使用啁啾扩频（Chirp Spread Spectrum, CSS）调制技术。

```mermaid
graph LR
    subgraph "LoRa啁啾信号"
        CHIRP_UP["上啁啾<br/>频率递增"] --> CHIRP_DOWN["下啁啾<br/>频率递减"]
    end
```

### LoRa参数配置

| 参数 | 范围 | 说明 |
|------|------|------|
| **Spreading Factor (SF)** | 7-12 | 扩频因子，越大距离越远 |
| **Bandwidth (BW)** | 125/250/500kHz | 带宽 |
| **Coding Rate (CR)** | 4/5 - 4/8 | 编码率，纠错能力 |
| **TX Power** | 2-20dBm | 发射功率 |

### LoRa vs 其他协议

| 特性 | BLE | WiFi | LoRa | Zigbee |
|------|-----|------|------|--------|
| **距离** | ~100m | ~100m | 15km+ | ~100m |
| **数据速率** | 1-2Mbps | 150Mbps+ | 0.3-50kbps | 250kbps |
| **功耗** | 极低 | 高 | 极低 | 低 |
| **频段** | 2.4GHz | 2.4/5GHz | Sub-GHz | 2.4GHz |
| **拓扑** | 点对点/星型 | 星型 | 星型 | 网状 |
| **适用场景** | 可穿戴 | 视频/大文件 | 远程遥测 | 智能家居 |

## 无人机无线通信架构

```mermaid
graph TB
    subgraph "无人机无线通信架构"
        DRONE2["无人机"]
        RC["遥控器<br/>2.4GHz专用协议"]
        LORA_LINK["LoRa数传<br/>915MHz"]
        WIFI_LINK["WiFi图传<br/>5.8GHz"]
        GCS2["地面站"]
        MISSION_PC["任务规划PC"]

        RC -->|"控制指令<br/>低延迟"| DRONE2
        DRONE2 -->|"遥测数据<br/>远距离"| LORA_LINK
        DRONE2 -->|"视频流<br/>高带宽"| WIFI_LINK
        LORA_LINK --> GCS2
        WIFI_LINK --> GCS2
        GCS2 --> MISSION_PC
    end
```

### 通信链路选择

| 链路 | 协议 | 距离 | 带宽 | 延迟 | 用途 |
|------|------|------|------|------|------|
| **遥控** | 2.4GHz FHSS | 1-10km | 低 | <10ms | 飞行控制 |
| **数传** | LoRa 915MHz | 5-15km | 极低 | 100ms+ | 遥测/命令 |
| **图传** | WiFi 5.8GHz | 1-5km | 高 | 50-200ms | FPV视频 |
| **5G** | 5G NR | 城市覆盖 | 极高 | <20ms | 远程操控 |

### 无人机LoRa遥测

```c
/* LoRa遥测发送 */
#include <SPI.h>
#include <LoRa.h>

typedef struct {
    float latitude;
    float longitude;
    float altitude;
    uint8_t satellites;
    uint8_t battery_pct;
    uint16_t rssi;
} telemetry_packet_t;

void send_telemetry(telemetry_packet_t *telem)
{
    LoRa.beginPacket();
    LoRa.write((uint8_t *)telem, sizeof(telemetry_packet_t));
    LoRa.endPacket();
}

void receive_command(void)
{
    int packetSize = LoRa.parsePacket();
    if (packetSize) {
        uint8_t buf[64];
        int len = LoRa.readBytes(buf, sizeof(buf));
        process_command(buf, len);
    }
}
```

## 无人机WiFi应用

```c
/* ESP32 WiFi图传 + MAVLink */
#include <WiFi.h>
#include <WiFiUdp.h>

WiFiUDP udp;

void setup() {
    WiFi.begin("Drone_AP", "drone123");
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
    }

    udp.begin(14550);  /* MAVLink默认端口 */
}

void loop() {
    /* 接收MAVLink命令 */
    int packetSize = udp.parsePacket();
    if (packetSize) {
        uint8_t buf[512];
        udp.read(buf, sizeof(buf));
        process_mavlink(buf, packetSize);
    }

    /* 发送遥测数据 */
    send_heartbeat();
    send_gps_position();
    send_attitude();

    delay(100);
}
```

## 无线协议选型指南

```mermaid
graph TD
    START["选择无线协议"] --> Q1{"需要传输视频?"}
    Q1 -->|是| WIFI2["选择WiFi"]
    Q1 -->|否| Q2{"距离 > 1km?"}
    Q2 -->|是| LORA2["选择LoRa"]
    Q2 -->|否| Q3{"功耗敏感?"}
    Q3 -->|是| BLE2["选择BLE"]
    Q3 -->|否| Q4{"需要网状网络?"}
    Q4 -->|是| ZIGBEE2["选择Zigbee"]
    Q4 -->|否| WIFI2

    style WIFI2 fill:#4CAF50,color:#fff
    style LORA2 fill:#2196F3,color:#fff
    style BLE2 fill:#FF9800,color:#fff
    style ZIGBEE2 fill:#9C27B0,color:#fff
```

## 关键资源

- [ESP-IDF WiFi文档](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/esp_wifi.html)
- [Nordic BLE SDK](https://www.nordicsemi.com/Products/Development-software/nRF-Connect-SDK)
- [LoRa Alliance](https://lora-alliance.org/)
- [Semtech LoRa](https://www.semtech.com/lora)

## 延伸阅读

- [MQTT与物联网协议](./04-MQTT与物联网协议.md) - 应用层协议
- [以太网与LWIP](./03-以太网与LWIP.md) - 有线网络
- [CAN总线与汽车电子](./02-CAN总线与汽车电子.md) - 总线通信

## 思考题

1. BLE的广播（Advertising）和连接（Connected）模式有什么区别？在无人机中各有什么应用？
2. 为什么无人机遥控链路通常使用2.4GHz FHSS而不是WiFi或LoRa？
3. 如果要设计一个农业植保无人机的远程监控系统，如何选择通信方案？

<details>
<summary>参考答案</summary>

1. 广播模式：设备周期性发送广播包，任何设备可扫描接收，无需建立连接。适合信标、简单数据发布。连接模式：建立点对点连接，支持可靠数据传输、加密、QoS。无人机应用：广播模式用于无人机信标（位置广播）、遥测数据发布；连接模式用于参数配置、固件更新、可靠控制。

2. 2.4GHz FHSS的优势：(1)跳频扩频抗干扰强；(2)专用协议延迟极低（<10ms）；(3)不受WiFi干扰；(4)可靠性经过航模行业验证。WiFi延迟较高（50-200ms），不适合实时控制。LoRa带宽太低，无法传输控制指令的高频率数据。遥控链路对可靠性要求最高，需要专用协议。

3. 农业植保方案：(1)遥控链路：2.4GHz专用协议（控制）；(2)数传链路：LoRa 915MHz（远距离遥测，覆盖农田）；(3)图传：WiFi 5.8GHz或4G/5G（实时视频监控）；(4)地面站：LoRa接收遥测 + 4G上传云端；(5)MQTT over 4G：数据上报到云平台，支持远程监控。LoRa负责农田范围的低速遥测，4G负责广域数据回传。

</details>
