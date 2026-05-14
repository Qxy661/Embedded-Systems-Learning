# RTOS三大选手对比：FreeRTOS vs RT-Thread vs Zephyr

```mermaid
mindmap
  root((RTOS选型))
    FreeRTOS
      基本信息
        Amazon维护
        MIT开源许可
        市场占有率最高
        内核代码约12000行
      核心特性
        抢占式调度
        时间片轮转
        任务优先级256级
        队列/信号量/互斥锁
      内存管理
        heap_1到heap_5五种方案
        静态/动态分配
        无内存碎片保护
      移植性
        支持40+处理器架构
        移植层简洁
        CMSIS-RTOS兼容
      生态系统
        AWS IoT集成
        FreeRTOS-Plus扩展
        TCP/MQTT/OTA组件
        社区庞大
      适用场景
        资源受限MCU
        快速原型开发
        IoT云连接
        初学者入门
      局限
        无Shell
        无文件系统
        组件需单独集成
        中文文档较少
    RT-Thread
      基本信息
        中国开源社区
        Apache 2.0许可
        国产RTOS标杆
        内核代码约30000行
      核心特性
        面向对象设计
        线程/信号量/互斥锁
        事件/邮箱/消息队列
        支持SMP多核
      内存管理
        小内存管理算法
        SLAB内存管理
        内存堆管理
        内存池
      组件系统
        FinSH Shell命令行
        虚拟文件系统DFS
        网络框架Sal
        设备框架Device
      软件包生态
        400+软件包
        包管理器Env
        AI/多媒体/IoT包
        中文社区活跃
      适用场景
        国产化项目
        需要丰富组件
        产品级开发
        中文技术社区
      局限
        国际社区较小
        部分包质量参差
        学习曲线中等
        文档更新滞后
    Zephyr
      基本信息
        Linux基金会托管
        Apache 2.0许可
        工业级RTOS
        活跃贡献者1000+
      核心特性
        高度可配置Kconfig
        设备树DTS
        模块化架构
        多架构支持
      安全认证
        IEC 61508 SIL3
        ISO 26262 ASIL D
        安全启动
        MCUboot集成
      网络栈
        原生TCP/IP
        BLE 5.x完整栈
        WiFi/LPWAN
        MQTT/CoAP/LwM2M
      构建系统
        CMake为主
        west构建工具
        CI/CD集成
        二进制Blob管理
      适用场景
        工业/汽车级项目
        需要安全认证
        复杂网络应用
        长期维护项目
      局限
        学习曲线陡峭
        构建系统复杂
        编译速度慢
        资源占用较大
    横向对比
      资源占用
        FreeRTOS最小 RAM 5-10KB
        RT-Thread中等 RAM 20-50KB
        Zephyr较大 RAM 50-200KB
      学习难度
        FreeRTOS最易 入门首选
        RT-Thread中等 中文友好
        Zephyr较难 需要Kconfig经验
      社区活跃度
        FreeRTOS全球最广
        RT-Thread中国最强
        Zephyr工业界认可
      商业支持
        FreeRTOS AWS背书
        RT-Thread RT-Thread公司
        Zephyr Intel/Nordic/NXP
      无人机应用
        FreeRTOS PX4飞控
        RT-Thread 国产飞控
        Zephyr 高端无人机
```

## 选型建议

| 场景 | 推荐RTOS | 理由 |
|------|----------|------|
| 学习入门 | FreeRTOS | 资料最多，上手最快 |
| 国产化项目 | RT-Thread | 中文社区好，软件包丰富 |
| 工业/汽车 | Zephyr | 安全认证完备 |
| 资源极度受限 | FreeRTOS | 内核最小 |
| 需要Shell/文件系统 | RT-Thread | 内置FinSH和DFS |
| 复杂网络应用 | Zephyr | 原生网络栈强大 |
| 无人机飞控 | FreeRTOS | PX4生态成熟 |
