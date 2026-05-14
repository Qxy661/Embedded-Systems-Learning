# NASA F Prime 飞控框架

> 预计阅读：14 分钟 | 前置知识：嵌入式基础、C++ 基础、软件架构概念

---

## 1. F Prime 概述

F Prime (F') 是 NASA 喷气推进实验室 (JPL) 开发的开源飞行软件框架，专为小型航天器和嵌入式系统设计。

```
F Prime 的应用场景:

  - NASA Mars Helicopter (火星直升机 Ingenuity)
  - CubeSat 立方星
  - 小型无人机
  - 嵌入式地面系统
  - 学术研究项目

  核心价值:
  "让小型团队也能开发高可靠的飞行软件"
```

---

## 2. F Prime 核心概念

### 2.1 组件化架构

```mermaid
graph TB
    subgraph "F Prime 架构"
        subgraph "组件 (Components)"
            C1["飞行控制组件<br/>FlightManager"]
            C2["传感器组件<br/>SensorManager"]
            C3["通信组件<br/>CommManager"]
            C4["命令处理组件<br/>CommandDispatcher"]
        end

        subgraph "端口 (Ports)"
            P1["数据端口<br/>输入/输出"]
            P2["命令端口<br/>Command/Response"]
            P3["事件端口<br/>Event/Log"]
            P4["遥测端口<br/>Telemetry"]
        end

        subgraph "拓扑 (Topology)"
            T["组件连接关系<br/>定义数据流"]
        end
    end

    C1 --- P1 & P2 & P3 & P4
    C2 --- P1 & P3
    C3 --- P1 & P2
    C4 --- P2 & P3

    T --> C1 & C2 & C3 & C4

    style C1 fill:#3498db,stroke:#333,color:#fff
    style T fill:#27ae60,stroke:#333,color:#fff
```

### 2.2 核心概念

| 概念 | 说明 | 类比 |
|------|------|------|
| **Component** | 可复用的功能单元 | 类 (Class) |
| **Port** | 组件间通信接口 | 虚函数接口 |
| **Topology** | 组件连接关系 | 系统架构图 |
| **Command** | 地面发送的指令 | HTTP 请求 |
| **Telemetry** | 下行遥测数据 | 监控指标 |
| **Event** | 重要事件日志 | 日志记录 |
| **Channel** | 参数数据通道 | 传感器数据 |

---

## 3. 组件设计

### 3.1 组件定义 (FPP 建模语言)

```fpp
# FlightManager.fpp — 飞行管理组件定义

module Ref {
    @ 飞行管理组件
    active component FlightManager {
        # 输入端口
        @ 传感器数据输入
        sync input port sensorDataIn: SensorData

        @ 命令接收端口
        command recv port cmdIn

        # 输出端口
        @ 电机控制输出
        output port motorCmdOut: MotorCommand

        @ 遥测数据输出
        telemetry port tlmOut

        @ 事件输出
        event port evtOut

        # 命令定义
        @ 解锁飞行器
        async command ARM throttle: U32

        @ 上锁飞行器
        async command DISARM

        @ 设置飞行模式
        async command SET_MODE mode: FlightMode

        # 遥测通道
        @ 当前高度
        telemetry Altitude: F32

        @ 当前速度
        telemetry Velocity: F32

        @ 电池电压
        telemetry BatteryVoltage: F32

        # 事件定义
        @ 飞行器已解锁
        event Armed(throttle: U32) severity activity high \
            format "Armed with throttle {}"

        @ 飞行器已上锁
        event Disarmed() severity activity high \
            format "Disarmed"

        @ 低电量警告
        event LowBattery(voltage: F32) severity warning high \
            format "Low battery: {}V"

        # 状态机
        state machine FlightState {
            initial DISARMED
            ARMED = {
                entry motorCmdOut(0, 0, 0, 0)
                on ARM [self.is_valid()] -> FLYING
            }
            FLYING = {
                entry motorCmdOut(self.throttle, self.throttle, self.throttle, self.throttle)
                on DISARM -> DISARMED
            }
        }
    }
}
```

### 3.2 组件 C++ 实现

```cpp
// FlightManager.cpp
#include "Ref/FlightManager/FlightManagerComponentAc.hpp"

namespace Ref {

    FlightManager::FlightManager(const char* compName)
        : FlightManagerComponentBase(compName),
          altitude_(0.0f),
          velocity_(0.0f),
          battery_voltage_(12.0f)
    {
    }

    // 传感器数据处理
    void FlightManager::sensorDataIn_handler(
        FwIndexType portNum,
        const SensorData& data)
    {
        altitude_ = data.altitude;
        velocity_ = data.velocity;

        // 发送遥测数据
        this->tlmWrite_Altitude(altitude_);
        this->tlmWrite_Velocity(velocity_);

        // 检查低电量
        if (battery_voltage_ < 10.5f) {
            this->log_WARNING_HI_LowBattery(battery_voltage_);
        }
    }

    // 解锁命令处理
    void FlightManager::ARM_cmdHandler(
        FwOpcodeType opCode,
        U32 cmdSeq,
        U32 throttle)
    {
        if (throttle > 100) {
            this->cmdResponse_out(opCode, cmdSeq, Fw::CmdResponse::VALIDATION_ERROR);
            return;
        }

        this->lock.lock();
        this->m_flightState = FlightState::ARMED;
        this->throttle_ = throttle;
        this->lock.unlock();

        this->log_ACTIVITY_HI_Armed(throttle);
        this->cmdResponse_out(opCode, cmdSeq, Fw::CmdResponse::OK);
    }

    // 上锁命令处理
    void FlightManager::DISARM_cmdHandler(
        FwOpcodeType opCode,
        U32 cmdSeq)
    {
        this->lock.lock();
        this->m_flightState = FlightState::DISARMED;
        this->lock.unlock();

        this->log_ACTIVITY_HI_Disarmed();
        this->cmdResponse_out(opCode, cmdSeq, Fw::CmdResponse::OK);
    }

} // namespace Ref
```

---

## 4. 拓扑定义

```fpp
# Topology.fpp — 系统拓扑定义

module Ref {
    @ 系统拓扑: 定义组件间的连接关系
    topology Ref {
        # 组件实例
        instance flightManager
        instance sensorManager
        instance commManager
        instance commandDispatcher
        instance rateGroup1Hz
        instance rateGroup10Hz

        # 连接关系
        # 传感器数据 → 飞行管理器
        connections SensorData {
            sensorManager.sensorDataOut -> flightManager.sensorDataIn
        }

        # 飞行管理器 → 电机控制
        connections MotorCommand {
            flightManager.motorCmdOut -> motorController.motorCmdIn
        }

        # 命令分发
        connections Commands {
            commManager.cmdOut -> commandDispatcher.cmdIn
            commandDispatcher.cmdRegOut -> flightManager.cmdIn
            commandDispatcher.cmdRegOut -> sensorManager.cmdIn
        }

        # 遥测数据
        connections Telemetry {
            flightManager.tlmOut -> commManager.tlmIn
            sensorManager.tlmOut -> commManager.tlmIn
        }

        # 事件日志
        connections Events {
            flightManager.evtOut -> commManager.evtIn
            sensorManager.evtOut -> commManager.evtIn
        }

        # 定时调度
        connections RateGroups {
            rateGroup1Hz.CycleOut -> flightManager.schedIn
            rateGroup10Hz.CycleOut -> sensorManager.schedIn
        }
    }
}
```

---

## 5. F Prime vs PX4 vs ArduPilot

| 特性 | F Prime | PX4 | ArduPilot |
|------|---------|-----|-----------|
| **开发方** | NASA JPL | Dronecode | ArduPilot 社区 |
| **架构** | 组件化 (C++) | 微内核 (C/C++) | 单体 (C++) |
| **适用场景** | 航天/研究 | 商用无人机 | 消费/工业无人机 |
| **学习曲线** | 中等 | 陡峭 | 中等 |
| **代码规模** | 中等 | 大 | 很大 |
| **实时性** | 好 | 好 | 好 |
| **可扩展性** | 极好 | 好 | 好 |
| **文档质量** | 优秀 | 好 | 好 |
| **社区活跃度** | 中等 | 高 | 很高 |
| **硬件支持** | 较少 | 多 | 很多 |

---

## 6. 快速开始 F Prime

### 6.1 环境搭建

```bash
# 安装依赖
sudo apt-get install cmake git python3-pip
pip3 install fprime-tools

# 克隆 F Prime
git clone https://github.com/nasa/fprime.git
cd fprime

# 创建新项目
fprime-util new --project

# 构建
fprime-util generate
fprime-util build --jobs $(nproc)

# 运行 (Native 端)
fprime-gds  # 启动地面站
```

### 6.2 创建自定义组件

```bash
# 使用工具创建组件
fprime-util new --component

# 按提示输入:
# Component name: MySensor
# Component short description: Custom sensor driver
# Component namespace: MyProject

# 生成的文件:
# MySensor.fpp          — 组件定义
# MySensor.hpp          — C++ 头文件
# MySensor.cpp          — C++ 实现
# MySensorCfg.hpp       — 配置文件
# CMakeLists.txt        — 构建配置
```

---

## 7. 无人机应用示例

```mermaid
graph TB
    subgraph "F Prime 无人机系统"
        subgraph "传感器层"
            IMU["IMU 组件<br/>姿态数据"]
            GPS["GPS 组件<br/>位置数据"]
            BARO["气压计组件<br/>高度数据"]
        end

        subgraph "处理层"
            FUSION["传感器融合组件<br/>EKF"]
            NAV["导航组件<br/>航点跟踪"]
            FC["飞行控制组件<br/>PID"]
        end

        subgraph "执行层"
            MOTOR["电机控制组件<br/>PWM 输出"]
        end

        subgraph "通信层"
            GCS["地面站通信组件<br/>MAVLink"]
            LOG["日志记录组件<br/>黑匣子"]
        end
    end

    IMU & GPS & BARO --> FUSION --> NAV --> FC --> MOTOR
    FC --> GCS
    FC --> LOG

    style FUSION fill:#3498db,stroke:#333,color:#fff
    style FC fill:#e74c3c,stroke:#333,color:#fff
```

```fpp
# DroneTopology.fpp — 无人机系统拓扑

module Drone {
    topology DroneSystem {
        # 传感器组件
        instance imuSensor
        instance gpsSensor
        instance baroSensor

        # 处理组件
        instance sensorFusion
        instance navigator
        instance flightController

        # 执行组件
        instance motorController

        # 通信组件
        instance groundStation
        instance dataLogger

        # 数据流连接
        connections SensorData {
            imuSensor.attitudeOut -> sensorFusion.imuIn
            gpsSensor.positionOut -> sensorFusion.gpsIn
            baroSensor.altitudeOut -> sensorFusion.baroIn
        }

        connections Navigation {
            sensorFusion.stateOut -> navigator.stateIn
            navigator waypointOut -> flightController.targetIn
        }

        connections Control {
            flightController.motorCmdOut -> motorController.cmdIn
        }

        connections Telemetry {
            flightController.tlmOut -> groundStation.tlmIn
            flightController.tlmOut -> dataLogger.tlmIn
        }
    }
}
```

---

## 8. F Prime 的优势与局限

### 8.1 优势

| 优势 | 说明 |
|------|------|
| **组件化** | 模块解耦，易于测试和复用 |
| **代码生成** | 自动生成通信/序列化代码 |
| **标准化** | 命令/遥测/事件统一接口 |
| **GDS 支持** | 自带地面站系统 |
| **NASA 背景** | 经过航天任务验证 |
| **跨平台** | 支持 Linux/RTOS/Bare-metal |

### 8.2 局限

| 局限 | 说明 |
|------|------|
| **学习曲线** | FPP 语言和工具链需要学习 |
| **生态较小** | 相比 PX4/ArduPilot 社区小 |
| **硬件支持** | 现成的硬件适配较少 |
| **C++ 依赖** | 需要 C++17 编译器 |
| **实时性** | 需要 RTOS 支持才能保证实时性 |

---

## 关键资源

- [F Prime GitHub](https://github.com/nasa/fprime) — 官方代码仓库
- [F Prime 文档](https://fprime.jpl.nasa.gov/) — 官方文档
- [F Prime 教程](https://nasa.github.io/fprime/) — 入门教程
- [Mars Helicopter](https://mars.nasa.gov/technology/helicopter/) — F Prime 应用案例
- [F Prime 论文](https://doi.org/10.1109/AERO.2018.8501715) — 架构设计论文

## 延伸阅读

- [01-嵌入式项目工程化](./01-嵌入式项目工程化.md) — 项目架构设计
- [05-行业趋势与职业规划](./05-行业趋势与职业规划.md) — 职业发展方向
- [../07-嵌入式安全与测试/01-嵌入式安全概述.md](../07-嵌入式安全与测试/01-嵌入式安全概述.md) — 安全开发

## 思考题

1. F Prime 的组件化架构与传统的分层架构相比，有什么优势和劣势？在什么场景下应该选择 F Prime？
2. 如果要将 F Prime 移植到一个新的 MCU 平台 (如 RISC-V)，需要修改哪些部分？工作量有多大？
3. F Prime 在火星直升机 (Ingenuity) 上的应用给你什么启发？如何将这种架构思想应用到其他嵌入式项目中？

<details>
<summary>参考答案</summary>

**1. F Prime 组件化 vs 传统分层：**
- 优势：模块解耦、易于测试、支持动态配置、标准化接口
- 劣势：学习曲线陡、代码生成工具复杂、小项目 over-engineering
- 选择场景：F Prime 适合需要高可靠性、模块化、可测试的系统 (航天/医疗)；简单项目用传统分层更高效

**2. F Prime 移植到 RISC-V：**
- 需要修改：(1) OS 抽象层 (POSIX/Bare-metal)；(2) 编译工具链配置 (CMake)；(3) 串口/网络驱动 (GDS 通信)；(4) 定时器驱动 (RateGroup)
- 工作量：如果目标平台支持 Linux，约 1-2 周；如果是裸机，约 2-4 周
- 关键：F Prime 的 OS 抽象层设计良好，移植主要是适配硬件驱动

**3. Ingenuity 的启发：**
- 核心思想：标准化接口 + 组件化 + 代码生成 → 提高开发效率和可靠性
- 应用到其他项目：(1) 定义清晰的组件接口；(2) 使用模型驱动开发；(3) 自动化测试和部署；(4) 重视文档和设计规范
- 关键教训：好的架构比好的算法更重要

</details>
