# Linux驱动模型

> 预计阅读：18 分钟 | 前置知识：Linux内核基础、C语言、设备树基础

---

## 为什么需要驱动模型

Linux内核需要管理成千上万种硬件设备，统一的驱动模型提供了标准化的设备发现、初始化、电源管理和用户空间接口。

```mermaid
graph TB
    subgraph "Linux驱动模型架构"
        USERSPACE["用户空间<br/>应用程序"]
        SYSFS["sysfs虚拟文件系统<br/>/sys/"]
        BUS["总线框架<br/>platform / i2c / spi / usb"]
        DEVICE["设备对象<br/>struct device"]
        DRIVER["驱动对象<br/>struct device_driver"]
        HW["硬件设备"]

        USERSPACE <-->|"read/write/ioctl"| SYSFS
        SYSFS -->|"属性文件"| DEVICE
        BUS -->|"匹配"| DEVICE
        BUS -->|"匹配"| DRIVER
        DEVICE <-->|"probe/remove"| DRIVER
        DRIVER --> HW
    end
```

## Bus-Device-Driver模型

Linux设备模型的核心是总线-设备-驱动（Bus-Device-Driver）三角关系。

```mermaid
graph LR
    subgraph "Bus-Device-Driver三角"
        BUS2["总线 Bus<br/>定义匹配规则"]
        DEV["设备 Device<br/>描述硬件资源"]
        DRV["驱动 Driver<br/>实现操作逻辑"]
    end

    BUS2 -->|"提供匹配方法"| DEV
    BUS2 -->|"提供匹配方法"| DRV
    DEV -->|"注册到总线"| BUS2
    DRV -->|"注册到总线"| BUS2
    DEV <-->|"probe()/remove()"| DRV
```

### 工作流程

```mermaid
sequenceDiagram
    participant D as 设备
    participant B as 总线
    participant Dr as 驱动

    D->>B: 1. 注册设备 (设备树/平台代码)
    Dr->>B: 2. 注册驱动 (module_init)
    B->>B: 3. 匹配: compatible/ID
    B->>Dr: 4. 调用 probe()
    Dr->>D: 5. 初始化硬件
    Dr->>Dr: 6. 注册到子系统
    Note over Dr: 设备就绪，用户可访问
```

### 关键数据结构

```c
/* struct device - 通用设备表示 */
struct device {
    const char      *init_name;     /* 初始名称 */
    struct device_driver *driver;   /* 绑定的驱动 */
    struct bus_type *bus;           /* 所属总线 */
    struct device_node *of_node;    /* 设备树节点 */
    void            *platform_data; /* 平台数据 */
    void            *driver_data;   /* 驱动私有数据 */
    struct kobject  kobj;           /* kobject */
    /* ... */
};

/* struct device_driver - 通用驱动表示 */
struct device_driver {
    const char              *name;
    struct bus_type         *bus;
    const struct of_device_id *of_match_table;
    int (*probe)(struct device *dev);
    int (*remove)(struct device *dev);
    /* ... */
};
```

## Platform总线

Platform总线用于管理没有标准总线的设备（如SoC内部外设：UART、I2C控制器、GPIO控制器等）。

```mermaid
graph TB
    subgraph "Platform总线"
        PLATFORM_BUS["platform_bus_type"]
        PDEV1["platform_device<br/>UART控制器"]
        PDEV2["platform_device<br/>GPIO控制器"]
        PDEV3["platform_device<br/>I2C控制器"]
        PDRV1["platform_driver<br/>UART驱动"]
        PDRV2["platform_driver<br/>GPIO驱动"]
        PDRV3["platform_driver<br/>I2C驱动"]

        PLATFORM_BUS --> PDEV1
        PLATFORM_BUS --> PDEV2
        PLATFORM_BUS --> PDEV3
        PLATFORM_BUS --> PDRV1
        PLATFORM_BUS --> PDRV2
        PLATFORM_BUS --> PDRV3

        PDEV1 -.->|"match"| PDRV1
        PDEV2 -.->|"match"| PDRV2
        PDEV3 -.->|"match"| PDRV3
    end
```

### Platform匹配机制

```c
/* 匹配优先级（从高到低）:
 * 1. OF (设备树) compatible 匹配
 * 2. ACPI 匹配
 * 3. ID table 匹配
 * 4. name 匹配
 */

/* 设备树匹配表 */
static const struct of_device_id my_uart_of_match[] = {
    { .compatible = "vendor,my-uart" },
    { /* sentinel */ }
};
MODULE_DEVICE_TABLE(of, my_uart_of_match);

/* ID表匹配 */
static const struct platform_device_id my_uart_id_table[] = {
    { .name = "my-uart-v1" },
    { .name = "my-uart-v2" },
    { /* sentinel */ }
};
MODULE_DEVICE_TABLE(platform, my_uart_id_table);
```

## sysfs与kobject

sysfs是内核对象（kobject）的用户空间映射，提供设备和驱动的运行时信息。

```bash
# sysfs目录结构
/sys/
├── bus/              # 总线类型
│   ├── platform/     # Platform总线
│   │   ├── devices/  # 已注册的platform设备
│   │   └── drivers/  # 已注册的platform驱动
│   ├── i2c/          # I2C总线
│   ├── spi/          # SPI总线
│   └── usb/          # USB总线
├── class/            # 设备类
│   ├── tty/          # 串口设备
│   ├── net/          # 网络设备
│   ├── input/        # 输入设备
│   ├── led/          # LED设备
│   └── rtc/          # RTC设备
├── devices/          # 所有设备（按总线地址组织）
├── block/            # 块设备
└── dev/              # 字符/块设备 (udev使用)
```

### kobject基本操作

```c
#include <linux/kobject.h>
#include <linux/sysfs.h>

struct my_device {
    struct kobject kobj;
    int value;
};

/* 自定义属性 */
static ssize_t value_show(struct kobject *kobj,
                          struct kobj_attribute *attr, char *buf)
{
    struct my_device *dev = container_of(kobj, struct my_device, kobj);
    return sprintf(buf, "%d\n", dev->value);
}

static ssize_t value_store(struct kobject *kobj,
                           struct kobj_attribute *attr,
                           const char *buf, size_t count)
{
    struct my_device *dev = container_of(kobj, struct my_device, kobj);
    int ret;

    ret = kstrtoint(buf, 10, &dev->value);
    if (ret)
        return ret;

    return count;
}

static struct kobj_attribute value_attr =
    __ATTR(value, 0644, value_show, value_store);

static struct attribute *my_attrs[] = {
    &value_attr.attr,
    NULL,
};

static struct attribute_group my_attr_group = {
    .attrs = my_attrs,
};

/* 创建kobject和sysfs属性 */
static struct kobject *my_kobj;

static int __init my_init(void)
{
    int ret;

    my_kobj = kobject_create_and_add("my_device", kernel_kobj);
    if (!my_kobj)
        return -ENOMEM;

    ret = sysfs_create_group(my_kobj, &my_attr_group);
    if (ret) {
        kobject_put(my_kobj);
        return ret;
    }

    return 0;
}

static void __exit my_exit(void)
{
    sysfs_remove_group(my_kobj, &my_attr_group);
    kobject_put(my_kobj);
}
```

```bash
# 用户空间访问sysfs
cat /sys/my_device/value
echo 42 > /sys/my_device/value
```

## udev与设备节点

udev是Linux的设备管理器，自动在`/dev/`下创建设备节点。

### udev工作流程

```mermaid
graph LR
    KERNEL["内核"] -->|"uevent"| UDEV["udev守护进程"]
    UDEV -->|"规则匹配"| RULES["udev规则"]
    RULES -->|"创建节点"| DEV["/dev/xxx"]
    RULES -->|"设置权限"| PERM["权限/所有者"]
    RULES -->|"执行脚本"| SCRIPT["自定义脚本"]
```

### udev规则示例

```bash
# /etc/udev/rules.d/99-my-device.rules

# 匹配USB设备
SUBSYSTEM=="usb", ATTR{idVendor}=="1234", ATTR{idProduct}=="5678", \
    MODE="0666", GROUP="dialout", SYMLINK+="mydevice"

# 匹配串口设备
SUBSYSTEM=="tty", KERNEL=="ttyUSB*", \
    ATTRS{idVendor}=="1a86", \
    MODE="0660", GROUP="dialout", SYMLINK+="usb-serial%n"

# 匹配GPIO
SUBSYSTEM=="gpio", KERNEL=="gpiochip*", \
    MODE="0660", GROUP="gpio"

# 基于设备树属性匹配
SUBSYSTEM=="i2c-dev", ATTR{name}=="my-sensor", \
    MODE="0666", SYMLINK+="my-sensor"
```

### 内核uevent机制

```c
/* 驱动中发送uevent */
#include <linux/kobject.h>

/* 发送环境变量到udev */
char *envp[] = { "ACTION=add", "DEVICE=mydev", NULL };
kobject_uevent_env(&dev->kobj, KOBJ_ADD, envp);
```

## 驱动注册流程总结

```mermaid
graph TD
    A["module_init()"] --> B["定义platform_driver"]
    B --> C["设置probe/remove回调"]
    C --> D["设置of_match_table"]
    D --> E["platform_driver_register()"]
    E --> F{"内核匹配设备树节点"}
    F -->|匹配成功| G["调用probe()"]
    F -->|无匹配| H["等待设备出现"]
    G --> I["获取资源(IRQ/MEM)"]
    I --> J["初始化硬件"]
    J --> K["注册到子系统"]
    K --> L["设备就绪"]

    M["module_exit()"] --> N["platform_driver_unregister()"]
    N --> O["调用remove()"]
    O --> P["释放资源"]
```

## 无人机应用：驱动架构示例

```mermaid
graph TB
    subgraph "无人机飞控驱动架构"
        APP2["用户空间<br/>mavlink-router / ROS2"]
        CHARDEV["字符设备<br/>/dev/flight-controller"]
        PLAT["Platform驱动<br/>飞控主驱动"]
        I2C_DRV["I2C驱动<br/>IMU/磁力计/气压计"]
        SPI_DRV["SPI驱动<br/>电调通信"]
        UART_DRV["UART驱动<br/>GPS/数传"]
        GPIO_DRV["GPIO驱动<br/>LED/蜂鸣器"]

        APP2 <--> CHARDEV
        CHARDEV --> PLAT
        PLAT --> I2C_DRV
        PLAT --> SPI_DRV
        PLAT --> UART_DRV
        PLAT --> GPIO_DRV
    end
```

## 关键资源

- [Linux设备驱动模型](https://www.kernel.org/doc/html/latest/driver-api/driver-model/)
- [LDD3 - Linux Device Drivers](https://lwn.net/Kernel/LDD3/)
- [Platform驱动文档](https://www.kernel.org/doc/html/latest/driver-api/driver-model/platform.html)
- [sysfs文档](https://www.kernel.org/doc/html/latest/filesystems/sysfs.html)

## 延伸阅读

- [字符设备驱动](./02-字符设备驱动.md) - 字符设备开发实战
- [Platform驱动框架](./04-Platform驱动框架.md) - Platform驱动详解
- [设备树Device Tree](../04-嵌入式Linux/06-设备树Device-Tree.md) - 硬件描述
- [GPIO与中断子系统](./06-GPIO与中断子系统.md) - 中断处理机制

## 思考题

1. 解释Bus-Device-Driver模型中"总线"的角色。Platform总线与I2C/SPI总线有什么区别？
2. 为什么Linux内核要将设备信息（设备树）和驱动代码分离？这种设计有什么优势？
3. sysfs和procfs有什么区别？各自的主要用途是什么？

<details>
<summary>参考答案</summary>

1. 总线负责设备和驱动的注册管理以及匹配。当新设备或驱动注册时，总线遍历已有的驱动或设备，调用`match()`函数检查是否匹配。Platform总线是"虚拟总线"，用于没有物理总线的SoC内部外设，匹配基于设备树compatible字符串。I2C/SPI总线对应真实物理总线，匹配基于设备地址和芯片ID。Platform设备的资源（IRQ、内存地址）来自设备树，而I2C/SPI设备的地址在总线协议层定义。

2. 分离的优势：(1)一个驱动支持多个硬件版本（通过不同的compatible字符串）；(2)硬件描述修改不需要重编内核（只需修改DTB）；(3)上游内核可以包含驱动代码，板卡特有的硬件描述由BSP维护；(4)便于代码审查和维护，C代码和DTS文件职责清晰。

3. procfs（/proc）主要暴露进程信息和内核运行时状态（如/proc/cpuinfo、/proc/meminfo、/proc/PID/）。sysfs（/sys）主要暴露设备模型信息，按总线、类、设备组织，每个内核对象对应一个目录，属性对应文件。procfs偏向"信息查询"，sysfs偏向"设备管理和配置"。sysfs与kobject一一对应，结构更规范。

</details>
