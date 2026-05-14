# Platform驱动框架

> 预计阅读：20 分钟 | 前置知识：Linux驱动模型、设备树基础、字符设备驱动

---

## Platform驱动概述

Platform驱动是Linux内核中用于管理SoC内部外设的驱动框架。这些外设（如UART控制器、GPIO控制器、I2C控制器）不挂在标准总线上，而是通过内存映射I/O直接访问。

```mermaid
graph TB
    subgraph "Platform驱动架构"
        PLATFORM_BUS["platform_bus_type"]
        PDEV["platform_device<br/>设备树/板级代码定义"]
        PDRIVER["platform_driver<br/>驱动代码实现"]
        OPS["probe() / remove()"]
        HW_REG["硬件寄存器<br/>内存映射I/O"]

        PDEV -->|"注册"| PLATFORM_BUS
        PDRIVER -->|"注册"| PLATFORM_BUS
        PLATFORM_BUS -->|"compatible匹配"| OPS
        OPS -->|"ioremap"| HW_REG
    end
```

## platform_device与platform_driver

### platform_device

```c
/* platform_device结构体 */
struct platform_device {
    const char *name;           /* 设备名称 */
    int id;                     /* 设备ID */
    struct device dev;          /* 通用设备 */
    struct resource *resource;  /* 资源列表 */
    u32 num_resources;          /* 资源数量 */
    /* ... */
};

/* 资源类型 */
struct resource {
    resource_size_t start;      /* 起始地址 */
    resource_size_t end;        /* 结束地址 */
    const char *name;
    unsigned long flags;        /* IORESOURCE_MEM / IORESOURCE_IRQ */
};
```

### 从设备树获取资源

```c
/* probe函数中获取设备树资源 */
static int my_probe(struct platform_device *pdev)
{
    struct resource *res;
    void __iomem *regs;
    int irq;

    /* 获取内存资源 */
    res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    if (!res) {
        dev_err(&pdev->dev, "No memory resource\n");
        return -ENODEV;
    }

    /* 映射寄存器 */
    regs = devm_ioremap_resource(&pdev->dev, res);
    if (IS_ERR(regs))
        return PTR_ERR(regs);

    /* 获取中断资源 */
    irq = platform_get_irq(pdev, 0);
    if (irq < 0) {
        dev_err(&pdev->dev, "No IRQ resource\n");
        return irq;
    }

    dev_info(&pdev->dev, "Registers: %pR, IRQ: %d\n", res, irq);
    return 0;
}
```

### platform_driver定义

```c
/* 设备树匹配表 */
static const struct of_device_id my_of_match[] = {
    { .compatible = "vendor,my-device" },
    { .compatible = "vendor,my-device-v2" },
    { /* sentinel */ }
};
MODULE_DEVICE_TABLE(of, my_of_match);

/* ID表（非设备树匹配） */
static const struct platform_device_id my_id_table[] = {
    { .name = "my-device" },
    { /* sentinel */ }
};
MODULE_DEVICE_TABLE(platform, my_id_table);

/* platform_driver结构体 */
static struct platform_driver my_driver = {
    .probe  = my_probe,
    .remove = my_remove,
    .driver = {
        .name = "my-device",
        .of_match_table = my_of_match,
        .pm = &my_pm_ops,  /* 电源管理 */
    },
    .id_table = my_id_table,
};

module_platform_driver(my_driver);
```

## probe()与remove()生命周期

```mermaid
sequenceDiagram
    participant DT as 设备树
    participant BUS as Platform Bus
    participant DRV as Platform Driver
    participant DEV as Hardware

    DT->>BUS: 解析设备树节点，创建platform_device
    DRV->>BUS: module_init → platform_driver_register()
    BUS->>BUS: 匹配 compatible 字符串
    BUS->>DRV: 调用 probe(pdev)

    Note over DRV: probe() 执行：
    DRV->>DEV: 1. 获取资源（IRQ/MEM）
    DRV->>DEV: 2. ioremap映射寄存器
    DRV->>DEV: 3. 初始化硬件
    DRV->>DEV: 4. 注册子系统（字符/块/网络设备）
    DRV->>DEV: 5. 创建sysfs属性

    Note over DRV: remove() 执行：
    DRV->>DEV: 1. 注销子系统
    DRV->>DEV: 2. 释放资源
    DRV->>DEV: 3. iounmap
```

### probe函数模板

```c
static int my_probe(struct platform_device *pdev)
{
    struct my_device *mydev;
    struct resource *res;
    int irq, ret;

    /* 1. 分配设备私有数据 */
    mydev = devm_kzalloc(&pdev->dev, sizeof(*mydev), GFP_KERNEL);
    if (!mydev)
        return -ENOMEM;

    /* 2. 获取并映射寄存器 */
    res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    mydev->regs = devm_ioremap_resource(&pdev->dev, res);
    if (IS_ERR(mydev->regs))
        return PTR_ERR(mydev->regs);

    /* 3. 获取中断 */
    irq = platform_get_irq(pdev, 0);
    if (irq < 0)
        return irq;

    ret = devm_request_irq(&pdev->dev, irq, my_irq_handler,
                           0, dev_name(&pdev->dev), mydev);
    if (ret)
        return ret;

    /* 4. 读取设备树属性 */
    of_property_read_u32(pdev->dev.of_node, "clock-frequency",
                         &mydev->clk_freq);

    /* 5. 初始化硬件 */
    writel(0x01, mydev->regs + MY_CTRL_REG);

    /* 6. 保存私有数据 */
    platform_set_drvdata(pdev, mydev);

    /* 7. 创建字符设备 / sysfs等 */
    /* ... */

    dev_info(&pdev->dev, "Probe successful\n");
    return 0;
}

static int my_remove(struct platform_device *pdev)
{
    struct my_device *mydev = platform_get_drvdata(pdev);

    /* 禁用硬件 */
    writel(0x00, mydev->regs + MY_CTRL_REG);

    dev_info(&pdev->dev, "Removed\n");
    return 0;
}
```

## 资源管理

### devm_资源管理API

Linux内核提供`devm_`前缀的API，自动在设备移除或驱动卸载时释放资源。

```c
/* 自动释放的资源管理 */
static int my_probe(struct platform_device *pdev)
{
    void __iomem *regs;
    int irq, ret;
    struct clk *clk;
    struct reset_control *rst;

    /* devm_ioremap: 自动iounmap */
    regs = devm_ioremap(&pdev->dev, res->start, resource_size(res));

    /* devm_request_irq: 自动free_irq */
    irq = platform_get_irq(pdev, 0);
    ret = devm_request_irq(&pdev->dev, irq, my_handler, 0,
                           "my-dev", mydev);

    /* devm_clk_get: 自动clk_put */
    clk = devm_clk_get(&pdev->dev, NULL);
    clk_prepare_enable(clk);

    /* devm_reset_control_get: 自动reset控制 */
    rst = devm_reset_control_get(&pdev->dev, NULL);
    reset_control_deassert(rst);

    /* devm_kzalloc: 自动kfree */
    mydev = devm_kzalloc(&pdev->dev, sizeof(*mydev), GFP_KERNEL);

    return 0;
    /* probe失败或remove时，所有devm_资源自动释放 */
}
```

### 资源类型汇总

| 资源 | devm API | 说明 |
|------|---------|------|
| 内存映射 | `devm_ioremap_resource()` | 寄存器映射 |
| 中断 | `devm_request_irq()` | 中断注册 |
| 时钟 | `devm_clk_get()` | 时钟获取 |
| GPIO | `devm_gpiod_get()` | GPIO获取 |
| 内存 | `devm_kzalloc()` | 内存分配 |
| DMA | `dma_alloc_coherent()` | DMA缓冲区 |
| Pinctrl | `devm_pinctrl_get()` | 引脚复用 |

## 设备树集成

### 完整设备树节点示例

```dts
/* 设备树中的platform设备定义 */
my_device@10010000 {
    compatible = "vendor,my-device";
    reg = <0x10010000 0x1000>;           /* 寄存器地址和大小 */
    interrupts = <0 42 4>;               /* SPI 42, 高电平触发 */
    interrupt-parent = <&gic>;
    clocks = <&clk_uart>;                /* 时钟引用 */
    clock-names = "apb_pclk";
    resets = <&rstctrl 10>;              /* 复位控制 */
    reset-names = "my-rst";
    power-domains = <&power DOMAIN_PERI>; /* 电源域 */
    status = "okay";                     /* 启用设备 */
    my,custom-property = <100>;          /* 自定义属性 */
};
```

### 设备树属性读取

```c
/* 读取设备树属性 */
static int my_probe(struct platform_device *pdev)
{
    struct device_node *np = pdev->dev.of_node;
    u32 value;
    const char *str;
    u32 array[4];

    /* 读取单个u32属性 */
    if (of_property_read_u32(np, "my,custom-property", &value)) {
        dev_warn(&pdev->dev, "Using default value\n");
        value = 100;
    }

    /* 读取字符串属性 */
    of_property_read_string(np, "label", &str);

    /* 读取数组属性 */
    of_property_read_u32_array(np, "my,offsets", array, 4);

    /* 检查布尔属性 */
    if (of_property_read_bool(np, "my,enable-feature"))
        /* 启用特性 */;

    return 0;
}
```

## 完整Platform驱动示例：LED控制器

```c
/* led_controller.c - Platform驱动：GPIO LED控制器 */
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/of.h>
#include <linux/gpio/consumer.h>
#include <linux/leds.h>

struct led_ctrl {
    struct gpio_desc *gpio;
    struct led_classdev led;
};

static enum led_brightness led_get(struct led_classdev *led)
{
    struct led_ctrl *priv = container_of(led, struct led_ctrl, led);
    return gpiod_get_value(priv->gpio) ? LED_FULL : LED_OFF;
}

static void led_set(struct led_classdev *led, enum led_brightness value)
{
    struct led_ctrl *priv = container_of(led, struct led_ctrl, led);
    gpiod_set_value(priv->gpio, value != LED_OFF);
}

static int led_ctrl_probe(struct platform_device *pdev)
{
    struct led_ctrl *priv;
    struct device_node *np = pdev->dev.of_node;
    const char *label;
    int ret;

    priv = devm_kzalloc(&pdev->dev, sizeof(*priv), GFP_KERNEL);
    if (!priv)
        return -ENOMEM;

    /* 获取GPIO */
    priv->gpio = devm_gpiod_get(&pdev->dev, "led", GPIOD_OUT_LOW);
    if (IS_ERR(priv->gpio))
        return PTR_ERR(priv->gpio);

    /* 读取设备树属性 */
    of_property_read_string(np, "label", &label);

    /* 注册LED类设备 */
    priv->led.name = label ?: dev_name(&pdev->dev);
    priv->led.brightness_get = led_get;
    priv->led.brightness_set = led_set;
    priv->led.max_brightness = LED_FULL;

    ret = devm_led_classdev_register(&pdev->dev, &priv->led);
    if (ret)
        return ret;

    platform_set_drvdata(pdev, priv);
    dev_info(&pdev->dev, "LED controller probed\n");
    return 0;
}

static const struct of_device_id led_ctrl_of_match[] = {
    { .compatible = "myvendor,led-controller" },
    { /* sentinel */ }
};

static struct platform_driver led_ctrl_driver = {
    .probe = led_ctrl_probe,
    .driver = {
        .name = "led-controller",
        .of_match_table = led_ctrl_of_match,
    },
};
module_platform_driver(led_ctrl_driver);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("GPIO LED Controller Platform Driver");
```

```dts
/* 设备树节点 */
leds {
    compatible = "myvendor,led-controller";

    status-led {
        label = "status";
        led-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
    };

    error-led {
        label = "error";
        led-gpios = <&gpio0 27 GPIO_ACTIVE_HIGH>;
    };
};
```

## 关键资源

- [Platform驱动文档](https://www.kernel.org/doc/html/latest/driver-api/driver-model/platform.html)
- [devm API文档](https://www.kernel.org/doc/html/latest/driver-api/driver-model/devres.html)
- [设备树绑定](https://www.kernel.org/doc/html/latest/devicetree/bindings/)

## 延伸阅读

- [Linux驱动模型](./01-Linux驱动模型.md) - 驱动框架基础
- [字符设备驱动](./02-字符设备驱动.md) - 字符设备开发
- [设备树Device Tree](../04-嵌入式Linux/06-设备树Device-Tree.md) - 硬件描述
- [GPIO与中断子系统](./06-GPIO与中断子系统.md) - GPIO和中断处理

## 思考题

1. 为什么推荐使用`devm_`前缀的资源管理API？手动管理资源有什么风险？
2. Platform驱动的`probe()`函数可能在什么时候被调用？如果设备树中`status = "disabled"`，probe会被调用吗？
3. 如何在Platform驱动中实现电源管理（suspend/resume）？需要实现哪些回调？

<details>
<summary>参考答案</summary>

1. `devm_`API绑定设备生命周期，probe失败或设备移除时自动释放资源。手动管理的风险：(1)probe失败路径中容易遗漏资源释放，导致内存泄漏；(2)remove函数中释放顺序错误可能导致use-after-free；(3)代码冗长易出错。devm_减少了样板代码和出错机会。

2. probe在设备和驱动匹配成功时被调用。具体时机：(1)驱动注册时已存在匹配设备；(2)设备注册时已存在匹配驱动。如果设备树中`status = "disabled"`，内核不会为该节点创建platform_device，因此不会触发probe。设备树解析阶段会跳过disabled节点。

3. 电源管理通过`struct dev_pm_ops`实现：`.suspend`在系统挂起时调用（保存状态、关闭设备）；`.resume`在恢复时调用（恢复状态、重新初始化）。使用`SET_SYSTEM_SLEEP_PM_OPS`宏简化定义。还可以使用Runtime PM实现设备级别的动态电源管理。

</details>
