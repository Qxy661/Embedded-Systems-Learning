# MQTT与物联网协议

> 预计阅读：18 分钟 | 前置知识：TCP/IP基础、嵌入式网络编程

---

## MQTT协议概述

MQTT（Message Queuing Telemetry Transport）是轻量级的发布/订阅消息传输协议，专为低带宽、高延迟或不可靠的网络环境设计。

```mermaid
graph TB
    subgraph "MQTT架构"
        PUB1["发布者1<br/>传感器节点"]
        PUB2["发布者2<br/>飞控设备"]
        SUB1["订阅者1<br/>地面站"]
        SUB2["订阅者2<br/>移动APP"]
        BROKER["MQTT Broker<br/>消息代理"]

        PUB1 -->|"发布消息"| BROKER
        PUB2 -->|"发布消息"| BROKER
        BROKER -->|"推送消息"| SUB1
        BROKER -->|"推送消息"| SUB2
    end
```

## 发布/订阅模型

```mermaid
sequenceDiagram
    participant P as 发布者
    participant B as Broker
    participant S as 订阅者

    S->>B: SUBSCRIBE: sensor/temp
    P->>B: PUBLISH: sensor/temp, "25.5"
    B->>S: PUBLISH: sensor/temp, "25.5"
```

### 核心概念

| 概念 | 说明 |
|------|------|
| **Topic** | 消息主题，如`sensors/temperature` |
| **Publish** | 发布消息到指定主题 |
| **Subscribe** | 订阅主题以接收消息 |
| **Broker** | 消息代理，负责路由消息 |
| **QoS** | 服务质量等级 |
| **Retain** | 保留消息，新订阅者立即收到 |
| **Will** | 遗嘱消息，客户端异常断开时发送 |
| **Client ID** | 客户端唯一标识 |

## QoS服务质量等级

```mermaid
graph LR
    subgraph "QoS等级"
        QOS0["QoS 0<br/>最多一次<br/>Fire and Forget"]
        QOS1["QoS 1<br/>至少一次<br/>Acknowledged"]
        QOS2["QoS 2<br/>恰好一次<br/>Exactly Once"]

        QOS0 -->|"简单快速"| QOS1
        QOS1 -->|"可靠但可能重复"| QOS2
    end
```

| QoS | 保证 | 交互次数 | 适用场景 |
|-----|------|---------|---------|
| **0** | 最多一次 | 1次 | 遥测数据、温度读数 |
| **1** | 至少一次 | 2次（PUBACK） | 控制命令、状态更新 |
| **2** | 恰好一次 | 4次（完整握手） | 计费、关键指令 |

### QoS交互流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant B as Broker

    Note over C,B: QoS 0
    C->>B: PUBLISH (QoS 0)

    Note over C,B: QoS 1
    C->>B: PUBLISH (QoS 1)
    B->>C: PUBACK

    Note over C,B: QoS 2
    C->>B: PUBLISH (QoS 2)
    B->>C: PUBREC
    C->>B: PUBREL
    B->>C: PUBCOMP
```

## MQTT报文格式

```mermaid
graph LR
    subgraph "MQTT固定报头"
        TYPE["报文类型<br/>4位"] --> FLAGS["标志<br/>4位"] --> REMAIN["剩余长度<br/>1-4字节"]
    end
```

### 报文类型

| 类型 | 值 | 方向 | 说明 |
|------|-----|------|------|
| CONNECT | 1 | C->S | 连接请求 |
| CONNACK | 2 | S->C | 连接确认 |
| PUBLISH | 3 | 双向 | 发布消息 |
| PUBACK | 4 | 双向 | QoS 1确认 |
| PUBREC | 5 | 双向 | QoS 2第一步 |
| PUBREL | 6 | 双向 | QoS 2第二步 |
| PUBCOMP | 7 | 双向 | QoS 2完成 |
| SUBSCRIBE | 8 | C->S | 订阅请求 |
| SUBACK | 9 | S->C | 订阅确认 |
| UNSUBSCRIBE | 10 | C->S | 取消订阅 |
| UNSUBACK | 11 | S->C | 取消确认 |
| PINGREQ | 12 | C->S | 心跳请求 |
| PINGRESP | 13 | S->C | 心跳响应 |
| DISCONNECT | 14 | C->S | 断开连接 |

## MQTT vs CoAP vs HTTP

| 特性 | MQTT | CoAP | HTTP |
|------|------|------|------|
| **传输层** | TCP | UDP | TCP |
| **模式** | 发布/订阅 | 请求/响应 | 请求/响应 |
| **消息大小** | 2字节头部 | 4字节头部 | 较大 |
| **QoS** | 3级 | CON/NON | 无 |
| **双向通信** | 原生支持 | 需要observe | 轮询 |
| **适用场景** | 物联网遥测 | 受限设备 | Web服务 |
| **安全** | TLS | DTLS | TLS |
| **复杂度** | 低 | 低 | 高 |

## ESP32 MQTT客户端示例

```c
/* ESP32 MQTT客户端 - 使用ESP-IDF */
#include <mqtt_client.h>
#include <esp_log.h>

static const char *TAG = "MQTT";

/* MQTT事件处理 */
static void mqtt_event_handler(void *handler_args, esp_event_base_t base,
                                int32_t event_id, void *event_data)
{
    esp_mqtt_event_handle_t event = event_data;

    switch (event->event_id) {
    case MQTT_EVENT_CONNECTED:
        ESP_LOGI(TAG, "MQTT Connected");
        /* 订阅主题 */
        esp_mqtt_client_subscribe(event->client, "drone/commands", 1);
        esp_mqtt_client_subscribe(event->client, "drone/config", 0);
        break;

    case MQTT_EVENT_DATA:
        ESP_LOGI(TAG, "Topic: %.*s, Data: %.*s",
                 event->topic_len, event->topic,
                 event->data_len, event->data);

        /* 处理命令 */
        if (strncmp(event->topic, "drone/commands", event->topic_len) == 0) {
            handle_command(event->data, event->data_len);
        }
        break;

    case MQTT_EVENT_DISCONNECTED:
        ESP_LOGW(TAG, "MQTT Disconnected");
        break;

    case MQTT_EVENT_ERROR:
        ESP_LOGE(TAG, "MQTT Error");
        break;

    default:
        break;
    }
}

/* 发布传感器数据 */
void publish_sensor_data(float temperature, float humidity,
                          float pressure, float altitude)
{
    char payload[256];
    snprintf(payload, sizeof(payload),
             "{\"temp\":%.1f,\"hum\":%.1f,\"pres\":%.1f,\"alt\":%.1f}",
             temperature, humidity, pressure, altitude);

    esp_mqtt_client_publish(client, "drone/sensors", payload, 0, 1, 0);
}

/* 初始化MQTT */
void mqtt_init(void)
{
    esp_mqtt_client_config_t mqtt_cfg = {
        .broker.address.uri = "mqtt://broker.example.com:1883",
        .credentials.username = "drone01",
        .credentials.authentication.password = "secret",
        .session.keepalive = 60,
        .session.last_will = {
            .topic = "drone/status",
            .msg = "offline",
            .msg_len = 7,
            .qos = 1,
            .retain = 1,
        },
    };

    esp_mqtt_client_handle_t client = esp_mqtt_client_init(&mqtt_cfg);
    esp_mqtt_client_register_event(client, ESP_EVENT_ANY_ID,
                                    mqtt_event_handler, NULL);
    esp_mqtt_client_start(client);
}
```

## 云端MQTT平台

### 阿里云IoT

```c
/* 阿里云IoT MQTT连接 */
#define ALIYUN_PRODUCT_KEY    "your_product_key"
#define ALIYUN_DEVICE_NAME    "your_device_name"
#define ALIYUN_DEVICE_SECRET  "your_device_secret"

/* 阿里云MQTT Topic格式 */
/* /productKey/deviceName/user/data */
/* /sys/productKey/deviceName/thing/event/property/post */

/* 发布属性上报 */
void aliyun_report_property(float temperature)
{
    char topic[128];
    char payload[256];

    snprintf(topic, sizeof(topic),
             "/sys/%s/%s/thing/event/property/post",
             ALIYUN_PRODUCT_KEY, ALIYUN_DEVICE_NAME);

    snprintf(payload, sizeof(payload),
             "{\"params\":{\"Temperature\":%.1f}}", temperature);

    esp_mqtt_client_publish(client, topic, payload, 0, 1, 0);
}
```

### AWS IoT

```c
/* AWS IoT MQTT连接 */
/* 使用X.509证书认证 */
aws_iot_mqtt_client_config_t config = {
    .pHostURL = "xxxxxxxxxxxx-ats.iot.us-east-1.amazonaws.com",
    .port = 8883,
    .pRootCALocation = "root_ca.pem",
    .pDeviceCertLocation = "certificate.pem",
    .pDevicePrivateKeyLocation = "private_key.pem",
    .enableAutoReconnect = true,
};
```

## 无人机MQTT应用

```mermaid
graph TB
    subgraph "无人机MQTT通信架构"
        DRONE["无人机设备"]
        BROKER_C["云端Broker<br/>EMQX/Mosquitto"]
        GCS_APP["地面站APP"]
        CLOUD["云平台<br/>数据分析"]

        DRONE -->|"遥测数据<br/>QoS 0"| BROKER_C
        DRONE -->|"告警<br/>QoS 1"| BROKER_C
        BROKER_C -->|"命令<br/>QoS 1"| DRONE
        BROKER_C --> GCS_APP
        BROKER_C --> CLOUD
    end
```

### 无人机MQTT Topic设计

```
drone/
├── {drone_id}/
│   ├── telemetry/
│   │   ├── position      # GPS位置
│   │   ├── attitude      # 姿态数据
│   │   ├── battery       # 电池状态
│   │   └── sensors       # 传感器数据
│   ├── commands/
│   │   ├── takeoff       # 起飞命令
│   │   ├── land          # 降落命令
│   │   ├── goto          # 航点飞行
│   │   └── mission       # 任务控制
│   ├── status/
│   │   ├── online        # 在线状态
│   │   └── mode          # 飞行模式
│   └── config/
│       ├── params        # 参数配置
│       └── firmware      # 固件更新
```

## 关键资源

- [MQTT规范](https://mqtt.org/mqtt-specification/)
- [EMQX Broker](https://www.emqx.io/)
- [Mosquitto](https://mosquitto.org/)
- [MQTT.js](https://github.com/mqttjs/MQTT.js)

## 延伸阅读

- [以太网与LWIP](./03-以太网与LWIP.md) - 网络协议栈基础
- [无线协议BLEWiFiLoRa](./06-无线协议BLEWiFiLoRa.md) - 无线MQTT传输
- [CAN总线与汽车电子](./02-CAN总线与汽车电子.md) - 总线通信

## 思考题

1. MQTT的QoS 1和QoS 2在实际应用中如何选择？对于无人机控制命令应该使用哪个级别？
2. 解释MQTT的Will（遗嘱）消息机制。在无人机系统中如何利用这个特性？
3. 对比MQTT和HTTP在物联网场景中的优缺点。为什么MQTT更适合资源受限的嵌入式设备？

<details>
<summary>参考答案</summary>

1. QoS 1适合大多数控制场景：保证消息到达，可能有重复但应用层可去重。QoS 2适合不允许重复的关键操作（如计费、固件升级触发）。无人机控制命令推荐QoS 1，因为：(1)保证到达；(2)延迟比QoS 2低（2次交互 vs 4次）；(3)重复命令可被应用层过滤。对于飞行模式切换等关键命令，可使用QoS 2。

2. Will消息在客户端异常断开（网络中断、崩溃）时由Broker自动发布。无人机应用：(1)设置Will topic为"drone/status"，payload为"offline"；(2)正常运行时定期发布"online"状态；(3)地面站订阅状态topic，检测到"offline"Will消息后触发告警。这提供了无需轮询的离线检测机制。

3. MQTT优势：头部小（2字节）、持久连接、发布/订阅模式、支持QoS、支持遗嘱消息。HTTP优势：无状态、标准化、Web兼容。MQTT适合：(1)频繁小数据上报；(2)双向通信；(3)低带宽环境。HTTP适合：(1)偶尔的REST API调用；(2)文件上传；(3)与Web系统集成。嵌入式设备MQTT内存占用更小，维护长连接减少握手开销。

</details>
