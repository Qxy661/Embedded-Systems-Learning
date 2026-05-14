# USB协议栈

> 预计阅读：20 分钟 | 前置知识：通信协议基础、嵌入式C语言

---

## USB协议基础

USB（Universal Serial Bus）是通用串行总线标准，支持设备枚举、热插拔和多种传输模式。

```mermaid
graph TB
    subgraph "USB系统架构"
        HOST["USB主机<br/>Host Controller"]
        HUB["USB Hub<br/>(可选)"]
        DEV1["USB设备1<br/>CDC虚拟串口"]
        DEV2["USB设备2<br/>HID鼠标"]
        DEV3["USB设备3<br/>MSC U盘"]

        HOST --> HUB
        HUB --> DEV1
        HUB --> DEV2
        HUB --> DEV3
    end
```

### USB主机与设备

| 角色 | 说明 | 示例 |
|------|------|------|
| **Host** | 发起所有通信，管理总线 | PC、手机、树莓派 |
| **Device** | 响应主机请求 | U盘、鼠标、传感器 |
| **OTG** | 可切换主机/设备角色 | 手机（既可当Host也可当Device） |

## USB描述符

```mermaid
graph TB
    subgraph "USB描述符层次"
        DD["设备描述符<br/>Device Descriptor"]
        CD["配置描述符<br/>Configuration Descriptor"]
        ID["接口描述符<br/>Interface Descriptor"]
        ED["端点描述符<br/>Endpoint Descriptor"]

        DD --> CD
        CD --> ID
        ID --> ED
    end
```

### 描述符结构

```c
/* 设备描述符 */
struct usb_device_descriptor {
    uint8_t  bLength;            /* 描述符长度 */
    uint8_t  bDescriptorType;   /* 描述符类型 */
    uint16_t bcdUSB;             /* USB版本 */
    uint8_t  bDeviceClass;       /* 设备类 */
    uint8_t  bDeviceSubClass;    /* 设备子类 */
    uint8_t  bDeviceProtocol;    /* 设备协议 */
    uint8_t  bMaxPacketSize0;    /* EP0最大包大小 */
    uint16_t idVendor;           /* 厂商ID */
    uint16_t idProduct;          /* 产品ID */
    uint16_t bcdDevice;          /* 设备版本 */
    uint8_t  iManufacturer;      /* 厂商字符串索引 */
    uint8_t  iProduct;           /* 产品字符串索引 */
    uint8_t  iSerialNumber;      /* 序列号字符串索引 */
    uint8_t  bNumConfigurations; /* 配置数量 */
} __attribute__((packed));

/* 端点描述符 */
struct usb_endpoint_descriptor {
    uint8_t  bLength;
    uint8_t  bDescriptorType;
    uint8_t  bEndpointAddress;   /* 端点地址 + 方向 */
    uint8_t  bmAttributes;       /* 传输类型 */
    uint16_t wMaxPacketSize;     /* 最大包大小 */
    uint8_t  bInterval;          /* 轮询间隔 */
} __attribute__((packed));
```

## 传输类型

```mermaid
graph LR
    subgraph "USB传输类型"
        CTRL["控制传输<br/>Control"]
        BULK2["批量传输<br/>Bulk"]
        INT["中断传输<br/>Interrupt"]
        ISO["等时传输<br/>Isochronous"]
    end
```

| 传输类型 | 保证交付 | 带宽保证 | 典型应用 |
|---------|---------|---------|---------|
| **控制** | 是 | 否 | 枚举、配置、命令 |
| **批量** | 是 | 否 | 文件传输、打印 |
| **中断** | 是 | 是 | 鼠标、键盘、游戏手柄 |
| **等时** | 否 | 是 | 音频、视频流 |

### 端点类型

```c
/* 端点地址编码 */
/* Bit 0-3: 端点号 (0-15) */
/* Bit 6: 方向 (0=OUT, 1=IN) */
/* Bit 7: 方向标志 */

#define EP0_OUT     0x00
#define EP0_IN      0x80
#define EP1_OUT     0x01
#define EP1_IN      0x81

/* 传输类型 */
#define USB_ENDPOINT_XFER_CONTROL   0x00
#define USB_ENDPOINT_XFER_ISOC      0x01
#define USB_ENDPOINT_XFER_BULK      0x02
#define USB_ENDPOINT_XFER_INT       0x03
```

## USB枚举过程

```mermaid
sequenceDiagram
    participant H as Host
    participant D as Device

    H->>D: 1. 复位 (Reset)
    H->>D: 2. GET_DESCRIPTOR (Device)
    D->>H: 返回设备描述符
    H->>D: 3. SET_ADDRESS
    H->>D: 4. GET_DESCRIPTOR (Configuration)
    D->>H: 返回配置描述符
    H->>D: 5. SET_CONFIGURATION
    Note over D: 设备就绪
```

## TinyUSB库

TinyUSB是一个跨平台的USB协议栈，支持多种MCU。

### TinyUSB架构

```mermaid
graph TB
    subgraph "TinyUSB架构"
        APP_USB["应用程序"]
        CLASS["设备类驱动<br/>CDC/HID/MSC/Audio"]
        CORE_USB["TinyUSB核心<br/>协议栈"]
        DCD["设备控制器驱动<br/>DCD"]
        USB_HW["USB硬件"]

        APP_USB --> CLASS
        CLASS --> CORE_USB
        CORE_USB --> DCD
        DCD --> USB_HW
    end
```

### 支持的设备类

| 类 | 说明 | 示例 |
|----|------|------|
| **CDC** | 通信设备类 | 虚拟串口 |
| **HID** | 人机接口设备 | 键盘、鼠标 |
| **MSC** | 大容量存储 | U盘 |
| **MIDI** | 音乐设备 | MIDI键盘 |
| **Audio** | 音频设备 | 声卡 |
| **Video** | 视频设备 | 摄像头 |
| **Net** | 网络设备 | RNDIS/ECM |

## USB CDC虚拟串口示例

```c
/* USB CDC虚拟串口 - 使用TinyUSB */
#include "tusb.h"

/* CDC设备描述符 */
static const tusb_desc_device_t device_desc = {
    .bLength            = sizeof(tusb_desc_device_t),
    .bDescriptorType    = TUSB_DESC_DEVICE,
    .bcdUSB             = 0x0200,
    .bDeviceClass       = TUSB_CLASS_MISC,
    .bDeviceSubClass    = MISC_SUBCLASS_COMMON,
    .bDeviceProtocol    = MISC_PROTOCOL_IAD,
    .bMaxPacketSize0    = CFG_TUD_ENDPOINT0_SIZE,
    .idVendor           = 0xCafe,
    .idProduct          = 0x4001,
    .bcdDevice          = 0x0100,
    .iManufacturer      = 1,
    .iProduct           = 2,
    .iSerialNumber      = 3,
    .bNumConfigurations = 1,
};

/* CDC接口描述符 */
static const uint8_t cdc_desc[] = {
    TUD_CDC_DESCRIPTOR(ITF_NUM_CDC, 4,
                       EPNUM_CDC_NOTIF,
                       8, EPNUM_CDC_OUT, EPNUM_CDC_IN, 64),
};

/* CDC接收回调 */
void tud_cdc_rx_cb(uint8_t itf)
{
    char buf[64];
    uint32_t count = tud_cdc_read(buf, sizeof(buf));

    /* 处理接收到的数据 */
    if (count > 0) {
        /* 回显 */
        tud_cdc_write(buf, count);
        tud_cdc_write_flush();
    }
}

/* 主循环中的USB任务 */
int main(void)
{
    board_init();
    tusb_init();

    while (1) {
        tud_task();  /* USB设备任务 */

        /* 发送数据 */
        if (tud_cdc_connected()) {
            static uint32_t count = 0;
            if (count++ % 1000 == 0) {
                char msg[32];
                int len = snprintf(msg, sizeof(msg),
                                   "Hello %lu\n", count);
                tud_cdc_write(msg, len);
                tud_cdc_write_flush();
            }
        }
    }
}
```

### 描述符配置

```c
/* tusb_config.h */
#ifndef TUSB_CONFIG_H
#define TUSB_CONFIG_H

#define CFG_TUD_ENABLED         1
#define CFG_TUD_MAX_SPEED       OPT_MODE_FULL_SPEED

/* CDC配置 */
#define CFG_TUD_CDC             1
#define CFG_TUD_CDC_RX_BUFSIZE  512
#define CFG_TUD_CDC_TX_BUFSIZE  512

/* 端点配置 */
#define EPNUM_CDC_NOTIF         0x81
#define EPNUM_CDC_OUT           0x02
#define EPNUM_CDC_IN            0x82

#endif /* TUSB_CONFIG_H */
```

## USB设备驱动（Linux主机端）

```c
/* Linux USB设备驱动框架 */
#include <linux/usb.h>

/* USB设备ID表 */
static const struct usb_device_id my_usb_ids[] = {
    { USB_DEVICE(0xCafe, 0x4001) },  /* 厂商ID, 产品ID */
    { /* terminator */ }
};
MODULE_DEVICE_TABLE(usb, my_usb_ids);

static int my_usb_probe(struct usb_interface *interface)
{
    struct usb_device *udev = interface_to_usbdev(interface);
    struct usb_host_interface *iface_desc;
    int i;

    iface_desc = interface->cur_altsetting;

    /* 查找批量输入/输出端点 */
    for (i = 0; i < iface_desc->desc.bNumEndpoints; i++) {
        struct usb_endpoint_descriptor *ep = &iface_desc->endpoint[i].desc;

        if (usb_endpoint_is_bulk_in(ep)) {
            /* 批量输入端点 */
            bulk_in_addr = usb_endpoint_num(ep);
            bulk_in_size = usb_endpoint_maxp(ep);
        } else if (usb_endpoint_is_bulk_out(ep)) {
            /* 批量输出端点 */
            bulk_out_addr = usb_endpoint_num(ep);
        }
    }

    dev_info(&interface->dev, "USB device probed\n");
    return 0;
}

static void my_usb_disconnect(struct usb_interface *interface)
{
    dev_info(&interface->dev, "USB device disconnected\n");
}

static struct usb_driver my_usb_driver = {
    .name = "my_usb",
    .id_table = my_usb_ids,
    .probe = my_usb_probe,
    .disconnect = my_usb_disconnect,
};
module_usb_driver(my_usb_driver);
MODULE_LICENSE("GPL");
```

## 无人机USB应用

```mermaid
graph TB
    subgraph "无人机USB应用"
        DRONE_USB["无人机MCU<br/>USB Device"]
        PC["地面站PC<br/>USB Host"]
        CAM_USB["USB摄像头<br/>UVC类"]
        GPS_USB["USB GPS<br/>CDC类"]

        DRONE_USB -->|"CDC虚拟串口"| PC
        DRONE_USB -->|"MAVLink协议"| PC
        CAM_USB --> PC
        GPS_USB --> DRONE_USB
    end
```

| USB类 | 无人机应用 | 说明 |
|-------|-----------|------|
| **CDC** | 飞控通信 | 虚拟串口，传输MAVLink |
| **MSC** | 日志下载 | 飞行日志存储为文件 |
| **HID** | 遥控器 | USB HID游戏手柄 |
| **UVC** | 视频采集 | USB摄像头视频流 |

## 关键资源

- [USB规范](https://usb.org/document-library)
- [TinyUSB](https://github.com/hathach/tinyusb)
- [Linux USB驱动](https://www.kernel.org/doc/html/latest/driver-api/usb/)
- [USB in a Nutshell](https://www.beyondlogic.org/usbnutshell/)

## 延伸阅读

- [UART深度解析](./01-UART深度解析.md) - 串行通信基础
- [以太网与LWIP](./03-以太网与LWIP.md) - 网络通信
- [字符设备驱动](../05-设备驱动开发/02-字符设备驱动.md) - 驱动开发

## 思考题

1. USB的四种传输类型各适用于什么场景？为什么音频/视频使用等时传输而不是批量传输？
2. 解释USB枚举过程。为什么设备需要先用地址0通信，然后才被分配新地址？
3. TinyUSB的CDC类如何实现虚拟串口？与真实UART相比有什么异同？

<details>
<summary>参考答案</summary>

1. 控制传输用于设备配置和命令（保证交付，但不保证带宽）。批量传输用于大数据量（文件传输），利用空闲带宽。中断传输用于需要定期轮询的设备（鼠标），保证最大延迟。等时传输保证带宽但不保证交付，适合实时音频/视频（丢帧可接受，但延迟不能大）。音频如果用批量传输，重传会导致延迟抖动。

2. 枚举过程：(1)主机检测到设备插入，发送复位信号；(2)设备以默认地址0响应，主机获取设备描述符；(3)主机分配唯一地址给设备；(4)主机获取完整配置描述符；(5)主机选择配置并激活设备。先用地址0是因为设备刚上电时没有地址，需要一个约定的初始地址来完成地址分配。

3. TinyUSB CDC类实现了USB CDC ACM（Abstract Control Model）协议，通过USB端点收发数据，模拟串口行为。相同点：都提供字节流接口，都支持波特率配置（虽然是虚拟的）。不同点：USB CDC底层是包传输，有缓冲区大小限制；UART是逐字节传输。USB CDC速度更快（Full Speed 12Mbps），但需要USB主机驱动支持。

</details>
