# TinyML 概述

> 预计阅读：12 分钟 | 前置知识：嵌入式基础、机器学习基本概念

---

## 1. 什么是 TinyML？

TinyML (Tiny Machine Learning) 是指在微控制器和资源受限设备上运行机器学习模型的技术。与传统的云端 AI 不同，TinyML 将推理过程直接在设备端完成。

```
传统 AI 架构:

  传感器 → 数据上传 → 云端推理 → 结果下发 → 执行器
           (延迟高)    (算力强)    (延迟高)

TinyML 架构:

  传感器 → 设备端推理 → 执行器
           (延迟低)    (实时)
           (低功耗)    (离线)
           (隐私保护)
```

---

## 2. MCU vs MPU：推理能力对比

| 特性 | MCU (微控制器) | MPU (微处理器) |
|------|---------------|----------------|
| **典型芯片** | STM32, nRF52, ESP32 | RK3588, Jetson, i.MX8 |
| **主频** | 48-600 MHz | 1-2.5 GHz |
| **RAM** | 64KB - 1MB | 1-16 GB |
| **Flash** | 256KB - 2MB | 16-256 GB |
| **功耗** | 1-100 mW | 1-10 W |
| **推理能力** | 简单模型 (CNN/RNN) | 复杂模型 (YOLO/Transformer) |
| **操作系统** | FreeRTOS / Bare-metal | Linux / Android |
| **成本** | $1-10 | $20-200 |
| **适用场景** | 关键词检测、异常检测 | 语音识别、目标检测 |

---

## 3. TinyML 应用场景

```mermaid
graph TB
    subgraph "TinyML 应用领域"
        subgraph "语音与音频"
            A1[关键词检测<br/>"Hey Siri"]
            A2[声音事件检测<br/>玻璃破碎/烟雾报警]
            A3[音频异常检测<br/>机器异响]
        end

        subgraph "视觉与图像"
            B1[人脸检测<br/>门禁系统]
            B2[手势识别<br/>智能穿戴]
            B3[缺陷检测<br/>工业质检]
        end

        subgraph "传感器融合"
            C1[活动识别<br/>计步/跌倒检测]
            C2[异常检测<br/>振动/温度分析]
            C3[预测性维护<br/>设备寿命预测]
        end

        subgraph "无人机应用"
            D1[障碍物检测<br/>避障算法]
            D2[着陆点识别<br/>视觉降落]
            D3[振动分析<br/>电机健康监测]
        end
    end

    style D1 fill:#e74c3c,stroke:#333,color:#fff
    style D2 fill:#e74c3c,stroke:#333,color:#fff
    style D3 fill:#e74c3c,stroke:#333,color:#fff
```

---

## 4. TinyML 工作流

```mermaid
graph LR
    A["数据采集<br/>传感器/麦克风"] --> B["数据预处理<br/>滤波/特征提取"]
    B --> C["模型训练<br/>PC/云端 (TF/PyTorch)"]
    C --> D["模型转换<br/>量化/剪枝/优化"]
    D --> E["模型部署<br/>TFLM/CMSIS-NN"]
    E --> F["设备端推理<br/>MCU 实时执行"]
    F --> G["后处理<br/>决策/执行"]

    H["数据反馈<br/>收集新数据"] -.-> A

    style C fill:#3498db,stroke:#333,color:#fff
    style E fill:#27ae60,stroke:#333,color:#fff
```

---

## 5. 挑战与约束

### 5.1 资源约束

```
典型 MCU 资源预算 (STM32F407, 168MHz):

  Flash: 1 MB 总容量
  ├── 固件代码:     200 KB
  ├── RTOS:         100 KB
  ├── ML 模型:      300 KB  ← 模型大小限制
  ├── 输入缓冲:      50 KB
  └── 剩余空间:     350 KB

  RAM: 192 KB 总容量
  ├── 系统栈:        16 KB
  ├── RTOS 任务:     32 KB
  ├── 推理工作区:    64 KB  ← 推理内存限制
  ├── 输入数据:      16 KB
  └── 剩余空间:      64 KB

  功耗预算: 50 mW (电池供电)
  └── 推理功耗: < 10 mW  ← 功耗限制
```

### 5.2 关键技术挑战

| 挑战 | 描述 | 解决方案 |
|------|------|---------|
| **模型大小** | Flash 有限，模型需压缩 | 量化 (INT8)、剪枝、知识蒸馏 |
| **推理内存** | RAM 有限，中间张量需优化 | 内存规划、张量复用 |
| **计算能力** | 无 GPU，CPU 算力有限 | CMSIS-NN、专用 NPU |
| **功耗** | 电池供电需低功耗 | 事件驱动推理、模型轻量化 |
| **实时性** | 控制回路需低延迟 | 模型优化、DMA 加速 |
| **精度** | 量化导致精度损失 | 量化感知训练、混合精度 |

---

## 6. 模型量化基础

量化是 TinyML 中最关键的优化技术——将浮点模型转换为定点模型。

```
浮点模型 (Float32):
  权重: [0.123, -0.456, 0.789, ...]  → 每个值 4 字节

量化模型 (Int8):
  权重: [31, -116, 201, ...]          → 每个值 1 字节

  量化公式: q = round(real_value / scale + zero_point)
  反量化: real_value = (q - zero_point) * scale

  模型大小减少 4x
  推理速度提升 2-4x
  精度损失通常 < 2%
```

---

## 7. TinyML 开发工具链

```mermaid
graph TB
    subgraph "训练阶段 (PC/Cloud)"
        T1["TensorFlow / PyTorch"]
        T2["数据标注工具"]
        T3["模型训练与验证"]
    end

    subgraph "转换阶段"
        C1["TensorFlow Lite Converter"]
        C2["ONNX Runtime"]
        C3["量化工具 (INT8)"]
    end

    subgraph "部署阶段 (MCU)"
        D1["TFLM (TensorFlow Lite Micro)"]
        D2["CMSIS-NN (ARM 优化)"]
        D3["Edge Impulse"]
        D4["STM32Cube.AI"]
    end

    T1 --> T2 --> T3
    T3 --> C1 & C2
    C1 --> C3
    C2 --> C3
    C3 --> D1 & D2 & D3 & D4

    style T1 fill:#3498db,stroke:#333,color:#fff
    style D1 fill:#27ae60,stroke:#333,color:#fff
    style D2 fill:#27ae60,stroke:#333,color:#fff
```

---

## 8. TinyML 平台对比

| 平台 | 适用场景 | 优势 | 劣势 |
|------|---------|------|------|
| **TensorFlow Lite Micro** | 通用推理 | 社区大、模型丰富 | 内存占用较大 |
| **CMSIS-NN** | Cortex-M 优化 | 极致性能优化 | 仅限 ARM |
| **Edge Impulse** | 快速原型 | 可视化、低代码 | 商业化限制 |
| **STM32Cube.AI** | STM32 专属 | 深度集成 STM32 | 仅限 ST 芯片 |
| **MicroTVM** | 自定义优化 | 灵活、可定制 | 学习曲线陡 |

---

## 9. 无人机上的 TinyML 应用

```mermaid
graph TB
    subgraph "无人机 TinyML 应用"
        A["视觉感知"] --> A1["着陆点检测<br/>CNN 模型, 10 FPS"]
        A --> A2["障碍物分类<br/>MobileNet, 5 FPS"]
        A --> A3["地面目标跟踪<br/>轻量检测器"]

        B["健康监测"] --> B1["电机振动分析<br/>异常检测模型"]
        B --> B2["电池 SOH 估计<br/>LSTM 模型"]
        B --> B3["桨叶损伤检测<br/>频谱分析 + NN"]

        C["导航辅助"] --> C1["光流计算<br/>CNN 加速"]
        C --> C2["地标识别<br/>特征匹配"]
        C --> C3["高度估计<br/>单目深度"]
    end

    style A1 fill:#e74c3c,stroke:#333,color:#fff
    style B1 fill:#e74c3c,stroke:#333,color:#fff
```

**无人机 TinyML 硬件配置示例：**

| 功能 | 模型 | 芯片 | 推理时间 | 功耗 |
|------|------|------|---------|------|
| 关键词检测 | DS-CNN (40KB) | STM32F4 | 8ms | 5mW |
| 振动异常检测 | AutoEncoder (20KB) | STM32L4 | 12ms | 3mW |
| 着陆点检测 | MobileNetV2 (500KB) | STM32H7 | 100ms | 50mW |
| 桨叶检测 | 1D-CNN (30KB) | nRF5340 | 15ms | 10mW |

---

## 10. 快速入门：Edge Impulse 示例

Edge Impulse 提供了从数据采集到模型部署的完整工作流：

```bash
# 1. 安装 Edge Impulse CLI
npm install -g edge-impulse-cli

# 2. 连接设备
edge-impulse-daemon

# 3. 在 Web 界面中:
#    - 采集传感器数据 (加速度计/麦克风)
#    - 设计特征提取 (FFT/MFCC)
#    - 训练模型 (NN/DNN)
#    - 部署到设备 (Arduino/STM32/nRF)

# 4. 导出模型
edge-impulse-daemon --clean
# 下载 TFLite 模型文件
```

---

## 关键资源

- [TensorFlow Lite Micro](https://www.tensorflow.org/lite/microcontrollers) — 官方 TinyML 框架
- [Edge Impulse](https://www.edgeimpulse.com/) — TinyML 开发平台
- [STM32Cube.AI](https://www.st.com/en/embedded-software/x-cube-ai.html) — ST 官方 AI 工具
- [TinyML Book](https://www.oreilly.com/library/view/tinyml/9781492052036/) — O'Reilly TinyML 教材
- [TinyML Foundation](https://www.tinyml.org/) — TinyML 基金会

## 延伸阅读

- [02-TensorFlow Lite Micro](./02-TensorFlow%20Lite%20Micro.md) — TFLM 框架详解
- [03-CMSIS-NN与边缘推理](./03-CMSIS-NN与边缘推理.md) — ARM 优化推理
- [04-嵌入式AI项目实战](./04-嵌入式AI项目实战.md) — 完整项目案例
- [05-无人机视觉嵌入式部署](./05-无人机视觉嵌入式部署.md) — 无人机视觉 AI

## 思考题

1. 对于一个电池供电的环境监测设备，需要在 MCU 上运行异常检测模型。你会如何选择模型架构和量化策略来平衡精度和功耗？
2. TinyML 的模型更新 (OTA) 与传统固件更新有什么不同？需要考虑哪些特殊问题？
3. 在无人机上部署视觉模型时，如何处理不同光照条件和天气对模型精度的影响？

<details>
<summary>参考答案</summary>

**1. 环境监测设备的模型策略：**
- 模型架构：选择轻量级 AutoEncoder 或 Isolation Forest，而非复杂 CNN
- 量化策略：INT8 量化，对精度敏感层使用 INT16 混合精度
- 功耗优化：使用事件驱动推理，仅在传感器数据变化时触发推理
- 特征工程：在推理前进行手工特征提取 (统计特征)，减少模型输入维度
- 目标：模型大小 < 50KB，推理时间 < 20ms，功耗 < 5mW

**2. TinyML 模型更新的特殊问题：**
- 模型格式兼容性：新模型的输入/输出格式必须与旧版本兼容
- 量化参数同步：scale 和 zero_point 需要随模型一起更新
- A/B 分区：保留旧模型作为回滚选项
- 验证机制：更新后需要在设备上验证模型性能
- 增量更新：考虑仅传输模型差分而非完整模型

**3. 无人机视觉模型的环境适应：**
- 数据增强：训练时加入不同光照、模糊、噪声的数据
- 自适应推理：根据环境条件动态调整推理阈值
- 多模型切换：准备晴天/阴天/夜间不同版本的模型
- 预处理增强：在推理前进行自动白平衡、对比度增强
- 传感器融合：不完全依赖视觉，结合激光雷达/超声波

</details>
