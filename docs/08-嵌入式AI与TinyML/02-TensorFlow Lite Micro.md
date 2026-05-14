# TensorFlow Lite Micro

> 预计阅读：15 分钟 | 前置知识：TinyML 概述、C 语言基础、基本机器学习概念

---

## 1. TFLM 架构概述

TensorFlow Lite Micro (TFLM) 是 Google 专为微控制器设计的推理引擎。

```mermaid
graph TB
    subgraph "TFLM 架构"
        subgraph "应用层"
            APP["用户应用代码"]
        end

        subgraph "TFLM 推理引擎"
            INTERP["Interpreter<br/>解释器"]
            OP_RES["Operator Resolver<br/>算子注册"]
            MEM_PLAN["Memory Planner<br/>内存规划"]
            ALLOC["Arena Allocator<br/>内存分配器"]
        end

        subgraph "算子库"
            OPS["标准算子<br/>Conv2D, Dense, Softmax"]
            CUSTOM["自定义算子<br/>用户扩展"]
        end

        subgraph "平台抽象层"
            TARGET["Target Platform<br/>CMSIS-NN / ESP-NN"]
        end
    end

    APP --> INTERP
    INTERP --> OP_RES & MEM_PLAN & ALLOC
    OP_RES --> OPS & CUSTOM
    INTERP --> TARGET

    style INTERP fill:#3498db,stroke:#333,color:#fff
    style MEM_PLAN fill:#27ae60,stroke:#333,color:#fff
```

### 1.1 核心组件

| 组件 | 功能 | 说明 |
|------|------|------|
| **Interpreter** | 推理引擎核心 | 执行模型的前向推理 |
| **Operator Resolver** | 算子注册 | 注册模型需要的算子 |
| **Memory Planner** | 内存规划 | 计算张量内存布局 |
| **Arena Allocator** | 内存分配 | 预分配内存池，避免碎片化 |
| **Tensor Arena** | 推理缓冲区 | 推理过程中所有临时数据的存储区 |

---

## 2. 模型转换流程

```mermaid
graph LR
    subgraph "训练阶段 (Python)"
        A["TensorFlow 模型<br/>SavedModel / Keras"]
    end

    subgraph "转换阶段 (Python)"
        B["TFLite Converter<br/>tf.lite.TFLiteConverter"]
        C["量化工具<br/>Post-training / QAT"]
        D["TFLite 模型<br/>model.tflite"]
    end

    subgraph "部署阶段 (C/C++)"
        E["xxd 转换<br/>C 数组"]
        F["TFLM 推理<br/>MCU 执行"]
    end

    A --> B
    B --> C
    C --> D
    D -->|xxd -i model.tflite > model_data.h| E
    E --> F

    style B fill:#3498db,stroke:#333,color:#fff
    style C fill:#e74c3c,stroke:#333,color:#fff
    style F fill:#27ae60,stroke:#333,color:#fff
```

### 2.1 模型转换代码

```python
import tensorflow as tf
import numpy as np

# ==================== Step 1: 训练模型 ====================
model = tf.keras.Sequential([
    tf.keras.layers.Input(shape=(128, 1)),
    tf.keras.layers.Conv1D(16, 3, activation='relu'),
    tf.keras.layers.MaxPooling1D(2),
    tf.keras.layers.Conv1D(32, 3, activation='relu'),
    tf.keras.layers.GlobalAveragePooling1D(),
    tf.keras.layers.Dense(3, activation='softmax')  # 3 类分类
])

model.compile(optimizer='adam',
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])

model.fit(train_data, train_labels, epochs=50, validation_split=0.2)

# ==================== Step 2: 转换为 TFLite ====================
converter = tf.lite.TFLiteConverter.from_keras_model(model)

# ==================== Step 3: 量化 (INT8) ====================
def representative_dataset():
    """提供代表性数据集用于量化校准"""
    for i in range(100):
        yield [train_data[i:i+1].astype(np.float32)]

converter.optimizations = [tf.lite.Optimize.DEFAULT]
converter.representative_dataset = representative_dataset
converter.target_spec.supported_ops = [tf.lite.OpsSet.TFLITE_BUILTINS_INT8]
converter.inference_input_type = tf.int8
converter.inference_output_type = tf.int8

tflite_model = converter.convert()

# ==================== Step 4: 保存模型 ====================
with open('model_int8.tflite', 'wb') as f:
    f.write(tflite_model)

print(f"Model size: {len(tflite_model)} bytes")
```

### 2.2 模型转为 C 数组

```bash
# 使用 xxd 将 TFLite 模型转为 C 头文件
xxd -i model_int8.tflite > model_data.h

# 生成内容示例:
# unsigned char model_int8_tflite[] = {
#   0x20, 0x00, 0x00, 0x00, 0x54, 0x46, 0x4c, 0x33, ...
# };
# unsigned int model_int8_tflite_len = 12345;
```

---

## 3. TFLM 推理代码

### 3.1 完整推理示例

```c
#include "tensorflow/lite/micro/micro_interpreter.h"
#include "tensorflow/lite/micro/micro_mutable_op_resolver.h"
#include "tensorflow/lite/schema/schema_generated.h"
#include "model_data.h"  /* xxd 生成的模型数据 */

/* Tensor Arena: 推理过程中的临时内存 */
constexpr int kTensorArenaSize = 64 * 1024;  /* 64 KB */
alignas(16) static uint8_t tensor_arena[kTensorArenaSize];

/**
 * @brief 初始化 TFLM 推理引擎
 * @return 0=成功, -1=失败
 */
int tflm_init(void)
{
    /* 加载模型 */
    const tflite::Model *model = tflite::GetModel(model_int8_tflite);
    if (model->version() != TFLITE_SCHEMA_VERSION) {
        LOG_ERR("Model schema version mismatch");
        return -1;
    }

    /* 注册算子 (仅注册模型使用的算子，节省内存) */
    static tflite::MicroMutableOpResolver<8> resolver;
    resolver.AddConv2D();
    resolver.AddMaxPool2D();
    resolver.AddReshape();
    resolver.AddFullyConnected();
    resolver.AddSoftmax();
    resolver.AddQuantize();
    resolver.AddDequantize();
    resolver.AddMean();

    /* 创建解释器 */
    static tflite::MicroInterpreter static_interpreter(
        model, resolver, tensor_arena, kTensorArenaSize);

    /* 分配张量内存 */
    TfLiteStatus allocate_status = static_interpreter.AllocateTensors();
    if (allocate_status != kTfLiteOk) {
        LOG_ERR("AllocateTensors() failed");
        return -1;
    }

    LOG_INF("TFLM initialized, arena used: %zu bytes",
            static_interpreter.arena_used_bytes());
    return 0;
}

/**
 * @brief 执行推理
 * @param input_data  输入数据 (传感器数据)
 * @param input_len   输入数据长度
 * @param output_class 输出分类结果
 * @param confidence  置信度
 * @return 0=成功, -1=失败
 */
int tflm_inference(const float *input_data, size_t input_len,
                   int *output_class, float *confidence)
{
    static tflite::MicroInterpreter *interpreter = nullptr;
    if (!interpreter) {
        /* 首次调用时获取解释器实例 */
        const tflite::Model *model = tflite::GetModel(model_int8_tflite);
        static tflite::MicroMutableOpResolver<8> resolver;
        resolver.AddConv2D();
        resolver.AddFullyConnected();
        resolver.AddSoftmax();
        resolver.AddQuantize();
        resolver.AddDequantize();

        static tflite::MicroInterpreter interp(
            model, resolver, tensor_arena, kTensorArenaSize);
        interp.AllocateTensors();
        interpreter = &interp;
    }

    /* 获取输入张量 */
    TfLiteTensor *input = interpreter->input(0);

    /* 量化输入数据 (float32 → int8) */
    float scale = input->params.scale;
    int32_t zero_point = input->params.zero_point;
    for (size_t i = 0; i < input_len; i++) {
        int32_t quantized = (int32_t)(input_data[i] / scale) + zero_point;
        quantized = (quantized < -128) ? -128 : (quantized > 127) ? 127 : quantized;
        input->data.int8[i] = (int8_t)quantized;
    }

    /* 执行推理 */
    TfLiteStatus status = interpreter->Invoke();
    if (status != kTfLiteOk) {
        LOG_ERR("Inference failed");
        return -1;
    }

    /* 获取输出并反量化 */
    TfLiteTensor *output = interpreter->output(0);
    float out_scale = output->params.scale;
    int32_t out_zp = output->params.zero_point;

    float max_val = -1e9f;
    int max_idx = 0;
    for (int i = 0; i < output->dims->data[1]; i++) {
        float val = (output->data.int8[i] - out_zp) * out_scale;
        if (val > max_val) {
            max_val = val;
            max_idx = i;
        }
    }

    *output_class = max_idx;
    *confidence = max_val;
    return 0;
}
```

---

## 4. 内存管理

### 4.1 Tensor Arena 内存布局

```
┌─────────────────────────────────────────────────┐
│              Tensor Arena (64 KB)                │
├─────────────────────────────────────────────────┤
│  输入张量区                                      │
│  ┌─────────────────────────────────┐            │
│  │ Input: int8[1][128][1] = 128 B   │            │
│  └─────────────────────────────────┘            │
├─────────────────────────────────────────────────┤
│  中间张量区 (TFLM 自动管理)                      │
│  ┌─────────────────────────────────┐            │
│  │ Conv1D output: int8[1][64][16]   │            │
│  │ Pool output:   int8[1][32][16]   │            │
│  │ Conv2D output: int8[1][30][32]   │            │
│  └─────────────────────────────────┘            │
├─────────────────────────────────────────────────┤
│  输出张量区                                      │
│  ┌─────────────────────────────────┐            │
│  │ Output: int8[1][3] = 3 B        │            │
│  └─────────────────────────────────┘            │
├─────────────────────────────────────────────────┤
│  剩余空间 (用于临时变量)                         │
│  ┌─────────────────────────────────┐            │
│  │ ~40 KB free                      │            │
│  └─────────────────────────────────┘            │
└─────────────────────────────────────────────────┘
```

### 4.2 内存优化技巧

```c
/* 技巧 1: 精确计算 Arena 大小 */
/* 使用 TFLM 的 benchmark 工具获取实际需要的 arena 大小 */
constexpr int kTensorArenaSize = 32 * 1024;  /* 精确值而非估算 */

/* 技巧 2: 使用 StaticAllocator 避免碎片 */
/* TFLM 默认使用 ArenaAllocator，不会产生碎片 */

/* 技巧 3: 输入/输出张量复用同一块内存 */
/* 如果输入和输出不需要同时存在，TFLM 会自动优化 */

/* 技巧 4: 分阶段推理 (适用于超大模型) */
/* 将模型拆分为多个子模型，分时加载到同一块 arena */
```

---

## 5. 自定义算子

```c
/* 当 TFLM 不支持某个算子时，需要自定义实现 */

#include "tensorflow/lite/c/common.h"
#include "tensorflow/lite/kernels/internal/tensor_ctypes.h"

/**
 * @brief 自定义 ELU 激活函数算子
 */
TfLiteStatus EluEval(TfLiteContext *context, TfLiteNode *node) {
    const TfLiteTensor *input = GetInput(context, node, 0);
    TfLiteTensor *output = GetOutput(context, node, 0);

    const int num_elements = NumElements(input);
    const float *in_data = GetTensorData<float>(input);
    float *out_data = GetTensorData<float>(output);

    for (int i = 0; i < num_elements; i++) {
        out_data[i] = (in_data[i] >= 0.0f)
                      ? in_data[i]
                      : (expf(in_data[i]) - 1.0f);
    }

    return kTfLiteOk;
}

/**
 * @brief 注册自定义算子
 */
TfLiteRegistration *Register_ELU() {
    static TfLiteRegistration r = {
        .init = nullptr,
        .free = nullptr,
        .prepare = nullptr,
        .invoke = EluEval,
    };
    return &r;
}
```

---

## 6. 性能优化

### 6.1 推理时间分析

| 优化级别 | 技术 | 推理时间 (STM32F4) | 模型大小 |
|---------|------|-------------------|---------|
| 基线 | Float32 TFLM | 500 ms | 200 KB |
| L1 | Post-training INT8 量化 | 150 ms | 50 KB |
| L2 | INT8 + CMSIS-NN | 50 ms | 50 KB |
| L3 | L2 + 模型剪枝 | 35 ms | 35 KB |
| L4 | L3 + 知识蒸馏 | 25 ms | 25 KB |

### 6.2 使用 CMSIS-NN 加速

```cmake
# 在 CMake 中启用 CMSIS-NN 加速
option(USE_CMSIS_NN "Use CMSIS-NN acceleration" ON)

if(USE_CMSIS_NN)
    add_definitions(-DCMSIS_NN)
    target_link_libraries(tflm_app PRIVATE cmsis_nn)
endif()
```

```cpp
// TFLM 会自动检测并使用 CMSIS-NN 加速的算子
// 只需要在编译时定义 CMSIS_NN 宏即可
// 无需修改应用层代码
```

---

## 7. 关键词检测完整示例

```mermaid
graph LR
    A["麦克风<br/>16kHz PCM"] --> B["预处理<br/>MFCC 特征"]
    B --> C["TFLM 推理<br/>DS-CNN 模型"]
    C --> D["后处理<br/>滑动窗口投票"]
    D --> E["触发动作<br/>LED/串口"]

    F["特征: 49x10x1<br/>MFCC 系数"] -.-> B
    G["模型: 18KB<br/>DS-CNN INT8"] -.-> C
    H["输出: 5类<br/>yes/no/up/down/silence"] -.-> D
```

```c
/* 关键词检测主循环 */
void keyword_detection_task(void *arg)
{
    int16_t audio_buffer[FRAME_SIZE];  /* 256 samples */
    float mfcc_features[NUM_MFCC * NUM_FRAMES];
    int detected_keyword;
    float confidence;

    while (1) {
        /* 1. 采集音频 */
        microphone_read(audio_buffer, FRAME_SIZE);

        /* 2. 提取 MFCC 特征 */
        mfcc_extract(audio_buffer, FRAME_SIZE, mfcc_features);

        /* 3. 执行推理 */
        tflm_inference(mfcc_features, sizeof(mfcc_features)/sizeof(float),
                       &detected_keyword, &confidence);

        /* 4. 后处理 (滑动窗口投票) */
        if (confidence > 0.7f) {
            update_keyword_buffer(detected_keyword);
            if (is_keyword_confirmed()) {
                trigger_action(detected_keyword);
            }
        }

        /* 5. 等待下一帧 */
        vTaskDelay(pdMS_TO_TICKS(FRAME_SHIFT_MS));
    }
}
```

---

## 关键资源

- [TFLM GitHub](https://github.com/tensorflow/tflite-micro) — 官方代码仓库
- [TFLM 模型动物园](https://www.tensorflow.org/lite/examples) — 预训练模型
- [TensorFlow Lite 转换指南](https://www.tensorflow.org/lite/convert) — 模型转换文档
- [TFLM 参考实现](https://github.com/tensorflow/tflite-micro/tree/main/tensorflow/lite/micro/examples) — 示例代码
- [量化感知训练指南](https://www.tensorflow.org/model_optimization/guide/quantization/training) — QAT 文档

## 延伸阅读

- [01-TinyML概述](./01-TinyML概述.md) — TinyML 基础概念
- [03-CMSIS-NN与边缘推理](./03-CMSIS-NN与边缘推理.md) — ARM 优化推理
- [04-嵌入式AI项目实战](./04-嵌入式AI项目实战.md) — 完整项目案例
- [../07-嵌入式安全与测试/03-单元测试与集成测试.md](../07-嵌入式安全与测试/03-单元测试与集成测试.md) — ML 模型测试

## 思考题

1. Tensor Arena 的大小如何确定？如果 Arena 不够大会发生什么？如何优化 Arena 使用？
2. 后训练量化 (PTQ) 和量化感知训练 (QAT) 有什么区别？在什么场景下应该使用 QAT？
3. 如何在 TFLM 中实现一个自定义的注意力机制 (Attention) 算子？需要考虑哪些内存和性能约束？

<details>
<summary>参考答案</summary>

**1. Tensor Arena 大小确定：**
- 使用 TFLM 的 `interpreter.arena_used_bytes()` 获取实际使用量
- 如果 Arena 不够大，`AllocateTensors()` 会返回 `kTfLiteError`
- 优化方法：(1) 减小模型大小；(2) 使用更小的数据类型；(3) 拆分为多个子模型；(4) 使用 `MicroInterpreter` 的 memory planner 优化

**2. PTQ vs QAT：**
- PTQ：训练后量化，使用少量校准数据确定量化参数，简单快速，但精度损失较大
- QAT：在训练过程中模拟量化效果，精度损失小，但需要修改训练流程
- 建议：精度要求不高时用 PTQ；精度敏感场景 (如医疗/航空) 使用 QAT

**3. 自定义 Attention 算子：**
- 注意力机制需要 Softmax、矩阵乘法、缩放等操作
- 内存约束：需要存储 attention 权重矩阵，大小为 seq_len^2
- 性能优化：使用 INT8 量化，利用 CMSIS-NN 的矩阵乘法加速
- 建议：在 MCU 上使用简化版注意力，如 Linear Attention 或 Local Attention

</details>
