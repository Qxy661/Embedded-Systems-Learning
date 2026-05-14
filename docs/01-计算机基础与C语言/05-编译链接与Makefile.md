# 编译链接与 Makefile

> 预计阅读：20 分钟 | 前置知识：C 语言基础、命令行基本操作

---

## 编译流水线

C 代码从源文件到可执行的二进制文件，需要经过四个阶段。

### 完整流水线图

```mermaid
graph LR
    subgraph 输入
        SRC["main.c<br/>源代码"]
        HDR["header.h<br/>头文件"]
    end

    subgraph 阶段1["预处理 Preprocessor"]
        P["展开 #include<br/>替换 #define<br/>处理 #if/#endif"]
    end

    subgraph 阶段2["编译 Compiler"]
        C["词法分析<br/>语法分析<br/>语义分析<br/>代码优化<br/>生成汇编"]
    end

    subgraph 阶段3["汇编 Assembler"]
        A["汇编 → 机器码<br/>生成 .o 目标文件"]
    end

    subgraph 阶段4["链接 Linker"]
        L["符号解析<br/>地址重定位<br/>合并段<br/>生成 ELF/hex"]
    end

    subgraph 输出
        ELF["main.elf<br/>ELF 可执行文件"]
        HEX["main.hex<br/>烧录用文件"]
    end

    SRC --> P
    HDR --> P
    P -->|"main.i"| C
    C -->|"main.s"| A
    A -->|"main.o"| L
    L --> ELF
    ELF --> HEX

    style P fill:#FF9800,color:#fff
    style C fill:#4CAF50,color:#fff
    style A fill:#2196F3,color:#fff
    style L fill:#9C27B0,color:#fff
```

### 各阶段详解

#### 阶段 1：预处理（Preprocessor）

```c
/* main.c 原始代码 */
#include <stdint.h>
#define LED_PIN  5
#define SET_BIT(reg, bit)  ((reg) |= (1 << (bit)))

void led_on(void) {
    SET_BIT(GPIOA_ODR, LED_PIN);
}
```

```bash
# 查看预处理结果
arm-none-eabi-gcc -E main.c -o main.i
```

预处理后的结果会包含 `<stdint.h>` 的全部内容，宏被展开：

```c
/* 预处理后（简化） */
typedef unsigned int uint32_t;
/* ... stdint.h 的所有内容 ... */

void led_on(void) {
    ((GPIOA_ODR) |= (1 << (5)));
}
```

#### 阶段 2：编译（Compiler）

```bash
# 查看生成的汇编代码
arm-none-eabi-gcc -S main.c -mcpu=cortex-m4 -mthumb -O2 -o main.s
```

```asm
; ARM Thumb-2 汇编输出（简化）
led_on:
    LDR     R0, =GPIOA_ODR      ; 加载 GPIOA_ODR 地址
    LDR     R1, [R0]             ; 读取寄存器值
    ORR     R1, R1, #32          ; 设置 bit 5 (1 << 5 = 32)
    STR     R1, [R0]             ; 写回寄存器
    BX      LR                   ; 返回
```

#### 阶段 3：汇编（Assembler）

```bash
# 生成目标文件
arm-none-eabi-as main.s -o main.o
# 或者一步到位
arm-none-eabi-gcc -c main.c -o main.o
```

`.o` 文件是 ELF 格式的目标文件，包含机器码但地址尚未确定。

#### 阶段 4：链接（Linker）

```bash
# 链接多个目标文件
arm-none-eabi-ld main.o startup.o -T linker_script.ld -o main.elf
# 或使用 gcc 驱动
arm-none-eabi-gcc main.o startup.o -T linker_script.ld -nostdlib -o main.elf
```

---

## 目标文件的段（Sections）

### 常见段说明

```mermaid
graph TB
    subgraph 目标文件 sections
        TEXT[".text<br/>程序机器码<br/>只读，存放在 Flash"]
        RODATA[".rodata<br/>只读数据<br/>const 变量、字符串常量"]
        DATA[".data<br/>已初始化全局变量<br/>初始值存 Flash，运行时在 SRAM"]
        BSS[".bss<br/>未初始化全局变量<br/>启动时清零，在 SRAM"]
        SYMTAB[".symtab<br/>符号表<br/>调试信息"]
    end

    style TEXT fill:#FF5722,color:#fff
    style RODATA fill:#FF9800,color:#fff
    style DATA fill:#4CAF50,color:#fff
    style BSS fill:#2196F3,color:#fff
    style SYMTAB fill:#9E9E9E,color:#fff
```

### 查看段信息

```bash
# 查看各段大小
arm-none-eabi-size main.elf
# 输出示例：
#    text    data     bss     dec     hex  filename
#    1234      20     512    1766     6e6  main.elf

# 查看详细的段信息
arm-none-eabi-objdump -h main.elf

# 查看符号表
arm-none-eabi-nm main.elf

# 反汇编
arm-none-eabi-objdump -d main.elf
```

### 各段大小对嵌入式系统的影响

| 段 | 存储位置 | 影响的资源 | 典型约束 |
|-----|---------|-----------|---------|
| `.text` | Flash | Flash 容量 | 128KB - 2MB |
| `.rodata` | Flash | Flash 容量 | 与 .text 共享 |
| `.data` | Flash + SRAM | Flash + RAM | Flash 存初始值，SRAM 运行时 |
| `.bss` | SRAM | RAM 容量 | 通常 64KB - 512KB |

---

## 链接脚本（Linker Script）

链接脚本告诉链接器如何将各个段放置到目标芯片的内存中。

### 完整链接脚本示例

```ld
/* STM32F407 链接脚本 */

/* 入口点 */
ENTRY(Reset_Handler)

/* 最小堆栈大小 */
_Min_Heap_Size  = 0x200;   /* 512 字节 */
_Min_Stack_Size = 0x400;   /* 1024 字节 */

/* 内存区域定义 */
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 1024K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
    CCMRAM(rwx) : ORIGIN = 0x10000000, LENGTH = 64K
}

/* 段定义 */
SECTIONS
{
    /* 中断向量表 - 必须在 Flash 起始位置 */
    .isr_vector :
    {
        . = ALIGN(4);
        KEEP(*(.isr_vector))
        . = ALIGN(4);
    } >FLASH

    /* 程序代码 */
    .text :
    {
        . = ALIGN(4);
        *(.text)
        *(.text*)
        *(.glue_7)         /* ARM/Thumb 互操作胶合代码 */
        *(.glue_7t)
        KEEP(*(.init))
        KEEP(*(.fini))
        . = ALIGN(4);
        _etext = .;
    } >FLASH

    /* 只读数据 */
    .rodata :
    {
        . = ALIGN(4);
        *(.rodata)
        *(.rodata*)
        . = ALIGN(4);
    } >FLASH

    /* ARM 异常展开表 */
    .ARM.extab :
    {
        *(.ARM.extab* .gnu.linkonce.armextab.*)
    } >FLASH

    .ARM :
    {
        __exidx_start = .;
        *(.ARM.exidx*)
        __exidx_end = .;
    } >FLASH

    /* 已初始化全局变量 - 初始值在 Flash，运行时复制到 RAM */
    _sidata = LOADADDR(.data);

    .data :
    {
        . = ALIGN(4);
        _sdata = .;
        *(.data)
        *(.data*)
        . = ALIGN(4);
        _edata = .;
    } >RAM AT> FLASH

    /* 未初始化全局变量 - 启动时清零 */
    .bss :
    {
        . = ALIGN(4);
        _sbss = .;
        __bss_start__ = _sbss;
        *(.bss)
        *(.bss*)
        *(COMMON)
        . = ALIGN(4);
        _ebss = .;
        __bss_end__ = _ebss;
    } >RAM

    /* 堆区域 */
    ._user_heap_stack :
    {
        . = ALIGN(8);
        PROVIDE(end = .);
        PROVIDE(_end = .);
        . = . + _Min_Heap_Size;
        . = . + _Min_Stack_Size;
        . = ALIGN(8);
    } >RAM

    /* 删除调试信息以减小文件大小 */
    /DISCARD/ :
    {
        libc.a(*)
        libm.a(*)
        libgcc.a(*)
    }

    .ARM.attributes 0 : { *(.ARM.attributes) }
}
```

### 启动代码中的段初始化

```c
/* startup_stm32f407.c - 启动代码（简化版） */

extern uint32_t _sidata;   /* .data 初始值在 Flash 中的起始地址 */
extern uint32_t _sdata;    /* .data 在 RAM 中的起始地址 */
extern uint32_t _edata;    /* .data 在 RAM 中的结束地址 */
extern uint32_t _sbss;     /* .bss 起始地址 */
extern uint32_t _ebss;     /* .bss 结束地址 */

void Reset_Handler(void)
{
    uint32_t *src, *dst;

    /* 1. 将 .data 段从 Flash 复制到 SRAM */
    src = &_sidata;
    dst = &_sdata;
    while (dst < &_edata) {
        *dst++ = *src++;
    }

    /* 2. 将 .bss 段清零 */
    dst = &_sbss;
    while (dst < &_ebss) {
        *dst++ = 0;
    }

    /* 3. 调用 SystemInit 配置时钟 */
    SystemInit();

    /* 4. 调用 main 函数 */
    main();

    /* 5. main 不应返回，如果返回则死循环 */
    while (1);
}
```

---

## Makefile 详解

### 基础 Makefile

```makefile
# ============================================================
# STM32F407 嵌入式项目 Makefile
# ============================================================

# 工具链前缀
PREFIX  = arm-none-eabi-
CC      = $(PREFIX)gcc
AS      = $(PREFIX)gcc -x assembler-with-cpp
LD      = $(PREFIX)gcc
OBJCOPY = $(PREFIX)objcopy
OBJDUMP = $(PREFIX)objdump
SIZE    = $(PREFIX)size

# 目标芯片
TARGET  = stm32f407vgt6
CPU     = -mcpu=cortex-m4
FPU     = -mfpu=fpv4-sp-d16
FLOAT   = -mfloat-abi=hard
MCU     = $(CPU) -mthumb $(FPU) $(FLOAT)

# 编译选项
CFLAGS  = $(MCU)
CFLAGS += -Wall -Wextra -Wshadow
CFLAGS += -fdata-sections -ffunction-sections
CFLAGS += -std=c11
CFLAGS += -O2
CFLAGS += -g3
CFLAGS += -DSTM32F407xx

# 头文件路径
CFLAGS += -I./include
CFLAGS += -I./CMSIS/Include
CFLAGS += -I./STM32F4xx_HAL_Driver/Inc

# 链接选项
LDSCRIPT = linker_script.ld
LDFLAGS  = $(MCU)
LDFLAGS += -T$(LDSCRIPT)
LDFLAGS += -Wl,--gc-sections
LDFLAGS += -Wl,-Map=$(BUILD_DIR)/$(TARGET).map
LDFLAGS += --specs=nano.specs
LDFLAGS += --specs=nosys.specs
LDFLAGS += -lc -lm -lnosys

# 构建目录
BUILD_DIR = build

# 源文件
C_SOURCES  = src/main.c
C_SOURCES += src/system_stm32f4xx.c
C_SOURCES += src/stm32f4xx_it.c
C_SOURCES += src/uart_driver.c
C_SOURCES += src/gpio_driver.c

ASM_SOURCES = startup/startup_stm32f407xx.s

# 目标文件列表
OBJECTS  = $(addprefix $(BUILD_DIR)/,$(notdir $(C_SOURCES:.c=.o)))
OBJECTS += $(addprefix $(BUILD_DIR)/,$(notdir $(ASM_SOURCES:.s=.o)))

# 目标文件名
ELF = $(BUILD_DIR)/$(TARGET).elf
HEX = $(BUILD_DIR)/$(TARGET).hex
BIN = $(BUILD_DIR)/$(TARGET).bin

# ============================================================
# 规则
# ============================================================

.PHONY: all clean flash size

all: $(ELF) $(HEX) $(BIN) size

# 编译 C 源文件
$(BUILD_DIR)/%.o: %.c | $(BUILD_DIR)
	$(CC) $(CFLAGS) -c $< -o $@

# 编译汇编源文件
$(BUILD_DIR)/%.o: %.s | $(BUILD_DIR)
	$(AS) $(CFLAGS) -c $< -o $@

# 链接
$(ELF): $(OBJECTS)
	$(LD) $(OBJECTS) $(LDFLAGS) -o $@
	@echo "Linking complete: $@"

# 生成 HEX 文件
$(HEX): $(ELF)
	$(OBJCOPY) -O ihex $< $@

# 生成 BIN 文件
$(BIN): $(ELF)
	$(OBJCOPY) -O binary $< $@

# 创建构建目录
$(BUILD_DIR):
	mkdir -p $@

# 显示固件大小
size: $(ELF)
	$(SIZE) $<

# 烧录（使用 OpenOCD）
flash: $(BIN)
	openocd -f interface/stlink.cfg -f target/stm32f4x.cfg \
		-c "program $(BIN) 0x08000000 verify reset exit"

# 清理
clean:
	rm -rf $(BUILD_DIR)

# 反汇编
disasm: $(ELF)
	$(OBJDUMP) -d -S $< > $(BUILD_DIR)/$(TARGET).dis
```

### Makefile 模式规则解释

```makefile
# 模式规则：将 .c 文件编译为 .o 文件
# $<  = 第一个依赖（.c 文件）
# $@  = 目标（.o 文件）
$(BUILD_DIR)/%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# 自动变量说明：
# $@  目标文件名
# $<  第一个依赖文件名
# $^  所有依赖文件名（去重）
# $?  比目标新的依赖文件
# $*  模式匹配的词干（% 匹配的部分）
```

---

## CMake for Embedded

现代嵌入式项目越来越多地使用 CMake 替代手写 Makefile。

```cmake
# CMakeLists.txt - STM32F407 项目

cmake_minimum_required(VERSION 3.20)

# 交叉编译工具链设置
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)
set(CMAKE_C_COMPILER arm-none-eabi-gcc)
set(CMAKE_ASM_COMPILER arm-none-eabi-gcc)
set(CMAKE_OBJCOPY arm-none-eabi-objcopy)
set(CMAKE_SIZE arm-none-eabi-size)

# 禁用编译器测试（交叉编译时必需）
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)

project(STM32F407_Project C ASM)

# MCU 编译选项
set(MCU_FLAGS "-mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard")
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${MCU_FLAGS} -Wall -O2 -g3 -DSTM32F407xx")
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fdata-sections -ffunction-sections")
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} ${MCU_FLAGS}")
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -T${CMAKE_SOURCE_DIR}/linker_script.ld")
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -Wl,--gc-sections --specs=nano.specs")

# 源文件
set(SOURCES
    src/main.c
    src/system_stm32f4xx.c
    src/uart_driver.c
    src/gpio_driver.c
    startup/startup_stm32f407xx.s
)

# 头文件路径
include_directories(
    include
    CMSIS/Include
    STM32F4xx_HAL_Driver/Inc
)

# 生成 ELF
add_executable(${PROJECT_NAME}.elf ${SOURCES})

# 生成 HEX 和 BIN
add_custom_command(TARGET ${PROJECT_NAME}.elf POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O ihex $<TARGET_FILE:${PROJECT_NAME}.elf> ${PROJECT_NAME}.hex
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:${PROJECT_NAME}.elf> ${PROJECT_NAME}.bin
    COMMAND ${CMAKE_SIZE} $<TARGET_FILE:${PROJECT_NAME}.elf>
    COMMENT "Generating HEX and BIN files"
)
```

---

## 从源码到烧录的完整流程

```mermaid
graph TB
    subgraph 开发阶段
        A["编写 C 源码<br/>main.c, driver.c"]
        B["编写头文件<br/>driver.h"]
        C["编写链接脚本<br/>linker_script.ld"]
        D["编写 Makefile<br/>或 CMakeLists.txt"]
    end

    subgraph 编译阶段
        E["make / cmake --build"]
        F["预处理 → 编译 → 汇编 → 链接"]
        G["生成 main.elf"]
    end

    subgraph 分析阶段
        H["arm-none-eabi-size<br/>检查固件大小"]
        I["arm-none-eabi-objdump<br/>反汇编分析"]
    end

    subgraph 烧录阶段
        J["ST-Link / J-Link 连接"]
        K["OpenOCD / STM32CubeProgrammer"]
        L["写入 Flash 并运行"]
    end

    A --> E
    B --> E
    C --> E
    D --> E
    E --> F
    F --> G
    G --> H
    G --> I
    G --> J
    J --> K
    K --> L

    style E fill:#4CAF50,color:#fff
    style G fill:#2196F3,color:#fff
    style L fill:#FF9800,color:#fff
```

---

## 关键资源

- [GNU Make Manual](https://www.gnu.org/software/make/manual/)
- [CMake Documentation](https://cmake.org/cmake/help/latest/)
- [ARM GCC Toolchain Downloads](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm)
- [STM32CubeF4 HAL 库](https://github.com/STMicroelectronics/STM32CubeF4)

## 延伸阅读

- [01-C语言在嵌入式中的核心地位](./01-C语言在嵌入式中的核心地位.md) — C 语言基础
- [06-计算机体系结构基础](./06-计算机体系结构基础.md) — 理解内存层次结构
- Part 02 中的 CMSIS 标准与 HAL 库 — 了解代码生成工具

## 思考题

1. 为什么嵌入式链接脚本中 `.isr_vector` 段必须放在 Flash 的起始地址（0x08000000）？
2. 使用 `-ffunction-sections` 和 `-fdata-sections` 编译选项，配合 `--gc-sections` 链接选项，能减小最终固件大小的原理是什么？
3. `.data` 段和 `.bss` 段有什么区别？为什么 `.data` 段既占用 Flash 又占用 RAM？

<details>
<summary>参考答案</summary>

1. ARM Cortex-M 处理器上电后，硬件会从地址 0x00000000（映射到 Flash 的 0x08000000）读取初始栈指针，从 0x00000004 读取复位向量（Reset_Handler 地址）。如果中断向量表不在 Flash 起始位置，处理器将无法找到正确的中断处理函数，导致 HardFault。

2. 默认情况下，编译器将整个源文件的代码放在一个 `.text` 段中。使用 `-ffunction-sections` 后，每个函数被放入独立的 `.text.func_name` 段。链接时 `--gc-sections` 会分析符号引用关系，删除所有未被引用的函数和数据段，从而消除未使用的代码，减小固件体积。

3. `.data` 段存储已初始化的全局变量（如 `int counter = 100`），其初始值需要永久保存在 Flash 中（通过 `_sidata` 标记），启动时复制到 SRAM 运行。`.bss` 段存储未初始化的全局变量（如 `int buffer[256]`），由于 C 标准保证未初始化全局变量为 0，只需在启动时将 SRAM 对应区域清零，无需在 Flash 中存储初始值（都是 0），因此只占用 RAM。

</details>
