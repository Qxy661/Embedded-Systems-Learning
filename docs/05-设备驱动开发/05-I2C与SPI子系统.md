# I2C与SPI子系统

> 预计阅读：22 分钟 | 前置知识：I2C/SPI协议基础、Linux驱动模型、设备树

---

## I2C子系统架构

Linux I2C子系统分为三层：I2C核心层、I2C适配器驱动和I2C设备驱动。

```mermaid
graph TB
    subgraph "I2C子系统架构"
        I2C_CLIENT["I2C设备驱动<br/>i2c_driver<br/>传感器/EEPROM/RTC"]
        I2C_CORE["I2C核心层<br/>i2c-core"]
        I2C_ADAPTER["I2C适配器驱动<br/>i2c_adapter<br/>SoC I2C控制器"]
        I2C_BUS["I2C物理总线<br/>SCL + SDA"]

        I2C_CLIENT -->|"i2c_transfer()"| I2C_CORE
        I2C_CORE -->|"master_xfer()"| I2C_ADAPTER
        I2C_ADAPTER --> I2C_BUS
    end
```

### 核心数据结构

```c
/* i2c_adapter - I2C适配器（控制器） */
struct i2c_adapter {
    struct i2c_algorithm *algo;  /* 通信算法 */
    int nr;                      /* 总线号 */
    struct device dev;
    /* ... */
};

/* i2c_algorithm - 适配器操作 */
struct i2c_algorithm {
    int (*master_xfer)(struct i2c_adapter *adap,
                       struct i2c_msg *msgs, int num);
    int (*smbus_xfer)(struct i2c_adapter *adap, u16 addr,
                      unsigned short flags, char read_write,
                      u8 command, int size,
                      union i2c_smbus_data *data);
};

/* i2c_client - I2C设备实例 */
struct i2c_client {
    unsigned short addr;        /* 设备地址（7位） */
    char name[I2C_NAME_SIZE];
    struct i2c_adapter *adapter; /* 所属适配器 */
    struct device dev;
    /* ... */
};

/* i2c_driver - I2C设备驱动 */
struct i2c_driver {
    int (*probe)(struct i2c_client *client,
                 const struct i2c_device_id *id);
    int (*remove)(struct i2c_client *client);
    const struct i2c_device_id *id_table;
    const struct of_device_id *of_match_table;
    struct device_driver driver;
    /* ... */
};

/* i2c_msg - I2C消息 */
struct i2c_msg {
    __u16 addr;     /* 设备地址 */
    __u16 flags;    /* 读/写标志 */
    __u16 len;      /* 数据长度 */
    __u8 *buf;      /* 数据缓冲区 */
};
```

## I2C传输API

```c
/* 单个消息传输 */
int i2c_transfer(struct i2c_adapter *adap,
                 struct i2c_msg *msgs, int num);

/* 便捷函数 */
int i2c_master_send(const struct i2c_client *client,
                    const char *buf, int count);
int i2c_master_recv(const struct i2c_client *client,
                    char *buf, int count);

/* SMBus兼容函数 */
s32 i2c_smbus_read_byte_data(const struct i2c_client *client, u8 command);
s32 i2c_smbus_write_byte_data(const struct i2c_client *client,
                               u8 command, u8 value);
s32 i2c_smbus_read_word_data(const struct i2c_client *client, u8 command);
s32 i2c_smbus_read_i2c_block_data(const struct i2c_client *client,
                                   u8 command, u8 length, u8 *values);
```

## I2C设备驱动示例：温度传感器

```c
/* temp_sensor.c - I2C温度传感器驱动 */
#include <linux/module.h>
#include <linux/i2c.h>
#include <linux/of.h>

#define TEMP_REG    0x00
#define CONFIG_REG  0x01

struct temp_sensor {
    struct i2c_client *client;
    struct mutex lock;
};

/* 读取温度 */
static int temp_sensor_read(struct temp_sensor *sensor)
{
    s32 raw;
    int temp;

    mutex_lock(&sensor->lock);
    raw = i2c_smbus_read_word_data(sensor->client, TEMP_REG);
    mutex_unlock(&sensor->lock);

    if (raw < 0)
        return raw;

    /* 转换为摄氏度（具体公式取决于芯片） */
    temp = (s16)raw;  /* 处理有符号数 */
    temp = temp * 100 / 256;  /* 0.01度精度 */

    return temp;
}

/* sysfs接口 */
static ssize_t temp_show(struct device *dev,
                         struct device_attribute *attr, char *buf)
{
    struct i2c_client *client = to_i2c_client(dev);
    struct temp_sensor *sensor = i2c_get_clientdata(client);
    int temp;

    temp = temp_sensor_read(sensor);
    if (temp < 0)
        return temp;

    return sprintf(buf, "%d.%02d\n", temp / 100, temp % 100);
}
static DEVICE_ATTR_RO(temp);

static struct attribute *temp_sensor_attrs[] = {
    &dev_attr_temp.attr,
    NULL,
};
ATTRIBUTE_GROUPS(temp_sensor);

/* probe函数 */
static int temp_sensor_probe(struct i2c_client *client,
                             const struct i2c_device_id *id)
{
    struct temp_sensor *sensor;
    int ret;

    /* 检查I2C功能 */
    if (!i2c_check_functionality(client->adapter,
                                 I2C_FUNC_SMBUS_WORD_DATA)) {
        dev_err(&client->dev, "SMBUS Word Data not supported\n");
        return -ENODEV;
    }

    sensor = devm_kzalloc(&client->dev, sizeof(*sensor), GFP_KERNEL);
    if (!sensor)
        return -ENOMEM;

    sensor->client = client;
    mutex_init(&sensor->lock);
    i2c_set_clientdata(client, sensor);

    /* 配置传感器 */
    ret = i2c_smbus_write_byte_data(client, CONFIG_REG, 0x60);
    if (ret)
        return ret;

    dev_info(&client->dev, "Temperature sensor probed at 0x%02x\n",
             client->addr);
    return 0;
}

static const struct of_device_id temp_sensor_of_match[] = {
    { .compatible = "vendor,temp-sensor" },
    { /* sentinel */ }
};

static const struct i2c_device_id temp_sensor_id[] = {
    { "temp-sensor", 0 },
    { /* sentinel */ }
};

static struct i2c_driver temp_sensor_driver = {
    .driver = {
        .name = "temp-sensor",
        .of_match_table = temp_sensor_of_match,
        .dev_groups = temp_sensor_groups,
    },
    .probe = temp_sensor_probe,
    .id_table = temp_sensor_id,
};
module_i2c_driver(temp_sensor_driver);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("I2C Temperature Sensor Driver");
```

### 设备树节点

```dts
&i2c0 {
    clock-frequency = <400000>;  /* 400kHz Fast Mode */
    status = "okay";

    temp_sensor@48 {
        compatible = "vendor,temp-sensor";
        reg = <0x48>;  /* 7位I2C地址 */
    };
};
```

## SPI子系统架构

```mermaid
graph TB
    subgraph "SPI子系统架构"
        SPI_DRIVER["SPI设备驱动<br/>spi_driver"]
        SPI_CORE["SPI核心层<br/>spi-core"]
        SPI_MASTER["SPI主控驱动<br/>spi_master"]
        SPI_BUS2["SPI物理总线<br/>MOSI/MISO/SCLK/CS"]

        SPI_DRIVER -->|"spi_sync()/spi_async()"| SPI_CORE
        SPI_CORE -->|"transfer_one_message()"| SPI_MASTER
        SPI_MASTER --> SPI_BUS2
    end
```

### SPI核心数据结构

```c
/* spi_master - SPI主控器 */
struct spi_master {
    int bus_num;
    int (*transfer_one_message)(struct spi_master *master,
                                struct spi_message *mesg);
    /* ... */
};

/* spi_device - SPI设备实例 */
struct spi_device {
    struct spi_master *master;
    u32 max_speed_hz;       /* 最大时钟频率 */
    u16 mode;               /* SPI模式 (0-3) */
    u8 bits_per_word;       /* 每字位数 */
    u8 chip_select;         /* 片选号 */
    /* ... */
};

/* spi_driver - SPI设备驱动 */
struct spi_driver {
    int (*probe)(struct spi_device *spi);
    int (*remove)(struct spi_device *spi);
    const struct of_device_id *of_match_table;
    struct device_driver driver;
    /* ... */
};

/* spi_transfer - 单次传输 */
struct spi_transfer {
    const void *tx_buf;
    void *rx_buf;
    unsigned len;
    u32 speed_hz;
    /* ... */
};

/* spi_message - 传输消息（多个transfer） */
struct spi_message {
    struct list_head transfers;
    struct spi_device *spi;
    /* ... */
};
```

### SPI传输API

```c
/* 同步传输 */
int spi_sync(struct spi_device *spi, struct spi_message *message);

/* 异步传输 */
int spi_async(struct spi_device *spi, struct spi_message *message);

/* 便捷函数 */
int spi_write(struct spi_device *spi, const void *buf, size_t len);
int spi_read(struct spi_device *spi, void *buf, size_t len);
int spi_write_then_read(struct spi_device *spi,
                        const void *txbuf, unsigned n_tx,
                        void *rxbuf, unsigned n_rx);

/* 设置spi_transfer */
static inline void spi_message_init(struct spi_message *m);
static inline void spi_message_add_tail(struct spi_transfer *t,
                                         struct spi_message *m);
```

## SPI设备驱动示例：Flash存储

```c
/* spi_flash.c - SPI Flash驱动框架 */
#include <linux/module.h>
#include <linux/spi/spi.h>
#include <linux/mtd/mtd.h>

struct spi_flash {
    struct spi_device *spi;
    struct mtd_info mtd;
    struct mutex lock;
};

/* 读取Flash ID */
static int spi_flash_read_id(struct spi_flash *flash)
{
    u8 cmd = 0x9F;  /* JEDEC Read ID */
    u8 id[3];
    int ret;

    ret = spi_write_then_read(flash->spi, &cmd, 1, id, 3);
    if (ret)
        return ret;

    dev_info(&flash->spi->dev, "JEDEC ID: %02x %02x %02x\n",
             id[0], id[1], id[2]);

    return (id[0] << 16) | (id[1] << 8) | id[2];
}

/* MTD读取 */
static int spi_flash_read(struct mtd_info *mtd, loff_t from,
                          size_t len, size_t *retlen, u8 *buf)
{
    struct spi_flash *flash = mtd_to_spi_flash(mtd);
    u8 cmd[4] = { 0x03, (from >> 16) & 0xFF,
                   (from >> 8) & 0xFF, from & 0xFF };
    struct spi_transfer xfers[2] = {
        { .tx_buf = cmd, .len = 4 },
        { .rx_buf = buf, .len = len },
    };
    struct spi_message msg;

    spi_message_init(&spi_message);
    spi_message_add_tail(&xfers[0], &msg);
    spi_message_add_tail(&xfers[1], &msg);

    mutex_lock(&flash->lock);
    spi_sync(flash->spi, &msg);
    mutex_unlock(&flash->lock);

    *retlen = len;
    return 0;
}

static int spi_flash_probe(struct spi_device *spi)
{
    struct spi_flash *flash;
    int id;

    flash = devm_kzalloc(&spi->dev, sizeof(*flash), GFP_KERNEL);
    if (!flash)
        return -ENOMEM;

    flash->spi = spi;
    mutex_init(&flash->lock);
    spi_set_drvdata(spi, flash);

    /* 配置SPI */
    spi->mode = SPI_MODE_0;
    spi->bits_per_word = 8;
    spi_setup(spi);

    /* 读取芯片ID */
    id = spi_flash_read_id(flash);
    if (id < 0)
        return id;

    /* 配置MTD */
    flash->mtd.name = "spi-flash";
    flash->mtd.type = MTD_NORFLASH;
    flash->mtd.size = 4 * 1024 * 1024;  /* 4MB */
    flash->mtd.erasesize = 4096;
    flash->mtd._read = spi_flash_read;
    flash->mtd.owner = THIS_MODULE;

    return mtd_device_register(&flash->mtd, NULL, 0);
}

static const struct of_device_id spi_flash_of_match[] = {
    { .compatible = "vendor,spi-flash" },
    { /* sentinel */ }
};

static struct spi_driver spi_flash_driver = {
    .driver = {
        .name = "spi-flash",
        .of_match_table = spi_flash_of_match,
    },
    .probe = spi_flash_probe,
};
module_spi_driver(spi_flash_driver);
MODULE_LICENSE("GPL");
```

## I2C vs SPI对比

| 特性 | I2C | SPI |
|------|-----|-----|
| **信号线** | 2线 (SCL+SDA) | 4线 (MOSI+MISO+SCLK+CS) |
| **速度** | 100K/400K/1M/3.4MHz | 1-100MHz |
| **寻址** | 7/10位地址 | 片选线选择 |
| **全双工** | 半双工 | 全双工 |
| **多主机** | 支持 | 不支持 |
| **从设备数** | 理论127+ | 受片选线数量限制 |
| **适用场景** | 低速传感器、EEPROM | 高速ADC、Flash、显示 |

## 无人机应用

```dts
/* 无人机传感器I2C/SPI设备树 */
&i2c1 {
    clock-frequency = <400000>;
    status = "okay";

    /* MPU6050 IMU */
    imu@68 {
        compatible = "invensense,mpu6050";
        reg = <0x68>;
        interrupt-parent = <&gpio5>;
        interrupts = <12 IRQ_TYPE_EDGE_RISING>;
    };

    /* HMC5883L 磁力计 */
    mag@1e {
        compatible = "honeywell,hmc5883l";
        reg = <0x1e>;
    };

    /* BMP280 气压计 */
    baro@76 {
        compatible = "bosch,bmp280";
        reg = <0x76>;
    };
};

&spi1 {
    status = "okay";

    /* 电调通信SPI */
    esc@0 {
        compatible = "vendor,esc-controller";
        reg = <0>;
        spi-max-frequency = <1000000>;
        spi-cpol;
        spi-cpha;
    };
};
```

## 关键资源

- [I2C子系统文档](https://www.kernel.org/doc/html/latest/driver-api/i2c.html)
- [SPI子系统文档](https://www.kernel.org/doc/html/latest/driver-api/spi.html)
- [I2C设备树绑定](https://www.kernel.org/doc/html/latest/devicetree/bindings/i2c/)
- [SPI设备树绑定](https://www.kernel.org/doc/html/latest/devicetree/bindings/spi/)

## 延伸阅读

- [Linux驱动模型](./01-Linux驱动模型.md) - 总线-设备-驱动模型
- [Platform驱动框架](./04-Platform驱动框架.md) - Platform驱动详解
- [设备树Device Tree](../04-嵌入式Linux/06-设备树Device-Tree.md) - 硬件描述
- [GPIO与中断子系统](./06-GPIO与中断子系统.md) - GPIO中断处理

## 思考题

1. I2C子系统中`i2c_adapter`和`i2c_client`的关系是什么？一个adapter可以连接多少个client？
2. SPI的四种模式（CPOL/CPHA组合）分别对应什么时序？如何在驱动中配置？
3. 为什么无人机的IMU（如MPU6050）通常使用I2C而不是SPI通信？

<details>
<summary>参考答案</summary>

1. `i2c_adapter`代表I2C控制器（硬件），`i2c_client`代表挂在该控制器上的I2C设备。一个adapter通过不同的设备地址可以连接多个client（最多127个7位地址设备）。adapter驱动负责底层硬件操作（生成时序），client驱动负责设备特定逻辑（如读取传感器数据）。i2c_core负责匹配client和driver。

2. SPI模式：(0) CPOL=0,CPHA=0：空闲低电平，第一个边沿采样；(1) CPOL=0,CPHA=1：空闲低电平，第二个边沿采样；(2) CPOL=1,CPHA=0：空闲高电平，第一个边沿采样；(3) CPOL=1,CPHA=1：空闲高电平，第二个边沿采样。在spi_device中设置spi->mode = SPI_MODE_x，或在设备树中指定spi-cpol和spi-cpha属性。

3. 实际上很多无人机IMU（如BMI270、ICM-42688）优先使用SPI，因为速度更快（几MHz vs 400kHz）。MPU6050使用I2C的原因：(1)引脚少（只需2线）；(2)原型开发简单；(3)MPU6050的I2C速度足够（400kHz满足1kHz采样率）。量产飞控板通常使用SPI连接IMU以获得更低延迟和更高采样率。

</details>
