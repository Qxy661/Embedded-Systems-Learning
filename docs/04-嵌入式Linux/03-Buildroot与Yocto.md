# Buildroot与Yocto

> 预计阅读：20 分钟 | 前置知识：Linux基础、Makefile、交叉编译概念

---

## 为什么需要构建系统

从零构建一个完整的嵌入式Linux系统需要：交叉编译工具链、Bootloader、Linux内核、根文件系统（含数百个软件包）。手动管理这些组件极其复杂，构建系统自动化了整个过程。

```mermaid
graph TB
    subgraph "构建系统的作用"
        SRC["源代码<br/>U-Boot / Kernel / Packages"]
        BUILD["构建系统<br/>Buildroot / Yocto"]
        OUT["输出产物"]
        OUT --> BINS["交叉工具链"]
        OUT --> BOOT2["U-Boot镜像"]
        OUT --> IMAGE["内核镜像 zImage"]
        OUT --> ROOTFS["根文件系统<br/>rootfs.tar / sdcard.img"]
        BUILD --> OUT
        SRC --> BUILD
    end
```

## Buildroot概述

Buildroot是一个简单、高效的嵌入式Linux构建系统，基于Makefile和Kconfig。

### 核心特点

- **简洁**：单个Makefile驱动，代码量约20万行
- **快速**：完整构建通常30分钟-2小时
- **易学**：Kconfig配置界面，与Linux内核配置类似
- **输出**：工具链 + Bootloader + Kernel + Rootfs

### Buildroot工作流程

```mermaid
graph LR
    subgraph "Buildroot构建流程"
        DEFCONFIG["加载配置<br/>make xxx_defconfig"]
        MENU["配置选项<br/>make menuconfig"]
        BUILD_BR["构建<br/>make"]
        DL["下载源码<br/>dl/"]
        BUILD_PKG["编译软件包<br/>output/build/"]
        STAGING["staging目录<br/>交叉编译头文件/库"]
        TARGET["target目录<br/>根文件系统内容"]
        IMAGES["生成镜像<br/>output/images/"]
    end

    DEFCONFIG --> MENU
    MENU --> BUILD_BR
    BUILD_BR --> DL
    DL --> BUILD_PKG
    BUILD_PKG --> STAGING
    BUILD_PKG --> TARGET
    TARGET --> IMAGES
```

### Buildroot实战：构建最小Linux系统

```bash
# 1. 获取Buildroot
git clone https://github.com/buildroot/buildroot.git
cd buildroot
git checkout 2024.02  # 使用LTS版本

# 2. 选择默认配置（以Raspberry Pi 4为例）
make raspberrypi4_64_defconfig

# 3. 自定义配置（可选）
make menuconfig
# → Toolchain: 选择GCC版本
# → System configuration: 设置root密码、hostname
# → Target packages: 添加需要的软件包
# → Filesystem images: 选择文件系统格式

# 4. 开始构建
make -j$(nproc)

# 5. 输出产物
ls output/images/
# boot.vfat  rootfs.ext4  rootfs.tar  sdcard.img  zImage  bcm2711-rpi-4-b.dtb

# 6. 烧录到SD卡
sudo dd if=output/images/sdcard.img of=/dev/sdX bs=4M status=progress
```

### Buildroot目录结构

```
buildroot/
├── arch/            # 架构相关配置
├── board/           # 板级支持文件
├── boot/            # Bootloader包定义
├── configs/         # defconfig文件
├── dl/              # 下载的源码包
├── docs/            # 文档
├── fs/              # 文件系统框架
├── linux/           # Linux内核配置片段
├── package/         # 所有软件包定义
│   ├── package-a/
│   │   ├── package-a.mk      # 构建规则
│   │   └── package-a.hash    # 源码校验
│   └── ...
├── support/         # 构建脚本和工具
├── system/          # 系统级骨架文件
├── toolchain/       # 工具链包定义
├── Makefile         # 顶层Makefile
└── Config.in        # 顶层Kconfig
```

### 添加自定义软件包

```makefile
# package/myapp/myapp.mk
MYAPP_VERSION = 1.0.0
MYAPP_SITE = $(call github,myorg,myapp,v$(MYAPP_VERSION))
MYAPP_LICENSE = MIT
MYAPP_DEPENDENCIES = libopenssl zlib

define MYAPP_BUILD_CMDS
    $(MAKE) $(TARGET_CONFIGURE_OPTS) -C $(@D)
endef

define MYAPP_INSTALL_TARGET_CMDS
    $(INSTALL) -D -m 0755 $(@D)/myapp $(TARGET_DIR)/usr/bin/myapp
    $(INSTALL) -D -m 0644 $(@D)/myapp.conf $(TARGET_DIR)/etc/myapp.conf
endef

$(eval $(generic-package))
```

## Yocto概述

Yocto Project是一个开源协作项目，提供模板、工具和方法来创建嵌入式Linux系统。

### 核心特点

- **强大**：支持数千个软件包，企业级功能
- **灵活**：Layer机制，高度可定制
- **可扩展**：支持多种架构和板级
- **标准化**：OpenEmbedded构建框架

### Yocto工作流程

```mermaid
graph LR
    subgraph "Yocto构建流程"
        RECIPE["Recipe文件<br/>*.bb"]
        CLASS["Class文件<br/>*.bbclass"]
        LAYER["Layer层<br/>meta-xxx"]
        BITBAKE["BitBake<br/>构建引擎"]
        CACHE["sstate-cache<br/>共享状态缓存"]
        DEPLOY["deploy<br/>输出镜像"]
    end

    RECIPE --> BITBAKE
    CLASS --> BITBAKE
    LAYER --> BITBAKE
    BITBAKE --> CACHE
    CACHE --> DEPLOY
```

### Yocto核心概念

| 概念 | 说明 | 示例 |
|------|------|------|
| **Recipe (.bb)** | 软件包构建规则 | `hello_1.0.bb` |
| **Layer** | Recipe的逻辑分组 | `meta-raspberrypi` |
| **BitBake** | 构建引擎，解析Recipe | `bitbake core-image-minimal` |
| **Image** | 根文件系统镜像定义 | `core-image-minimal` |
| **Machine** | 目标硬件配置 | `raspberrypi4-64` |
| **DISTRO** | 发行版配置 | `poky` |
| **sstate** | 共享状态缓存，加速重建 | `sstate-cache/` |

### Yocto实战：构建最小镜像

```bash
# 1. 获取Poky（Yocto参考发行版）
git clone -b kirkstone git://git.yoctoproject.org/poky.git
cd poky

# 2. 初始化构建环境
source oe-init-build-env build

# 3. 配置（编辑conf/local.conf）
cat >> conf/local.conf << 'EOF'
MACHINE = "qemux86-64"
DISTRO = "poky"
PACKAGE_CLASSES = "package_rpm"
EOF

# 4. 构建最小镜像
bitbake core-image-minimal

# 5. 在QEMU中运行
runqemu qemux86-64
```

### Recipe示例

```python
# meta-custom/recipes-app/myapp/myapp_1.0.bb
SUMMARY = "My Custom Application"
DESCRIPTION = "A custom embedded application for UAV control"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://LICENSE;md5=xxx"

SRC_URI = "git://github.com/myorg/myapp.git;protocol=https;branch=main"
SRCREV = "a1b2c3d4e5f6"
S = "${WORKDIR}/git"

DEPENDS = "openssl zlib"
RDEPENDS:${PN} = "bash"

inherit cmake

EXTRA_OECMAKE = "-DCMAKE_BUILD_TYPE=Release"

do_install:append() {
    install -d ${D}${sysconfdir}
    install -m 0644 ${S}/config/myapp.conf ${D}${sysconfdir}/
}
```

## Buildroot vs Yocto对比

| 特性 | Buildroot | Yocto |
|------|-----------|-------|
| **学习曲线** | 低（Kconfig） | 高（Python/BitBake） |
| **构建速度** | 快（30分钟-2小时） | 慢（2-8小时首次） |
| **配置方式** | Kconfig (menuconfig) | Recipe + conf文件 |
| **包管理** | 简单，无运行时包管理 | 支持rpm/deb/ipk |
| **Layer机制** | 无 | 有，支持叠加定制 |
| **SDK生成** | 简单 | 完善，可分发SDK |
| **社区规模** | 中等 | 大（Yocto联盟） |
| **代码量** | ~20万行 | ~100万行+ |
| **增量构建** | 有限 | 强大（sstate） |
| **适用项目** | 中小型、原型 | 大型、产品级 |
| **企业采用** | 中小企业 | Intel/NXP/TI/高通 |
| **长期维护** | 需自行管理 | LTS版本支持 |

## 如何选择

```mermaid
graph TD
    START["选择构建系统"] --> Q1{"团队规模?"}
    Q1 -->|"1-5人"| Q2{"需要包管理?"}
    Q1 -->|"10人以上"| YOCTO["选择Yocto"]
    Q2 -->|"不需要"| BUILDROOT["选择Buildroot"]
    Q2 -->|"需要deb/rpm"| YOCTO
    Q1 -->|"5-10人"| Q3{"项目复杂度?"}
    Q3 -->|"单板单产品"| BUILDROOT
    Q3 -->|"多板多变体"| YOCTO

    style BUILDROOT fill:#4CAF50,color:#fff
    style YOCTO fill:#2196F3,color:#fff
```

### 选择Buildroot的场景
- 快速原型开发
- 小团队（<5人）
- 单一硬件平台
- 不需要运行时包管理
- 学习嵌入式Linux入门

### 选择Yocto的场景
- 产品级系统开发
- 大团队协作
- 多硬件平台支持
- 需要增量构建和SDK分发
- 芯片厂商BSP通常基于Yocto

## 无人机应用

无人机系统通常需要精简的Linux镜像，Buildroot是常见选择：

```bash
# 为无人机伴随计算机构建定制Linux
make menuconfig
# → Target packages → Networking applications
#   → [*] openssh
#   → [*] mosquitto (MQTT broker)
# → Target packages → Libraries
#   → [*] opencv
#   → [*] protobuf
# → Target packages → Interpreter languages
#   → [*] python3

# 构建
make -j$(nproc)

# 输出: 包含OpenCV和MQTT的最小Linux系统
# 镜像大小通常 < 512MB
```

## 关键资源

- [Buildroot官方文档](https://buildroot.org/downloads/manual/manual.html)
- [Yocto Project文档](https://docs.yoctoproject.org/)
- [Embedded Linux Conference演讲](https://elinux.org/Events)
- [Bootlin培训材料](https://bootlin.com/training/)

## 延伸阅读

- [交叉编译与工具链](./02-交叉编译与工具链.md) - 工具链基础
- [U-Boot引导加载](./04-U-Boot引导加载.md) - Bootloader集成
- [Linux内核基础](./05-Linux内核基础.md) - 内核配置与编译
- [设备树Device Tree](./06-设备树Device-Tree.md) - 硬件描述

## 思考题

1. Buildroot的`make menuconfig`和Yocto的`local.conf`配置方式各有什么优缺点？
2. 如果你的产品需要OTA（空中升级）功能，Buildroot和Yocto分别如何支持？
3. 解释Yocto的Layer机制如何实现"在不修改原始Recipe的情况下定制系统"。

<details>
<summary>参考答案</summary>

1. Buildroot的menuconfig：优点是直观、可视化、依赖自动处理；缺点是难以版本控制（.config是二进制格式）、定制灵活性有限。Yocto的local.conf + Recipe：优点是纯文本、易版本控制、支持精细定制；缺点是学习曲线陡峭、语法复杂。Buildroot适合快速配置，Yocto适合需要精细控制的产品。

2. Buildroot：需要自行集成SWUpdate或RAUC等OTA框架，手动配置双分区方案。Yocto：meta-swupdate层提供完整的OTA支持，支持全量和增量升级，有成熟的A/B分区方案。Yocto的OTA支持更成熟，适合产品级OTA需求。

3. Yocto的Layer机制允许在高层Layer中覆盖低层Layer的Recipe。例如meta-raspberrypi定义了默认内核配置，用户可以在meta-custom中通过`FILESEXTRAPATHS`追加配置片段，或通过`.bbappend`文件修改编译选项，无需复制或修改原始Recipe。这实现了关注点分离和代码复用。

</details>
