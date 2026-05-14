# 嵌入式系统知识全景图

```mermaid
mindmap
  root((嵌入式系统))
    硬件基础
      ARM架构
        Cortex-M系列
        Cortex-A系列
        TrustZone安全扩展
      RISC-V
        RV32I基础指令集
        RV32E嵌入式扩展
        国产RISC-V芯片
      外设接口
        GPIO通用IO
        UART串口
        SPI高速同步
        I2C两线总线
        CAN工业总线
        USB通用串行总线
      PCB设计
        原理图设计
        PCB Layout
        信号完整性
      电源管理
        LDO线性稳压
        DC-DC开关电源
        低功耗设计
    软件基础
      C语言核心
        指针与内存
        位操作与寄存器
        volatile与const
        结构体与位域
      数据结构
        环形缓冲区
        状态机
        链表与队列
        哈希表
      编译原理
        交叉编译工具链
        链接脚本LD
        Makefile与CMake
        启动代码Startup
      计算机体系结构
        CPU流水线
        缓存Cache
        总线架构AHB/APB
        中断控制器
    操作系统
      FreeRTOS
        任务调度器
        队列与信号量
        内存管理方案
        移植与裁剪
      RT-Thread
        内核架构
        组件系统
        FinSH Shell
        软件包生态
      Zephyr
        CMake构建系统
        设备树模型
        网络协议栈
        安全认证
      Embedded Linux
        内核配置编译
        设备树DTS
        根文件系统
        交叉编译环境
    驱动开发
      Linux驱动模型
        总线-设备-驱动
        sysfs与udev
        platform框架
      字符设备驱动
        file_operations
        ioctl命令
        阻塞与非阻塞IO
        异步通知
      总线子系统
        I2C子系统
        SPI子系统
        GPIO子系统
        中断子系统
      设备树
        DTS语法
        绑定规范
        调试技巧
    通信协议
      有线协议
        UART串口通信
        CAN总线协议
        以太网TCP/IP
        USB协议栈
      无线协议
        BLE低功耗蓝牙
        WiFi无线局域网
        LoRa远距离通信
        Zigbee mesh网络
      应用层协议
        MQTT物联网协议
        CoAP受限应用协议
        HTTP RESTful
        Modbus工业协议
    安全与测试
      嵌入式安全
        安全启动Secure Boot
        固件签名与加密
        安全存储
        威胁模型分析
      软件测试
        Unity单元测试
        CMock Mock框架
        HIL硬件在环
        集成测试
      工程化
        CI/CD流水线
        GitHub Actions
        Renode仿真
        代码覆盖率
      代码质量
        MISRA C规范
        静态分析工具
        Cppcheck
        Coverity
    嵌入式AI
      TinyML框架
        TensorFlow Lite Micro
        CMSIS-NN加速
        Edge Impulse
        ONNX Runtime
      模型优化
        量化技术INT8
        模型剪枝
        知识蒸馏
        算子融合
      应用场景
        关键词检测
        异常检测
        传感器融合
        目标检测
      无人机AI
        视觉避障
        目标跟踪
        SLAM建图
        自主决策
    工程实践
      项目管理
        项目结构规范
        代码规范
        文档管理
        版本控制Git
      职业发展
        面试准备
        简历包装
        行业分析
        职业规划
      航天级开发
        NASA F Prime
        DO-178C标准
        形式化验证
        冗余设计
```

## 说明

- **硬件基础**：嵌入式系统的物理层，包括处理器架构、外设接口、PCB设计
- **软件基础**：嵌入式开发的核心编程技能，C语言是绝对主力
- **操作系统**：从裸机到RTOS到Linux，覆盖所有操作系统层次
- **驱动开发**：硬件与软件的桥梁，Linux驱动是核心技能
- **通信协议**：设备间通信的基石，有线+无线+应用层全覆盖
- **安全与测试**：产品级开发必备，安全、测试、工程化三位一体
- **嵌入式AI**：前沿方向，TinyML让AI运行在MCU上
- **工程实践**：从技术到职业，完整成长路径
