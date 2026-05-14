# GPIO与中断子系统

> 预计阅读：22 分钟 | 前置知识：Linux驱动模型、Platform驱动、设备树基础

---

## GPIO子系统概述

Linux GPIO子系统提供了统一的GPIO访问接口，抽象了不同SoC的GPIO硬件差异。

```mermaid
graph TB
    subgraph "GPIO子系统架构"
        CONSUMER["GPIO消费者<br/>设备驱动"]
        GPIOLIB["GPIO库<br/>gpiod API"]
        GPIOCHIP["GPIO芯片驱动<br/>gpio_chip"]
        HW_GPIO["GPIO硬件控制器"]

        CONSUMER -->|"gpiod_get/set"| GPIOLIB
        GPIOLIB -->|"gpio_chip ops"| GPIOCHIP
        GPIOCHIP --> HW_GPIO
    end
```

## GPIO描述符API（gpiod_*）

现代Linux内核推荐使用GPIO描述符API（gpiod_*），替代旧的整数编号API。

```c
#include <linux/gpio/consumer.h>

/* 获取GPIO描述符 */
struct gpio_desc *desc;

/* 从设备树获取（推荐） */
desc = devm_gpiod_get(&pdev->dev, "enable", GPIOD_OUT_LOW);
desc = devm_gpiod_get_optional(&pdev->dev, "reset", GPIOD_OUT_HIGH);

/* 数组获取 */
struct gpio_descs *descs;
descs = devm_gpiod_get_array(&pdev->dev, "data", GPIOD_OUT_LOW);

/* GPIO操作 */
gpiod_set_value(desc, 1);           /* 设置高电平 */
gpiod_set_value(desc, 0);           /* 设置低电平 */
int value = gpiod_get_value(desc);  /* 读取电平 */

/* 方向控制 */
gpiod_direction_output(desc, 1);    /* 设置为输出，初始高 */
gpiod_direction_input(desc);        /* 设置为输入 */

/* 带Cansleep的操作（I2C GPIO扩展器等） */
gpiod_set_value_cansleep(desc, 1);
int value = gpiod_get_value_cansleep(desc);
```

## GPIO设备树绑定

```dts
/* GPIO控制器定义 */
gpio0: gpio-controller@10040000 {
    compatible = "vendor,gpio-controller";
    reg = <0x10040000 0x1000>;
    gpio-controller;
    #gpio-cells = <2>;  /* 第一个cell: GPIO号, 第二个cell: 标志 */
    interrupt-controller;
    #interrupt-cells = <2>;
};

/* GPIO消费者节点 */
my_device {
    /* GPIO属性命名: <name>-gpios 或 <name>-gpio */
    enable-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
    reset-gpios = <&gpio0 23 GPIO_ACTIVE_LOW>;
    led-gpios = <&gpio0 5 GPIO_ACTIVE_HIGH>;

    /* 多个GPIO */
    data-gpios = <&gpio0 1 GPIO_ACTIVE_HIGH>,
                 <&gpio0 2 GPIO_ACTIVE_HIGH>,
                 <&gpio0 3 GPIO_ACTIVE_HIGH>;
};
```

### GPIO标志

| 标志 | 值 | 说明 |
|------|-----|------|
| `GPIO_ACTIVE_HIGH` | 0 | 高电平有效（默认） |
| `GPIO_ACTIVE_LOW` | 1 | 低电平有效 |
| `GPIO_OPEN_DRAIN` | 2 | 开漏输出 |
| `GPIO_OPEN_SOURCE` | 4 | 开源输出 |
| `GPIO_PULL_UP` | 8 | 上拉 |
| `GPIO_PULL_DOWN` | 16 | 下拉 |

## 中断处理概述

中断是硬件向CPU发出的异步信号，要求CPU立即处理某个事件。

```mermaid
graph LR
    subgraph "中断处理流程"
        HW_INT["硬件中断源<br/>GPIO/UART/Timer"] --> GIC["中断控制器<br/>GIC/NVIC"]
        GIC --> CPU["CPU"]
        CPU --> TOP["上半部 Top Half<br/>快速处理"]
        TOP --> BOTTOM["下半部 Bottom Half<br/>延迟处理"]
    end
```

### 上半部与下半部

| 特性 | 上半部 (Top Half) | 下半部 (Bottom Half) |
|------|------------------|---------------------|
| **执行上下文** | 中断上下文 | 进程上下文 |
| **可否休眠** | 不可以 | 可以 |
| **响应速度** | 极快 | 有延迟 |
| **适用操作** | 读状态、清中断、唤醒 | 数据处理、I/O操作 |
| **实现方式** | irq_handler | tasklet / workqueue / threaded_irq |

## 中断注册与处理

### request_irq

```c
#include <linux/interrupt.h>

/* 中断处理函数 */
static irqreturn_t my_irq_handler(int irq, void *dev_id)
{
    struct my_device *mydev = dev_id;

    /* 检查是否是本设备的中断 */
    if (!readl(mydev->regs + IRQ_STATUS_REG))
        return IRQ_NONE;  /* 不是本设备中断 */

    /* 清除中断标志 */
    writel(IRQ_CLEAR, mydev->regs + IRQ_STATUS_REG);

    /* 快速处理（读取数据、更新状态） */
    mydev->irq_count++;

    /* 调度下半部处理 */
    tasklet_schedule(&mydev->tasklet);

    return IRQ_HANDLED;  /* 中断已处理 */
}

/* 注册中断 */
int irq = platform_get_irq(pdev, 0);
ret = devm_request_irq(&pdev->dev, irq, my_irq_handler,
                       IRQF_SHARED,  /* 共享中断 */
                       "my-device",
                       mydev);
```

### 中断标志

| 标志 | 说明 |
|------|------|
| `IRQF_SHARED` | 共享中断线 |
| `IRQF_TRIGGER_RISING` | 上升沿触发 |
| `IRQF_TRIGGER_FALLING` | 下降沿触发 |
| `IRQF_TRIGGER_HIGH` | 高电平触发 |
| `IRQF_TRIGGER_LOW` | 低电平触发 |
| `IRQF_ONESHOT` | 线程化中断，保持屏蔽直到处理完成 |

## Tasklet

Tasklet是轻量级的下半部机制，在软中断上下文中执行。

```c
#include <linux/interrupt.h>

struct my_device {
    struct tasklet_struct tasklet;
    int pending_data;
    /* ... */
};

/* Tasklet处理函数 */
static void my_tasklet_func(unsigned long data)
{
    struct my_device *mydev = (struct my_device *)data;

    /* 处理延迟工作 */
    process_data(mydev->pending_data);
}

/* 在probe中初始化 */
tasklet_init(&mydev->tasklet, my_tasklet_func, (unsigned long)mydev);

/* 在中断处理中调度 */
static irqreturn_t my_irq_handler(int irq, void *dev_id)
{
    struct my_device *mydev = dev_id;

    mydev->pending_data = readl(mydev->regs + DATA_REG);
    tasklet_schedule(&mydev->tasklet);

    return IRQ_HANDLED;
}

/* 在remove中清理 */
tasklet_kill(&mydev->tasklet);
```

## Workqueue

Workqueue在进程上下文中执行，可以休眠，适合需要阻塞操作的下半部。

```c
#include <linux/workqueue.h>

struct my_device {
    struct work_struct work;
    struct delayed_work delayed_work;
    /* ... */
};

/* 工作处理函数 */
static void my_work_func(struct work_struct *work)
{
    struct my_device *mydev =
        container_of(work, struct my_device, work);

    /* 可以执行阻塞操作 */
    mutex_lock(&mydev->lock);
    /* I2C/SPI通信、文件操作等 */
    mutex_unlock(&mydev->lock);
}

/* 延迟工作处理函数 */
static void my_delayed_work_func(struct work_struct *work)
{
    struct my_device *mydev =
        container_of(work, struct my_device, delayed_work.work);

    /* 延迟执行的操作 */
}

/* 初始化 */
INIT_WORK(&mydev->work, my_work_func);
INIT_DELAYED_WORK(&mydev->delayed_work, my_delayed_work_func);

/* 调度 */
schedule_work(&mydev->work);                    /* 立即调度 */
schedule_delayed_work(&mydev->delayed_work,
                      msecs_to_jiffies(100));   /* 延迟100ms */

/* 取消 */
cancel_work_sync(&mydev->work);
cancel_delayed_work_sync(&mydev->delayed_work);
```

## 线程化中断（Threaded IRQ）

线程化中断将中断处理移到内核线程中执行，可以使用互斥锁等阻塞原语。

```c
/* 线程化中断处理函数 */
static irqreturn_t my_threaded_handler(int irq, void *dev_id)
{
    struct my_device *mydev = dev_id;

    /* 在进程上下文中，可以休眠 */
    mutex_lock(&mydev->lock);

    /* 通过I2C读取传感器数据 */
    i2c_smbus_read_byte_data(mydev->client, STATUS_REG);

    mutex_unlock(&mydev->lock);

    return IRQ_HANDLED;
}

/* 注册线程化中断 */
ret = devm_request_threaded_irq(&pdev->dev, irq,
                                 my_hard_irq_handler,    /* 上半部（可选） */
                                 my_threaded_handler,    /* 下半部 */
                                 IRQF_ONESHOT,
                                 "my-device", mydev);
```

## GPIO中断处理

GPIO中断是嵌入式系统中最常见的中断类型，用于检测按钮、传感器触发等。

```c
/* GPIO中断驱动示例 */
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/gpio/consumer.h>
#include <linux/interrupt.h>
#include <linux/of.h>

struct gpio_irq_demo {
    struct gpio_desc *gpio;
    int irq;
    int count;
};

static irqreturn_t gpio_irq_handler(int irq, void *dev_id)
{
    struct gpio_irq_demo *priv = dev_id;
    int value;

    value = gpiod_get_value(priv->gpio);
    priv->count++;

    pr_info("GPIO IRQ: count=%d, value=%d\n", priv->count, value);
    return IRQ_HANDLED;
}

static int gpio_irq_probe(struct platform_device *pdev)
{
    struct gpio_irq_demo *priv;
    int ret;

    priv = devm_kzalloc(&pdev->dev, sizeof(*priv), GFP_KERNEL);
    if (!priv)
        return -ENOMEM;

    /* 获取GPIO */
    priv->gpio = devm_gpiod_get(&pdev->dev, "trigger", GPIOD_IN);
    if (IS_ERR(priv->gpio))
        return PTR_ERR(priv->gpio);

    /* 获取GPIO对应的中断号 */
    priv->irq = gpiod_to_irq(priv->gpio);
    if (priv->irq < 0)
        return priv->irq;

    /* 注册中断（双边沿触发） */
    ret = devm_request_irq(&pdev->dev, priv->irq,
                           gpio_irq_handler,
                           IRQF_TRIGGER_RISING | IRQF_TRIGGER_FALLING,
                           "gpio-irq-demo", priv);
    if (ret)
        return ret;

    platform_set_drvdata(pdev, priv);
    dev_info(&pdev->dev, "GPIO IRQ demo probed, irq=%d\n", priv->irq);
    return 0;
}

static const struct of_device_id gpio_irq_of_match[] = {
    { .compatible = "myvendor,gpio-irq-demo" },
    { /* sentinel */ }
};

static struct platform_driver gpio_irq_driver = {
    .probe = gpio_irq_probe,
    .driver = {
        .name = "gpio-irq-demo",
        .of_match_table = gpio_irq_of_match,
    },
};
module_platform_driver(gpio_irq_driver);
MODULE_LICENSE("GPL");
```

```dts
/* 设备树节点 */
gpio_irq_demo {
    compatible = "myvendor,gpio-irq-demo";
    trigger-gpios = <&gpio0 24 GPIO_ACTIVE_HIGH>;
};
```

## 无人机应用：GPIO中断示例

```mermaid
graph TB
    subgraph "无人机GPIO中断应用"
        PPM["PPM接收器<br/>GPIO中断"]
        BUTTON["安全开关<br/>GPIO中断"]
        CURRENT["电流传感器<br/>GPIO中断"]
        GPS_PPS["GPS PPS<br/>GPIO中断"]

        PPM -->|"上升沿中断"| ISR["中断处理"]
        BUTTON -->|"双边沿"| ISR
        CURRENT -->|"下降沿"| ISR
        GPS_PPS -->|"上升沿"| ISR
        ISR --> WQ["工作队列"]
        WQ --> APP["飞控应用"]
    end
```

```c
/* 无人机PPM接收器中断处理 */
static irqreturn_t ppm_irq_handler(int irq, void *dev_id)
{
    struct ppm_receiver *ppm = dev_id;
    ktime_t now = ktime_get();
    s64 pulse_us = ktime_to_us(ktime_sub(now, ppm->last_edge));

    ppm->last_edge = now;

    if (pulse_us > 3000) {
        /* 同步脉冲 > 3ms，新帧开始 */
        ppm->channel = 0;
        ppm->frame_ready = 0;
    } else if (ppm->channel < MAX_CHANNELS) {
        ppm->channels[ppm->channel++] = pulse_us;
        if (ppm->channel >= ppm->num_channels) {
            ppm->frame_ready = 1;
            wake_up_interruptible(&ppm->wait);
        }
    }

    return IRQ_HANDLED;
}
```

## 关键资源

- [GPIO文档](https://www.kernel.org/doc/html/latest/driver-api/gpio/index.html)
- [中断处理文档](https://www.kernel.org/doc/html/latest/core-api/irq/irq-domain.html)
- [gpiod API](https://www.kernel.org/doc/html/latest/driver-api/gpio/consumer.html)

## 延伸阅读

- [Linux驱动模型](./01-Linux驱动模型.md) - 驱动框架基础
- [Platform驱动框架](./04-Platform驱动框架.md) - Platform驱动详解
- [I2C与SPI子系统](./05-I2C与SPI子系统.md) - 总线驱动
- [设备树Device Tree](../04-嵌入式Linux/06-设备树Device-Tree.md) - GPIO绑定

## 思考题

1. 上半部和下半部的区别是什么？为什么中断处理要分为两部分？
2. Tasklet和Workqueue各有什么特点？在什么情况下应该选择Workqueue而不是Tasklet？
3. 解释`gpiod_to_irq()`的作用。为什么GPIO中断需要这个转换？

<details>
<summary>参考答案</summary>

1. 上半部在中断上下文中执行，不能休眠，必须快速完成（通常只做读状态、清中断标志、唤醒下半部）。下半部在进程上下文中执行，可以休眠、使用互斥锁。分成两部分的原因：中断处理期间该中断线被屏蔽，处理时间过长会影响系统响应性。上半部快速响应，下半部延迟处理耗时工作。

2. Tasklet：在软中断上下文执行，不能休眠，延迟小（微秒级），适合简单的非阻塞处理。Workqueue：在内核线程中执行，可以休眠、使用互斥锁，适合需要I2C/SPI通信等阻塞操作的场景。选择Workqueue的情况：需要获取互斥锁、需要访问可能休眠的设备（I2C GPIO扩展器）、处理时间较长。

3. GPIO编号和中断号是两个不同的编号空间。`gpiod_to_irq()`将GPIO描述符转换为对应的中断号，用于注册中断处理函数。这个转换依赖于GPIO控制器是否支持中断功能以及中断控制器的映射关系。不是所有GPIO都能触发中断，只有配置为中断输入的GPIO才能使用`gpiod_to_irq()`。

</details>
