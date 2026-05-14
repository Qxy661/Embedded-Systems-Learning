# CMSIS-NN 与边缘推理

> 预计阅读：14 分钟 | 前置知识：ARM Cortex-M 架构、TinyML 概述

---

## 1. CMSIS-NN 概述

CMSIS-NN (Cortex Microcontroller Software Interface Standard - Neural Networks) 是 ARM 官方提供的神经网络优化库，专为 Cortex-M 系列处理器提供高效的 NN 推理内核。

```
CMSIS-NN 的价值:

  未优化的 TFLite Micro:    500 ms / 推理
  使用 CMSIS-NN 加速后:      50 ms / 推理
                            ─────────────
  性能提升:                  10x 加速!
  功耗降低:                  ~90%
```

---

## 2. CMSIS-NN 架构

```mermaid
graph TB
    subgraph "CMSIS-NN 优化栈"
        APP["应用层<br/>TFLM / 用户代码"]
        NN["CMSIS-NN 算子库<br/>优化的 NN 内核"]
        DSP["CMSIS-DSP<br/>信号处理加速"]
        CORE["ARM Cortex-M<br/>SIMD / DSP 指令"]
    end

    APP --> NN
    NN --> DSP
    NN --> CORE

    subgraph "优化技术"
        O1["SIMD 并行<br/>4x INT8 并行计算"]
        O2["循环展开<br/>减少分支开销"]
        O3["内存对齐<br/>优化缓存访问"]
        O4["DSP 指令<br/>SMLAD/SMUAD"]
    end

    CORE --> O1 & O2 & O3 & O4

    style NN fill:#27ae60,stroke:#333,color:#fff
    style CORE fill:#e74c3c,stroke:#333,color:#fff
```

### 2.1 支持的算子

| 算子 | 函数 | INT8 | INT16 | 说明 |
|------|------|------|-------|------|
| 卷积 | `arm_convolve_s8` | Y | Y | 2D 卷积 |
| 深度可分离卷积 | `arm_depthwise_conv_s8` | Y | - | MobileNet 核心 |
| 全连接 | `arm_fully_connected_s8` | Y | Y | Dense 层 |
| 池化 | `arm_avgpool_s8` / `arm_max_pool_s8` | Y | - | 降采样 |
| Softmax | `arm_softmax_s8` | Y | - | 分类输出 |
| ReLU | `arm_relu6_s8` | Y | - | 激活函数 |
| Add | `arm_elementwise_add_s8` | Y | - | 残差连接 |
| 矩阵乘法 | `arm_mat_mult_s8` | Y | - | 核心运算 |

---

## 3. 量化详解

### 3.1 量化原理

```
浮点到定点的映射:

  real_value = (quantized_value - zero_point) × scale

  示例: 将 [-1.0, 1.0] 映射到 [-128, 127]

  scale = (1.0 - (-1.0)) / (127 - (-128)) = 2.0 / 255 ≈ 0.00784
  zero_point = -128 - (-1.0 / 0.00784) ≈ 0

  因此:
    real 0.5  → q = round(0.5 / 0.00784) + 0 = 64
    real -0.3 → q = round(-0.3 / 0.00784) + 0 = -38
```

### 3.2 对称量化 vs 非对称量化

```mermaid
graph LR
    subgraph "对称量化 (Symmetric)"
        S1["zero_point = 0"]
        S2["范围: [-127, 127]"]
        S3["更简单、更快"]
        S4["适合: 权重"]
    end

    subgraph "非对称量化 (Asymmetric)"
        A1["zero_point ≠ 0"]
        A2["范围: [-128, 127]"]
        A3["更精确"]
        A4["适合: 激活值 (ReLU)"]
    end
```

### 3.3 逐通道量化 (Per-Channel Quantization)

```
逐层量化 (Per-Tensor):
  整个权重张量使用同一个 scale
  → 精度较低，但计算简单

逐通道量化 (Per-Channel):
  每个输出通道使用独立的 scale
  → 精度更高，推荐用于卷积层

  示例: Conv2D 输出 32 通道
  → 32 个 scale 值，每个通道独立量化
```

```c
/* CMSIS-NN 逐通道量化配置 */
arm_convolve_wrapper_s8(
    &ctx,
    &conv_params,
    &quant_params,    /* 包含每个通道的 scale 和 offset */
    input_dims,
    input_data,
    filter_dims,
    filter_data,      /* INT8 权重 */
    bias_dims,
    bias_data,        /* INT32 偏置 */
    output_dims,
    output_data       /* INT8 输出 */
);
```

---

## 4. CMSIS-NN 性能基准

### 4.1 Cortex-M 系列对比

| 芯片 | 核心 | 主频 | Conv2D (ms) | FC (ms) | 功耗 |
|------|------|------|-------------|---------|------|
| STM32F407 | Cortex-M4F | 168 MHz | 45 | 8 | 100 mW |
| STM32L476 | Cortex-M4F | 80 MHz | 95 | 18 | 30 mW |
| STM32H743 | Cortex-M7 | 480 MHz | 12 | 2 | 200 mW |
| nRF5340 | Cortex-M33 | 128 MHz | 60 | 12 | 15 mW |
| STM32U575 | Cortex-M33 | 160 MHz | 40 | 8 | 20 mW |

*测试模型: MobileNetV2 量化版, 输入 96x96x3*

### 4.2 CMSIS-NN vs TFLite 对比

| 指标 | TFLite (float) | TFLite (int8) | CMSIS-NN (int8) |
|------|---------------|---------------|-----------------|
| 推理时间 | 500 ms | 150 ms | 50 ms |
| 模型大小 | 200 KB | 50 KB | 50 KB |
| RAM 使用 | 80 KB | 30 KB | 30 KB |
| 精度 | 基线 | -0.5% | -0.5% |
| 功耗 | 100 mW | 35 mW | 15 mW |

---

## 5. 使用 CMSIS-NN

### 5.1 直接调用 CMSIS-NN

```c
#include "arm_nnfunctions.h"
#include "arm_nnsupportfunctions.h"

/**
 * @brief 使用 CMSIS-NN 执行 INT8 卷积
 */
int cmsis_nn_convolve_example(const int8_t *input,
                               const int8_t *kernel,
                               const int32_t *bias,
                               int8_t *output)
{
    /* 定义输入/输出/卷积核维度 */
    const int input_h = 28, input_w = 28, input_ch = 1;
    const int output_h = 26, output_w = 26, output_ch = 16;
    const int kernel_h = 3, kernel_w = 3;
    const int stride = 1, padding = 0;

    /* 量化参数 */
    const int32_t input_offset = 128;   /* 输入 zero_point */
    const int32_t output_offset = -128;  /* 输出 zero_point */
    const int32_t out_mult = 1073741824; /* 输出 scale 的定点表示 */
    const int out_shift = 5;             /* 输出 scale 的右移位数 */

    /* 卷积参数 */
    arm_convolve_wrapper_s8_params conv_params;
    conv_params.input_offset = input_offset;
    conv_params.output_offset = output_offset;
    conv_params.stride.h = stride;
    conv_params.stride.w = stride;
    conv_params.padding.h = padding;
    conv_params.padding.w = padding;
    conv_params.dilation.h = 1;
    conv_params.dilation.w = 1;

    /* 量化参数 */
    arm_nn_per_channel_quant_params quant_params;
    quant_params.multiplier = &out_mult;  /* 逐通道或统一 */
    quant_params.shift = &out_shift;

    /* 执行卷积 */
    arm_status status = arm_convolve_wrapper_s8(
        NULL,  /* 上下文 (可选) */
        &conv_params,
        &quant_params,
        &(arm_nn_dims){input_h, input_w, input_ch, 1},
        input,
        &(arm_nn_dims){kernel_h, kernel_w, input_ch, output_ch},
        kernel,
        &(arm_nn_dims){1, 1, output_ch, 1},
        bias,
        &(arm_nn_dims){output_h, output_w, output_ch, 1},
        output
    );

    return (status == ARM_MATH_SUCCESS) ? 0 : -1;
}
```

### 5.2 集成到 TFLM

```cmake
# CMakeLists.txt
set(CMSIS_NN_PATH ${CMAKE_SOURCE_DIR}/third_party/cmsis-nn)

# 添加 CMSIS-NN 源文件
file(GLOB CMSIS_NN_SOURCES
    ${CMSIS_NN_PATH}/Source/ConvolutionFunctions/*.c
    ${CMSIS_NN_PATH}/Source/PoolingFunctions/*.c
    ${CMSIS_NN_PATH}/Source/FullyConnectedFunctions/*.c
    ${CMSIS_NN_PATH}/Source/SoftmaxFunctions/*.c
    ${CMSIS_NN_PATH}/Source/ActivationFunctions/*.c
)

add_library(cmsis_nn STATIC ${CMSIS_NN_SOURCES})
target_include_directories(cmsis_nn PUBLIC
    ${CMSIS_NN_PATH}/Include
    ${CMSIS_PATH}/CMSIS/Core/Include
)

# TFLM 链接 CMSIS-NN
target_link_libraries(tflm_app PRIVATE cmsis_nn)
```

---

## 6. 模型优化技术

### 6.1 模型剪枝 (Pruning)

```python
import tensorflow_model_optimization as tfmot

# 应用剪枝
pruning_params = {
    'pruning_schedule': tfmot.sparsity.keras.ConstantSparsity(
        target_sparsity=0.5,  # 50% 的权重被置零
        begin_step=0,
        frequency=100
    )
}

model = tfmot.sparsity.keras.prune_low_magnitude(
    model, **pruning_params
)

# 训练剪枝后的模型
model.fit(train_data, train_labels, epochs=10)

# 移除剪枝包装
model = tfmot.sparsity.keras.strip_pruning(model)

# 剪枝效果:
# 模型大小: 200 KB → 120 KB (使用稀疏存储)
# 精度损失: < 1%
# 推理加速: ~20% (取决于稀疏度)
```

### 6.2 知识蒸馏 (Knowledge Distillation)

```mermaid
graph LR
    subgraph "知识蒸馏"
        T["Teacher 模型<br/>大型、高精度<br/>Float32"]
        S["Student 模型<br/>小型、轻量<br/>INT8"]
    end

    T -->|"软标签 (Soft Labels)"| L["蒸馏损失"]
    S --> L
    D["训练数据"] --> L

    L -->|"训练"| S

    style T fill:#3498db,stroke:#333,color:#fff
    style S fill:#27ae60,stroke:#333,color:#fff
```

```python
class DistillationModel(tf.keras.Model):
    def __init__(self, teacher, student, temperature=3.0, alpha=0.5):
        super().__init__()
        self.teacher = teacher
        self.student = student
        self.temperature = temperature
        self.alpha = alpha

    def train_step(self, data):
        x, y = data

        # Teacher 推理 (不更新梯度)
        teacher_pred = self.teacher(x, training=False)

        with tf.GradientTape() as tape:
            # Student 推理
            student_pred = self.student(x, training=True)

            # 硬标签损失 (标准交叉熵)
            hard_loss = self.compiled_loss(y, student_pred)

            # 软标签损失 (KL 散度)
            soft_teacher = tf.nn.softmax(teacher_pred / self.temperature)
            soft_student = tf.nn.softmax(student_pred / self.temperature)
            soft_loss = tf.keras.losses.KLDivergence()(
                soft_teacher, soft_student
            ) * (self.temperature ** 2)

            # 总损失
            loss = self.alpha * hard_loss + (1 - self.alpha) * soft_loss

        gradients = tape.gradient(loss, self.student.trainable_variables)
        self.optimizer.apply_gradients(
            zip(gradients, self.student.trainable_variables))

        return {"loss": loss, "hard_loss": hard_loss, "soft_loss": soft_loss}
```

### 6.3 优化效果对比

| 技术 | 模型大小 | 推理时间 | 精度影响 |
|------|---------|---------|---------|
| 基线 (Float32) | 200 KB | 500 ms | 基线 |
| INT8 量化 | 50 KB | 150 ms | -0.5% |
| INT8 + CMSIS-NN | 50 KB | 50 ms | -0.5% |
| + 50% 剪枝 | 35 KB | 40 ms | -0.8% |
| + 知识蒸馏 | 25 KB | 30 ms | -1.0% |

---

## 7. 无人机振动分析实例

```mermaid
graph LR
    A["加速度计<br/>1kHz 采样"] --> B["FFT 特征提取<br/>CMSIS-DSP"]
    B --> C["异常检测模型<br/>AutoEncoder"]
    C --> D["健康评估<br/>重构误差"]
    D --> E["维护告警<br/>OTA 通知"]

    F["正常振动<br/>重构误差 < 0.1"] -.-> D
    G["异常振动<br/>重构误差 > 0.5"] -.-> D
```

```c
/* 振动异常检测 - 使用 CMSIS-NN 加速的 AutoEncoder */
#include "arm_nnfunctions.h"
#include "arm_math.h"

#define FFT_SIZE 256
#define FEATURE_SIZE 64
#define ANOMALY_THRESHOLD 0.5f

static float32_t fft_input[FFT_SIZE];
static float32_t fft_output[FFT_SIZE];
static int8_t features[FEATURE_SIZE];
static int8_t reconstructed[FEATURE_SIZE];

/**
 * @brief 提取振动频谱特征
 */
void extract_vibration_features(float32_t *accel_data, int8_t *out_features)
{
    arm_rfft_fast_instance_f32 fft_instance;
    arm_rfft_fast_init_f32(&fft_instance, FFT_SIZE);

    /* FFT 变换 */
    arm_rfft_fast_f32(&fft_instance, accel_data, fft_output, 0);

    /* 计算功率谱 */
    float32_t power_spectrum[FFT_SIZE / 2];
    arm_cmplx_mag_f32(fft_output, power_spectrum, FFT_SIZE / 2);

    /* 对数缩放 + 量化到 INT8 */
    for (int i = 0; i < FEATURE_SIZE; i++) {
        float log_val = log10f(power_spectrum[i] + 1e-10f);
        int32_t quantized = (int32_t)(log_val * 20.0f) + 128;
        quantized = (quantized < -128) ? -128 : (quantized > 127) ? 127 : quantized;
        out_features[i] = (int8_t)quantized;
    }
}

/**
 * @brief AutoEncoder 推理 + 异常检测
 * @return 重构误差, > ANOMALY_THRESHOLD 表示异常
 */
float detect_vibration_anomaly(int8_t *features)
{
    /* 编码器推理 (使用 CMSIS-NN 加速) */
    arm_fully_connected_s8(/* ... */);

    /* 解码器推理 */
    arm_fully_connected_s8(/* ... */);

    /* 计算重构误差 (MSE) */
    float mse = 0.0f;
    for (int i = 0; i < FEATURE_SIZE; i++) {
        float diff = (float)(features[i] - reconstructed[i]);
        mse += diff * diff;
    }
    mse /= FEATURE_SIZE;

    return mse;
}
```

---

## 关键资源

- [CMSIS-NN GitHub](https://github.com/ARM-software/CMSIS_5/tree/develop/CMSIS/NN) — 官方代码
- [CMSIS-NN 文档](https://arm-software.github.io/CMSIS_5/NN/html/) — API 参考
- [ARM NN 开发指南](https://developer.arm.com/documentation/102336/) — 优化指南
- [量化白皮书](https://arxiv.org/abs/1712.05877) — 量化理论基础
- [TensorFlow Model Optimization](https://www.tensorflow.org/model_optimization) — 模型优化工具

## 延伸阅读

- [01-TinyML概述](./01-TinyML概述.md) — TinyML 基础
- [02-TensorFlow Lite Micro](./02-TensorFlow%20Lite%20Micro.md) — TFLM 框架
- [04-嵌入式AI项目实战](./04-嵌入式AI项目实战.md) — 完整项目
- [../02-ARM体系结构/](../02-ARM体系结构/) — ARM 架构基础

## 思考题

1. CMSIS-NN 的 SIMD 优化是如何利用 Cortex-M4 的 DSP 指令实现 INT8 并行计算的？
2. 在逐通道量化和逐层量化之间如何选择？什么场景下逐通道量化的优势最明显？
3. 如何评估一个 TinyML 模型在目标 MCU 上是否能满足实时性要求？需要考虑哪些因素？

<details>
<summary>参考答案</summary>

**1. CMSIS-NN SIMD 优化：**
Cortex-M4 的 DSP 指令集支持 SMLAD 指令，可以在一个时钟周期内完成 2 个 INT16 乘加运算。CMSIS-NN 通过将 4 个 INT8 数据打包到 2 个 INT16 中，实现 4 路并行计算。例如 `arm_nn_mat_mult_s8` 函数使用循环展开 + SMLAD 指令，将卷积计算的吞吐量提升 4 倍。

**2. 逐通道 vs 逐层量化选择：**
- 逐层量化：实现简单，适合权重分布均匀的层 (如 FC 层)
- 逐通道量化：适合权重分布不均匀的层 (如 Conv2D 的不同 filter)
- 建议：Conv2D 层优先使用逐通道量化，FC 层可以使用逐层量化
- 优势最明显：当不同通道的权重范围差异较大时 (如 10x 以上)

**3. 实时性评估方法：**
- 测量单次推理时间 (使用硬件定时器)
- 计算最大允许延迟 (控制回路频率)
- 考虑中断延迟和任务调度开销
- 使用逻辑分析仪测量端到端延迟
- 预留 20-30% 的余量应对最坏情况

</details>
