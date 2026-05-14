# 设备树 Device Tree

> 预计阅读：20 分钟 | 前置知识：Linux内核基础、ARM体系结构概念

---

## 什么是设备树

设备树（Device Tree）是一种描述硬件拓扑结构的数据结构，它将硬件信息从内核代码中分离出来，使同一个内核镜像可以支持多种硬件板卡。

```mermaid
graph TB
    subgraph "设备树的作用"
        BEFORE["传统方式<br/>每个板卡一个C文件<br/>board-xxx.c"]
        AFTER["设备树方式<br/>每个板卡一个DTS文件<br/>xxx.dts"]
        KERNEL["Linux内核<br/>通用代码"]
        DTB["DTB二进制<br/>硬件描述"]
        BEFORE -->|"硬编码"| KERNEL
        AFTER -->|"运行时解析"| KERNEL
        DTB -->|"传递给内核"| KERNEL
    end
```

### 为什么需要设备树

| 问题 | 无设备树 | 有设备树 |
|------|---------|---------|
| **新板卡支持** | 需要修改内核代码 | 只需编写DTS文件 |
| **代码维护** | 数百个board文件 | DTS独立于内核 |
| **编译** | 每次都需重编内核 | DTS可单独编译 |
| **二进制通用性** | 每个板卡一个内核 | 一个内核+多个DTB |
| **上游合并** | 困难 | DTS文件易合并 |

## DTS/DTSI语法

### 基本语法

```dts
/* 完整的DTS文件示例: myboard.dts */
/dts-v1/;
#include "soc.dtsi"  /* 包含SoC级定义 */

/ {
    model = "My Custom Board";
    compatible = "myvendor,myboard", "soc-vendor,soc-name";

    /* 别名 */
    aliases {
        serial0 = &uart0;
        i2c0 = &i2c_0;
        spi0 = &spi_0;
    };

    /* 选中的节点 */
    chosen {
        bootargs = "console=ttyS0,115200 root=/dev/mmcblk0p2";
        stdout-path = &uart0;
    };

    /* 内存 */
    memory@40000000 {
        device_type = "memory";
        reg = <0x40000000 0x20000000>;  /* 512MB */
    };

    /* GPIO LED */
    leds {
        compatible = "gpio-leds";

        led0 {
            label = "status";
            gpios = <&gpio0 17 GPIO_ACTIVE_LOW>;
            default-state = "off";
            linux,default-trigger = "heartbeat";
        };
    };

    /* 电源管理 */
    regulators {
        vcc_3v3: vcc-3v3 {
            compatible = "regulator-fixed";
            regulator-name = "VCC_3V3";
            regulator-min-microvolt = <3300000>;
            regulator-max-microvolt = <3300000>;
            gpio = <&gpio0 5 GPIO_ACTIVE_HIGH>;
            enable-active-high;
        };
    };
};
```

### SoC级定义（DTSI）

```dts
/* soc.dtsi - SoC通用定义，不针对具体板卡 */
/ {
    #address-cells = <2>;
    #size-cells = <2>;
    compatible = "soc-vendor,soc-name";

    /* 地址空间映射 */
    soc {
        compatible = "simple-bus";
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;

        /* UART控制器 */
        uart0: serial@10010000 {
            compatible = "snps,dw-apb-uart";
            reg = <0x0 0x10010000 0x0 0x1000>;
            interrupts = <0 10 4>;
            clocks = <&clk_uart>;
            clock-frequency = <24000000>;
            status = "disabled";
        };

        /* I2C控制器 */
        i2c_0: i2c@10020000 {
            compatible = "snps,designware-i2c";
            reg = <0x0 0x10020000 0x0 0x1000>;
            interrupts = <0 12 4>;
            clocks = <&clk_i2c>;
            #address-cells = <1>;
            #size-cells = <0>;
            status = "disabled";
        };

        /* SPI控制器 */
        spi_0: spi@10030000 {
            compatible = "snps,dw-apb-ssi";
            reg = <0x0 0x10030000 0x0 0x1000>;
            interrupts = <0 14 4>;
            clocks = <&clk_spi>;
            #address-cells = <1>;
            #size-cells = <0>;
            status = "disabled";
        };

        /* GPIO控制器 */
        gpio0: gpio@10040000 {
            compatible = "snps,dw-apb-gpio";
            reg = <0x0 0x10040000 0x0 0x1000>;
            #address-cells = <1>;
            #size-cells = <0>;
            ngpios = <32>;

            gpio0_bank: gpio-controller@0 {
                compatible = "snps,dw-apb-gpio-port";
                gpio-controller;
                #gpio-cells = <2>;
                reg = <0>;
                interrupt-controller;
                #interrupt-cells = <2>;
            };
        };
    };
};
```

### 语法要素

| 要素 | 语法 | 示例 |
|------|------|------|
| **节点** | `node-name { ... };` | `uart0: serial@10010000 { ... };` |
| **标签** | `label: node-name` | `uart0: serial@10010000` |
| **属性** | `name = value;` | `reg = <0x10010000 0x1000>;` |
| **字符串** | `"text"` | `compatible = "snps,dw-apb-uart";` |
| **整数** | `<0x1234>` | `clock-frequency = <24000000>;` |
| **整数数组** | `<0x1 0x2 0x3>` | `reg = <0x0 0x10010000 0x0 0x1000>;` |
| **字符串列表** | `"s1", "s2"` | `compatible = "vendor,device", "generic-device";` |
| **引用** | `&label` | `clocks = <&clk_uart>;` |
| **包含** | `#include "file.dtsi"` | `#include "soc.dtsi"` |

## phandle与引用

phandle（程序句柄）用于在设备树中建立节点间的引用关系。

```dts
/* 定义phandle */
clk_uart: clock@100 {
    compatible = "fixed-clock";
    clock-frequency = <24000000>;
    #clock-cells = <0>;
};

/* 使用phandle引用 */
uart0: serial@10010000 {
    clocks = <&clk_uart>;  /* 引用时钟节点 */
    power-domains = <&power DOMAIN_UART>;
};
```

## 设备树绑定文档

每个设备树绑定（binding）都有对应的文档，描述节点的属性。

```yaml
# Documentation/devicetree/bindings/serial/snps,dw-apb-uart.yaml
title: Synopsys DesignWare ABP UART

properties:
  compatible:
    const: snps,dw-apb-uart

  reg:
    minItems: 1
    maxItems: 2

  interrupts:
    minItems: 1
    maxItems: 2

  clocks:
    minItems: 1
    maxItems: 2

  clock-frequency:
    description: Input clock frequency

  reg-shift:
    description: Register offset shift
    default: 0
    enum: [0, 2]

  reg-io-width:
    description: I/O access width
    default: 4
    enum: [1, 4]

required:
  - compatible
  - reg
  - interrupts
  - clocks
```

## 设备树Overlay

Overlay机制允许在运行时动态修改设备树，常用于扩展板卡、调试等场景。

```dts
/* my-overlay.dts - 添加I2C传感器 */
/dts-v1/;
/plugin/;

/ {
    fragment@0 {
        target = <&i2c_0>;
        __overlay__ {
            #address-cells = <1>;
            #size-cells = <0>;

            /* BME280温湿度气压传感器 */
            bme280@76 {
                compatible = "bosch,bme280";
                reg = <0x76>;
                status = "okay";
            };
        };
    };
};
```

```bash
# 编译Overlay
dtc -@ -I dts -O dtb -o my-overlay.dtbo my-overlay.dts

# 应用Overlay（U-Boot中）
fdt apply my-overlay.dtbo

# 运行时加载（configfs方式）
mkdir /sys/kernel/config/device-tree/overlays/my-overlay
cat my-overlay.dtbo > /sys/kernel/config/device-tree/overlays/my-overlay/dtbo
```

## 设备树调试

```bash
# 查看运行时设备树
ls /proc/device-tree/
# model          compatible     chosen         memory
# aliases        soc            leds           regulators

# 查看设备树内容
cat /proc/device-tree/model
cat /proc/device-tree/compatible
cat /proc/device-tree/memory/reg | xxd

# 反编译DTB为DTS
dtc -I dtb -O dts -o decompiled.dts /boot/board.dtb

# 验证DTS语法
dtc -I dts -O dtb -o /dev/null myboard.dts

# 设备树调试信息
dmesg | grep -i "device-tree\|of_\|dt:"
dmesg | grep -i "OF: /soc/uart@10010000"
```

## 完整DTS示例：UAV飞控板

```dts
/* uav-controller.dts */
/dts-v1/;
#include "imx6ull.dtsi"

/ {
    model = "UAV Flight Controller v2";
    compatible = "myvendor,uav-controller", "fsl,imx6ull";

    chosen {
        bootargs = "console=ttymxc0,115200 root=/dev/mmcblk1p2 rootwait";
        stdout-path = &uart1;
    };

    memory@80000000 {
        device_type = "memory";
        reg = <0x80000000 0x20000000>;  /* 512MB */
    };

    /* 飞控LED指示灯 */
    leds {
        compatible = "gpio-leds";
        led-status {
            label = "status";
            gpios = <&gpio5 3 GPIO_ACTIVE_LOW>;
            default-state = "on";
            linux,default-trigger = "heartbeat";
        };
        led-armed {
            label = "armed";
            gpios = <&gpio5 5 GPIO_ACTIVE_LOW>;
            default-state = "off";
        };
    };

    /* 电池电压ADC */
    battery_adc: adc {
        compatible = "vendor,battery-adc";
        io-channels = <&adc1 0>;
        io-channel-names = "battery";
        poll-interval = <1000>;
    };

    /* GPS模块 (UART) */
    gps {
        compatible = "u-blox,neo-m8n";
        current-speed = <9600>;
    };
};

/* 启用UART1用于GPS */
&uart1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_uart1>;
    status = "okay";
};

/* 启用I2C1用于IMU传感器 */
&i2c1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_i2c1>;
    clock-frequency = <400000>;  /* 400kHz Fast Mode */
    status = "okay";

    /* MPU6050 IMU */
    mpu6050@68 {
        compatible = "invensense,mpu6050";
        reg = <0x68>;
        interrupt-parent = <&gpio5>;
        interrupts = <12 IRQ_TYPE_EDGE_RISING>;
    };

    /* HMC5883L 磁力计 */
    hmc5883l@1e {
        compatible = "honeywell,hmc5883l";
        reg = <0x1e>;
    };

    /* BMP280 气压计 */
    bmp280@76 {
        compatible = "bosch,bmp280";
        reg = <0x76>;
    };
};

/* 启用SPI1用于电调通信 */
&spi1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_spi1>;
    status = "okay";
};

/* 引脚复用配置 */
&pinctrl {
    pinctrl_uart1: uart1grp {
        fsl,pins = <
            MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX 0x1b0b1
            MX6UL_PAD_UART1_RX_DATA__UART1_DCE_RX 0x1b0b1
        >;
    };
    pinctrl_i2c1: i2c1grp {
        fsl,pins = <
            MX6UL_PAD_UART5_TX_DATA__I2C1_SCL 0x4001b8b0
            MX6UL_PAD_UART5_RX_DATA__I2C1_SDA 0x4001b8b0
        >;
    };
};
```

## 关键资源

- [设备树规范](https://www.devicetree.org/specifications/)
- [内核设备树文档](https://www.kernel.org/doc/html/latest/devicetree/)
- [设备树绑定索引](https://www.kernel.org/doc/html/latest/devicetree/bindings/)
- [dtc编译器](https://git.kernel.org/pub/scm/utils/dtc/dtc.git)

## 延伸阅读

- [嵌入式Linux概述](./01-嵌入式Linux概述.md) - 系统架构总览
- [Linux内核基础](./05-Linux内核基础.md) - 内核配置与编译
- [Platform驱动框架](../05-设备驱动开发/04-Platform驱动框架.md) - 驱动与设备树集成
- [I2C与SPI子系统](../05-设备驱动开发/05-I2C与SPI子系统.md) - 总线设备树绑定

## 思考题

1. 设备树中`compatible`属性的作用是什么？为什么通常使用"vendor,device"格式？
2. 解释`status = "okay"`和`status = "disabled"`的作用。在什么场景下需要禁用设备树节点？
3. 设备树Overlay如何实现"一个内核镜像支持多种扩展硬件配置"？

<details>
<summary>参考答案</summary>

1. `compatible`属性是设备树和驱动程序之间的"匹配键"。内核在解析设备树时，会将每个节点的`compatible`字符串与已注册驱动的`of_match_table`进行匹配。使用"vendor,device"格式的原因：(1)避免命名冲突（vendor前缀保证唯一性）；(2)支持多个兼容字符串（从具体到通用），便于驱动匹配多个版本的硬件。例如`compatible = "invensense,mpu6500", "invensense,mpu6050"`允许mpu6050驱动匹配mpu6500。

2. `status = "okay"`表示设备节点有效，内核会为其创建设备并尝试匹配驱动；`status = "disabled"`表示设备被禁用，内核会跳过该节点。使用场景：(1)SoC DTSI中定义所有外设但默认disabled，各板卡DTS按需启用；(2)调试时临时禁用设备；(3)不同硬件配置复用同一DTSI，通过status选择性启用。

3. 设备树Overlay可以在基础DTB上叠加增量修改。基础DTB定义核心硬件，Overlay定义扩展模块（如不同的传感器板、通信模块）。系统启动时根据检测到的硬件自动加载对应Overlay，无需为每种组合维护独立的DTS文件。例如无人机可以有"基础版"和"视觉版"两种配置，通过不同的Overlay实现。

</details>
