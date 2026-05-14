# Zephyr 现代 RTOS

> 预计阅读：20 分钟 | 前置知识：RTOS 概念、基本 Linux 使用

---

## Zephyr 概述

Zephyr 是 Linux 基金会支持的现代 RTOS，面向资源受限的 IoT 设备，强调安全性、可移植性和现代开发体验。

### Zephyr 关键数据

| 指标 | 数值 |
|------|------|
| 诞生年份 | 2016（Intel 开源） |
| 维护组织 | Linux 基金会 |
| 许可证 | Apache 2.0 |
| 支持架构 | ARM Cortex-M/A, RISC-V, x86, ARC, NIOS2, Xtensa, SPARC |
| 支持板卡 | 500+ |
| 构建系统 | CMake + west |
| 最小 ROM | ~8 KB |
| 最小 RAM | ~2 KB |
| 联盟成员 | Intel, Nordic, NXP, ST, TI, Google, Meta 等 |

---

## Zephyr 架构

```mermaid
graph TB
    subgraph 应用层
        APP["应用程序"]
    end

    subgraph 子系统层
        NET["网络子系统<br/>TCP/IP, BLE, WiFi, LoRa"]
        FS["文件系统<br/>LittleFS, FAT, NVS"]
        SENSOR["传感器子系统<br/>统一传感器 API"]
        SHELL["Shell<br/>交互式命令行"]
        LOG["日志系统<br/>分级日志"]
        SETTINGS["设置子系统<br/>持久化配置"]
    end

    subgraph 内核层
        K_SCHED["调度器<br/>优先级抢占 + 时间片"]
        K_THREAD["线程管理"]
        K_IPC["IPC<br/>信号量/互斥锁/队列/管道"]
        K_MEM["内存管理<br/>堆/Slab/MPool"]
        K_TIME["时间管理<br/>定时器/超时"]
    end

    subgraph 设备模型
        DEV["设备模型<br/>devicetree 驱动"]
        DRV["驱动框架<br/>GPIO/UART/SPI/I2C"]
    end

    subgraph HAL 层
        HAL["硬件抽象<br/>CMSIS/厂商 HAL"]
    end

    APP --> NET
    APP --> SENSOR
    APP --> SHELL
    APP --> K_THREAD
    NET --> K_SCHED
    SENSOR --> DEV
    DEV --> DRV
    DRV --> HAL
    K_SCHED --> K_THREAD
    K_THREAD --> K_IPC

    style NET fill:#4CAF50,color:#fff
    style DEV fill:#2196F3,color:#fff
    style K_SCHED fill:#FF9800,color:#fff
```

---

## 构建系统：CMake + west

### west 工具

```bash
# 安装 west
pip install west

# 初始化 Zephyr 项目
west init zephyrproject
cd zephyrproject
west update

# 构建项目
west build -b stm32f407g_disco samples/basic/blinky

# 烧录
west flash

# 调试
west debug

# 清理
west build -t clean
```

### CMakeLists.txt

```cmake
# Zephyr 项目 CMakeLists.txt
cmake_minimum_required(VERSION 3.20.0)

# 设置 Zephyr 环境
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})

project(my_drone_project)

# 应用源文件
target_sources(app PRIVATE
    src/main.c
    src/imu_driver.c
    src/control.c
)

# 头文件路径
target_include_directories(app PRIVATE
    include
)
```

### prj.conf 配置文件

```ini
# Zephyr 项目配置文件 (Kconfig 格式)

# 内核配置
CONFIG_HEAP_MEM_POOL_SIZE=4096
CONFIG_MAIN_STACK_SIZE=2048
CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE=1024

# GPIO
CONFIG_GPIO=y

# UART
CONFIG_SERIAL=y
CONFIG_UART_INTERRUPT_DRIVEN=y

# SPI
CONFIG_SPI=y

# I2C
CONFIG_I2C=y

# 传感器
CONFIG_SENSOR=y
CONFIG_MPU6050=y

# 网络
CONFIG_NETWORKING=y
CONFIG_NET_IPV4=y
CONFIG_NET_TCP=y

# 蓝牙
CONFIG_BT=y
CONFIG_BT_PERIPHERAL=y

# 日志
CONFIG_LOG=y
CONFIG_LOG_DEFAULT_LEVEL=3

# Shell
CONFIG_SHELL=y
```

---

## 设备模型与 Devicetree

### Devicetree 概述

Zephyr 使用 Devicetree（源自 Linux）来描述硬件，实现**驱动与板级配置分离**。

```dts
/* 设备树源文件示例：stm32f407g_disco.dts */
/ {
    chosen {
        zephyr,console = &usart2;
        zephyr,shell-uart = &usart2;
    };

    leds {
        compatible = "gpio-leds";
        green_led_2 {
            gpios = <&gpioa 5 GPIO_ACTIVE_HIGH>;
            label = "Green LED";
        };
    };

    buttons {
        compatible = "gpio-keys";
        user_button_0 {
            gpios = <&gpioa 0 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>;
            label = "User button";
        };
    };
};

&usart2 {
    status = "okay";
    current-speed = <115200>;
    pinctrl-0 = <&usart2_tx_pa2 &usart2_rx_pa3>;
};

&spi1 {
    status = "okay";
    cs-gpios = <&gpioa 4 GPIO_ACTIVE_LOW>;

    imu@0 {
        compatible = "invensense,mpu6050";
        reg = <0>;
        label = "MPU6050";
    };
};
```

### 在代码中使用设备树

```c
#include <zephyr/device.h>
#include <zephyr/drivers/gpio.h>
#include <zephyr/drivers/sensor.h>

/* 从设备树获取设备 */
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(DT_ALIAS(led0), gpios);
static const struct gpio_dt_spec btn = GPIO_DT_SPEC_GET(DT_ALIAS(sw0), gpios);
static const struct device *imu = DEVICE_DT_GET(DT_NODELABEL(mpu6050));

/* 初始化 LED */
int led_init(void)
{
    if (!device_is_ready(led.port)) {
        return -ENODEV;
    }
    return gpio_pin_configure_dt(&led, GPIO_OUTPUT_ACTIVE);
}

/* LED 控制 */
void led_toggle(void)
{
    gpio_pin_toggle_dt(&led);
}

/* 按钮中断回调 */
void button_pressed(const struct device *dev, struct gpio_callback *cb, uint32_t pins)
{
    printk("Button pressed!\n");
}

/* IMU 数据读取 */
void read_imu(void)
{
    struct sensor_value accel[3], gyro[3];

    if (!device_is_ready(imu)) {
        printk("IMU not ready\n");
        return;
    }

    sensor_sample_fetch(imu);
    sensor_channel_get(imu, SENSOR_CHAN_ACCEL_XYZ, accel);
    sensor_channel_get(imu, SENSOR_CHAN_GYRO_XYZ, gyro);

    printk("Accel: %d.%06d %d.%06d %d.%06d\n",
           accel[0].val1, accel[0].val2,
           accel[1].val1, accel[1].val2,
           accel[2].val1, accel[2].val2);
}
```

---

## Zephyr 线程

```c
#include <zephyr/kernel.h>

/* 线程栈定义 */
K_THREAD_STACK_DEFINE(sensor_stack, 1024);
K_THREAD_STACK_DEFINE(control_stack, 2048);

/* 线程控制块 */
static struct k_thread sensor_thread_data;
static struct k_thread control_thread_data;

/* 线程 ID */
static k_tid_t sensor_tid;
static k_tid_t control_tid;

/* 传感器线程入口 */
void sensor_thread(void *p1, void *p2, void *p3)
{
    ARG_UNUSED(p1);
    ARG_UNUSED(p2);
    ARG_UNUSED(p3);

    while (1) {
        struct sensor_value accel[3];
        sensor_sample_fetch(imu);
        sensor_channel_get(imu, SENSOR_CHAN_ACCEL_XYZ, accel);

        /* 处理数据 */
        process_sensor(accel);

        /* 精确延迟 */
        k_msleep(1);
    }
}

/* 创建线程 */
void create_threads(void)
{
    sensor_tid = k_thread_create(
        &sensor_thread_data,
        sensor_stack,
        K_THREAD_STACK_SIZEOF(sensor_stack),
        sensor_thread,
        NULL, NULL, NULL,
        5,      /* 优先级 (数字越小优先级越高) */
        0,      /* 选项 */
        K_NO_WAIT  /* 立即启动 */
    );

    control_tid = k_thread_create(
        &control_thread_data,
        control_stack,
        K_THREAD_STACK_SIZEOF(control_stack),
        control_thread,
        NULL, NULL, NULL,
        3,      /* 更高优先级 */
        0,
        K_NO_WAIT
    );
}
```

---

## Zephyr IPC 机制

### 信号量

```c
K_SEM_DEFINE(my_sem, 0, 1);  /* 初始值 0, 最大值 1 */

/* 获取信号量 */
k_sem_take(&my_sem, K_FOREVER);
k_sem_take(&my_sem, K_MSEC(100));  /* 超时 */

/* 释放信号量 */
k_sem_give(&my_sem);

/* 中断中释放 */
k_sem_give(&my_sem);
```

### 消息队列

```c
K_MSGQ_DEFINE(sensor_q, sizeof(sensor_data_t), 10, 4);

/* 发送消息 */
sensor_data_t data = read_sensor();
k_msgq_put(&sensor_q, &data, K_FOREVER);

/* 接收消息 */
sensor_data_t received;
k_msgq_get(&sensor_q, &received, K_FOREVER);

/* 中断中发送 */
k_msgq_put(&sensor_q, &data, K_NO_WAIT);
```

### 管道（Pipe）

```c
/* 管道：字节流 IPC */
K_PIPE_DEFINE(my_pipe, 256, 4);

/* 写入管道 */
uint8_t data[] = "Hello";
k_pipe_put(&my_pipe, data, sizeof(data), K_FOREVER);

/* 读取管道 */
uint8_t buf[32];
size_t bytes_read;
k_pipe_get(&my_pipe, buf, sizeof(buf), K_FOREVER, &bytes_read);
```

---

## 网络子系统

### TCP 客户端示例

```c
#include <zephyr/net/socket.h>

void tcp_client(void)
{
    int sock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);

    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_port = htons(8080),
    };
    inet_pton(AF_INET, "192.168.1.100", &addr.sin_addr);

    connect(sock, (struct sockaddr *)&addr, sizeof(addr));

    /* 发送数据 */
    char msg[] = "Hello from Zephyr!";
    send(sock, msg, strlen(msg), 0);

    /* 接收响应 */
    char buf[128];
    int len = recv(sock, buf, sizeof(buf), 0);
    if (len > 0) {
        buf[len] = '\0';
        printk("Received: %s\n", buf);
    }

    close(sock);
}
```

### BLE 外设示例

```c
#include <zephyr/bluetooth/bluetooth.h>
#include <zephyr/bluetooth/gatt.h>

/* BLE 设备名称 */
static const struct bt_data ad[] = {
    BT_DATA_BYTES(BT_DATA_FLAGS, BT_LE_AD_GENERAL | BT_LE_AD_NO_BREDR),
    BT_DATA_BYTES(BT_DATA_UUID16_ALL, 0x0d, 0x18),  /* Health Thermometer */
};

/* BLE 连接回调 */
static void connected(struct bt_conn *conn, uint8_t err)
{
    printk("Connected\n");
}

static void disconnected(struct bt_conn *conn, uint8_t reason)
{
    printk("Disconnected\n");
}

BT_CONN_CB_DEFINE(conn_callbacks) = {
    .connected = connected,
    .disconnected = disconnected,
};

/* 初始化 BLE */
void ble_init(void)
{
    bt_enable(NULL);
    bt_le_adv_start(BT_LE_ADV_CONN, ad, ARRAY_SIZE(ad), NULL, 0);
}
```

---

## 安全特性

### MCUboot 安全引导

```
MCUboot 是 Zephyr 集成的安全引导加载程序：

Flash 布局：
+------------------+
| MCUboot          |  引导加载程序
+------------------+
| Slot 0 (Primary) |  当前运行固件
+------------------+
| Slot 1 (Upgrade) |  待升级固件
+------------------+
| Scratch          |  临时交换区
+------------------+

功能：
  - 验证固件签名（RSA/ECDSA）
  - 安全升级（回滚保护）
  - 加密固件
  - 防降级攻击
```

### PSA 安全框架

```c
/* ARM PSA (Platform Security Architecture) 集成 */
/* 安全分区、安全存储、加密服务 */

#include <psa/crypto.h>

/* 初始化 PSA Crypto */
psa_crypto_init();

/* 计算 SHA-256 */
psa_hash_operation_t op = PSA_HASH_OPERATION_INIT;
psa_hash_setup(&op, PSA_ALG_SHA_256);
psa_hash_update(&op, data, data_len);
psa_hash_finish(&op, hash, sizeof(hash), &hash_len);
```

---

## Zephyr Shell

```c
#include <zephyr/shell/shell.h>

/* 注册 Shell 命令 */
static int cmd_sensor(const struct shell *sh, size_t argc, char **argv)
{
    struct sensor_value accel[3];
    sensor_sample_fetch(imu);
    sensor_channel_get(imu, SENSOR_CHAN_ACCEL_XYZ, accel);

    shell_print(sh, "Accel: %d.%06d %d.%06d %d.%06d",
                accel[0].val1, accel[0].val2,
                accel[1].val1, accel[1].val2,
                accel[2].val1, accel[2].val2);
    return 0;
}

SHELL_CMD_REGISTER(sensor, NULL, "Read IMU sensor", cmd_sensor);

/* 使用示例：
 * uart:~$ sensor
 * Accel: 0 123456 0 -234567 9 876543
 */
```

---

## UAV 应用：Zephyr 在无人机中的潜力

```c
/* 基于 Zephyr 的飞控系统框架 */

/* IMU 驱动（使用 Zephyr 传感器 API） */
static const struct device *imu = DEVICE_DT_GET(DT_NODELABEL(mpu6050));

void imu_read(imu_data_t *data)
{
    struct sensor_value accel[3], gyro[3];
    sensor_sample_fetch(imu);
    sensor_channel_get(imu, SENSOR_CHAN_ACCEL_XYZ, accel);
    sensor_channel_get(imu, SENSOR_CHAN_GYRO_XYZ, gyro);

    data->accel_x = sensor_value_to_float(&accel[0]);
    data->accel_y = sensor_value_to_float(&accel[1]);
    data->accel_z = sensor_value_to_float(&accel[2]);
    data->gyro_x  = sensor_value_to_float(&gyro[0]);
    data->gyro_y  = sensor_value_to_float(&gyro[1]);
    data->gyro_z  = sensor_value_to_float(&gyro[2]);
}

/* MAVLink 遥测（使用 Zephyr 网络栈） */
#include <zephyr/net/socket.h>

void mavlink_send_heartbeat(int sock)
{
    mavlink_message_t msg;
    mavlink_msg_heartbeat_pack(1, 200, &msg,
        MAV_TYPE_QUADROTOR,
        MAV_AUTOPILOT_GENERIC,
        MAV_MODE_FLAG_CUSTOM_MODE_ENABLED,
        flight_mode,
        MAV_STATE_ACTIVE);

    uint8_t buf[MAVLINK_MAX_PACKET_LEN];
    uint16_t len = mavlink_msg_to_send_buffer(buf, &msg);
    send(sock, buf, len, 0);
}
```

---

## 关键资源

- [Zephyr 官方文档](https://docs.zephyrproject.org/)
- [Zephyr GitHub](https://github.com/zephyrproject-rtos/zephyr)
- [Zephyr 支持的板卡列表](https://docs.zephyrproject.org/latest/boards/index.html)
- [Zephyr 样例代码](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples)
- [MCUboot 文档](https://docs.mcuboot.com/)

## 延伸阅读

- [02-FreeRTOS核心机制](./02-FreeRTOS核心机制.md) — 最流行的 RTOS
- [03-RT-Thread中国生态](./03-RT-Thread中国生态.md) — 中国自研 RTOS
- [07-RTOS选型与对比](./07-RTOS选型与对比.md) — RTOS 选型指南

## 思考题

1. Zephyr 的 Devicetree 机制如何实现驱动代码与硬件配置的分离？与 HAL 库的初始化方式有什么区别？
2. Zephyr 的 Kconfig 配置系统有什么优势？在大型项目中，它如何帮助管理复杂的配置选项？
3. 如果要开发一个支持 BLE 遥控和 WiFi 图传的无人机，Zephyr 相比 FreeRTOS 有什么优势？

<details>
<summary>参考答案</summary>

1. Devicetree 将硬件描述（引脚、地址、中断）放在 .dts 文件中，驱动代码通过宏（如 `DT_NODELABEL`、`GPIO_DT_SPEC_GET`）在编译时自动获取配置。更换硬件只需修改 .dts 文件，不改驱动代码。HAL 库通常在 C 代码中硬编码引脚和地址，更换硬件需要修改初始化代码。Devicetree 的优势是硬件描述与代码完全分离，支持多板卡配置。

2. Kconfig 提供了层次化的配置管理：(1) 配置项之间可以定义依赖关系（如 `CONFIG_BT` 启用后才能配置 `CONFIG_BT_PERIPHERAL`）；(2) 支持默认值、范围限制、帮助文档；(3) 可以通过 menuconfig 图形界面配置；(4) 配置项自动传递到编译系统。在大型项目中，数百个配置项通过 Kconfig 有序组织，避免了手动管理宏定义的混乱。

3. Zephyr 的优势：(1) 内置完整的 BLE 协议栈和 WiFi 驱动（nRF Connect SDK 集成）；(2) 网络子系统支持 TCP/IP、MQTT、CoAP 等协议；(3) Devicetree 可以灵活配置不同的无线芯片；(4) 内置 OTA 安全升级（MCUboot）。FreeRTOS 的网络功能需要额外集成 lwIP 和第三方 BLE 库，配置复杂且兼容性需要自行验证。

</details>
