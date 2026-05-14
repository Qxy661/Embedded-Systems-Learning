# CI/CD 与自动化测试

> 预计阅读：13 分钟 | 前置知识：Git 基础、单元测试基础、命令行操作

---

## 1. 为什么嵌入式项目需要 CI/CD？

传统嵌入式开发的痛点：

```
开发者的日常：

  1. 修改代码
  2. 手动编译 → 成功 ✓
  3. 烧录到开发板 → 正常 ✓
  4. 提交代码
  5. 同事拉取代码 → 编译失败 ✗ (忘记提交头文件)
  6. 花 2 小时排查...

  CI/CD 的解决方案：

  1. 提交代码
  2. 自动编译 → 成功 ✓
  3. 自动运行单元测试 → 通过 ✓
  4. 自动静态分析 → 无警告 ✓
  5. 自动部署到测试设备 → 正常 ✓
  6. 合并到主分支 → 安全 ✓
```

---

## 2. CI/CD 流水线全景

```mermaid
graph LR
    A["开发者<br/>git push"] --> B["代码仓库<br/>GitHub/GitLab"]
    B --> C["CI 触发<br/>GitHub Actions"]
    C --> D["编译构建<br/>arm-none-eabi-gcc"]
    D --> E["单元测试<br/>Unity/CMock"]
    E --> F["静态分析<br/>Cppcheck"]
    F --> G["固件打包<br/>签名加密"]
    G --> H["部署测试<br/>烧录/OTA"]
    H --> I["集成测试<br/>HIL/仿真"]
    I --> J["合并/发布<br/>main/release"]

    style C fill:#3498db,stroke:#333,color:#fff
    style I fill:#27ae60,stroke:#333,color:#fff
```

---

## 3. GitHub Actions 配置

### 3.1 STM32 项目完整 CI 工作流

```yaml
# .github/workflows/embedded-ci.yml
name: Embedded CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  ARM_TOOLCHAIN_VERSION: "13.2.Rel1"
  CMAKE_VERSION: "3.28.0"

jobs:
  # ==================== Job 1: 编译构建 ====================
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        target: [stm32f407, stm32f746, stm32h743]

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install ARM toolchain
        run: |
          wget -q https://developer.arm.com/-/media/Files/downloads/gnu/${ARM_TOOLCHAIN_VERSION}/binrel/arm-gnu-toolchain-${ARM_TOOLCHAIN_VERSION}-x86_64-arm-none-eabi.tar.xz
          tar xf arm-gnu-toolchain-*.tar.xz
          echo "$PWD/arm-gnu-toolchain-*/bin" >> $GITHUB_PATH

      - name: Install CMake
        uses: lukka/get-cmake@latest
        with:
          cmakeVersion: ${{ env.CMAKE_VERSION }}

      - name: Configure
        run: |
          cmake -B build \
            -DCMAKE_TOOLCHAIN_FILE=cmake/arm-none-eabi.cmake \
            -DTARGET_BOARD=${{ matrix.target }} \
            -DCMAKE_BUILD_TYPE=Release

      - name: Build
        run: cmake --build build -j$(nproc)

      - name: Upload firmware artifact
        uses: actions/upload-artifact@v4
        with:
          name: firmware-${{ matrix.target }}
          path: |
            build/*.bin
            build/*.hex
            build/*.elf

  # ==================== Job 2: 单元测试 ====================
  unit-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install Ceedling
        run: |
          gem install ceedling

      - name: Run unit tests
        run: |
          cd test
          ceedling test:all

      - name: Generate coverage report
        run: |
          ceedling gcov:all
          lcov --capture --directory build/test/out \
               --output-file coverage.info
          lcov --remove coverage.info '*/test/*' '*/unity/*' \
               --output-file coverage_filtered.info

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        with:
          files: coverage_filtered.info

  # ==================== Job 3: 静态分析 ====================
  static-analysis:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install Cppcheck
        run: sudo apt-get install -y cppcheck

      - name: Run Cppcheck
        run: |
          cppcheck --enable=all \
                   --suppress=missingIncludeSystem \
                   --error-exitcode=1 \
                   --xml --xml-version=2 \
                   src/ 2> cppcheck_report.xml

      - name: Run MISRA check
        run: |
          cppcheck --enable=all \
                   --addon=misra \
                   --suppress=missingIncludeSystem \
                   src/ 2> misra_report.txt

      - name: Upload analysis report
        uses: actions/upload-artifact@v4
        with:
          name: static-analysis-report
          path: |
            cppcheck_report.xml
            misra_report.txt

  # ==================== Job 4: 固件签名 ====================
  sign-firmware:
    needs: [build, unit-test, static-analysis]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Download firmware
        uses: actions/download-artifact@v4
        with:
          name: firmware-stm32f407

      - name: Sign firmware
        run: |
          echo "${{ secrets.FIRMWARE_SIGN_KEY }}" > sign_key.pem
          openssl dgst -sha256 -sign sign_key.pem \
            -out firmware.bin.sig firmware-stm32f407.bin
          rm sign_key.pem  # 清理私钥

      - name: Upload signed firmware
        uses: actions/upload-artifact@v4
        with:
          name: signed-firmware
          path: |
            *.bin
            *.sig
```

### 3.2 CI 流水线执行流程

```mermaid
graph TB
    subgraph "并行执行"
        B["编译构建<br/>3 个目标板"]
        U["单元测试<br/>Unity + Ceedling"]
        S["静态分析<br/>Cppcheck + MISRA"]
    end

    subgraph "串行依赖"
        SG["固件签名<br/>需要全部通过"]
        D["部署测试"]
    end

    B --> SG
    U --> SG
    S --> SG
    SG --> D

    U -->|覆盖率报告| R["Codecov<br/>覆盖率趋势"]

    style B fill:#3498db,stroke:#333,color:#fff
    style U fill:#27ae60,stroke:#333,color:#fff
    style S fill:#f39c12,stroke:#333,color:#fff
    style SG fill:#e74c3c,stroke:#333,color:#fff
```

---

## 4. Renode 仿真测试

Renode 是一个开源的嵌入式系统仿真框架，可以在没有真实硬件的情况下运行和测试固件。

### 4.1 Renode 优势

| 特性 | 说明 |
|------|------|
| **全系统仿真** | 模拟 CPU、外设、网络、传感器 |
| **确定性执行** | 可重复的测试结果 |
| **GDB 调试** | 支持 GDB 远程调试 |
| **多节点仿真** | 模拟多个设备的网络交互 |
| **CI 集成** | 无需真实硬件即可运行 HIL 测试 |

### 4.2 Renode 脚本示例

```python
# test_stm32f4_uart.robot
*** Settings ***
Suite Setup     Setup
Suite Teardown  Teardown
Test Timeout    30 seconds

*** Variables ***
${UART}         sysbus.usart2
${MACHINE}      @scripts/single-node/stm32f4_discovery.repl
${FIRMWARE}     @build/firmware.elf

*** Test Cases ***
Should Boot Successfully
    [Documentation]  验证固件启动并输出启动信息
    Create Log Tester
    Start Emulation
    Wait For Log Entry  System initialized  timeout=5

Should Respond To UART Command
    [Documentation]  验证 UART 命令响应
    Create Terminal Tester  ${UART}
    Start Emulation
    Wait For Prompt On Uart  >
    Write Line To Uart  version
    Wait For Line On Uart  Firmware v1.0.0

Should Read Sensor Data
    [Documentation]  验证传感器数据读取
    Execute Command  sysbus.sensor SetAcceleration 1.0 0.0 9.8
    Create Terminal Tester  ${UART}
    Start Emulation
    Wait For Line On Uart  Accel: 1.00 0.00 9.80
```

### 4.3 在 CI 中使用 Renode

```yaml
# 在 GitHub Actions 中运行 Renode 测试
  renode-test:
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install Renode
        run: |
          wget https://github.com/renode/renode/releases/download/v1.14.0/renode_1.14.0_amd64.deb
          sudo dpkg -i renode_1.14.0_amd64.deb

      - name: Download firmware
        uses: actions/download-artifact@v4
        with:
          name: firmware-stm32f407

      - name: Run Renode tests
        run: |
          renode --disable-xwt -e \
            "include @test/stm32f4_uart.robot; quit" \
            --log-file renode.log

      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: renode-test-results
          path: |
            renode.log
            test_results/
```

---

## 5. 自动化固件部署

### 5.1 使用 OpenOCD 远程烧录

```yaml
# 自动烧录到远程测试板
  deploy-and-test:
    runs-on: [self-hosted, stm32-farm]  # 自托管 runner，连接开发板
    needs: build

    steps:
      - name: Flash firmware via OpenOCD
        run: |
          openocd -f interface/stlink.cfg \
                  -f target/stm32f4x.cfg \
                  -c "program build/firmware.elf verify reset exit"

      - name: Wait for boot
        run: sleep 3

      - name: Run integration tests
        run: |
          python test/integration/test_flight_controller.py \
            --serial /dev/ttyACM0 \
            --baud 115200
```

### 5.2 OTA 更新测试

```bash
#!/bin/bash
# ota_test.sh — 自动化 OTA 更新测试脚本

DEVICE_IP="192.168.1.100"
FIRMWARE="build/signed_firmware.bin"
SIGNATURE="build/signed_firmware.bin.sig"

echo "=== OTA Update Test ==="

# 1. 检查当前版本
CURRENT_VERSION=$(curl -s http://${DEVICE_IP}/api/version)
echo "Current version: ${CURRENT_VERSION}"

# 2. 上传新固件
echo "Uploading firmware..."
curl -X POST http://${DEVICE_IP}/api/ota/update \
  -F "firmware=@${FIRMWARE}" \
  -F "signature=@${SIGNATURE}" \
  --max-time 120

# 3. 等待设备重启
echo "Waiting for device reboot..."
sleep 10

# 4. 验证新版本
NEW_VERSION=$(curl -s http://${DEVICE_IP}/api/version)
echo "New version: ${NEW_VERSION}"

if [ "${NEW_VERSION}" != "${CURRENT_VERSION}" ]; then
    echo "OTA update SUCCESS"
    exit 0
else
    echo "OTA update FAILED"
    exit 1
fi
```

---

## 6. 回归测试策略

```mermaid
graph TB
    subgraph "回归测试分类"
        R1["冒烟测试<br/>基本功能验证<br/>每次提交触发"]
        R2["功能测试<br/>完整功能覆盖<br/>PR 合并触发"]
        R3["性能测试<br/>资源使用分析<br/>版本发布触发"]
        R4["压力测试<br/>极端条件验证<br/>定期执行"]
    end

    R1 --> R2 --> R3 --> R4

    T1["< 5 分钟"] -.-> R1
    T2["< 30 分钟"] -.-> R2
    T3["< 2 小时"] -.-> R3
    T4["< 8 小时"] -.-> R4

    style R1 fill:#27ae60,stroke:#333,color:#fff
    style R2 fill:#3498db,stroke:#333,color:#fff
    style R3 fill:#f39c12,stroke:#333,color:#fff
    style R4 fill:#e74c3c,stroke:#333,color:#fff
```

| 测试类型 | 触发条件 | 测试范围 | 执行时间 |
|---------|---------|---------|---------|
| 冒烟测试 | 每次 push | 编译 + 基础单元测试 | < 5 min |
| 功能测试 | PR 创建/更新 | 全部单元测试 + 静态分析 | < 30 min |
| 集成测试 | PR 合并到 main | HIL 测试 + 仿真测试 | < 2 h |
| 性能测试 | release 分支 | 内存/Flash/CPU 使用分析 | < 2 h |
| 压力测试 | 每周定时 | 长时间运行、极端输入 | < 8 h |

---

## 7. 测试报告与可视化

```yaml
# 使用 pytest 生成 HTML 报告
- name: Generate test report
  run: |
    pytest test/ --html=test_report.html --self-contained-html
    pytest test/ --junitxml=test_results.xml

# 上传到 GitHub Actions Summary
- name: Test Report
  uses: dorny/test-reporter@v1
  if: always()
  with:
    name: Test Results
    path: test_results.xml
    reporter: java-junit
```

---

## 8. 无人机项目的 CI/CD 最佳实践

```mermaid
graph LR
    subgraph "无人机 CI/CD 特殊要求"
        A["安全关键<br/>签名 + 加密"]
        B["多目标<br/>飞控 + 地面站 + 通信"]
        C["硬件依赖<br/>HIL 测试农场"]
        D["法规合规<br/>DO-178C / ASTM"]
    end

    A --> E["每次构建必须签名"]
    B --> F["矩阵构建 + 交叉测试"]
    C --> G["自托管 Runner + 硬件池"]
    D --> H["覆盖率报告 + 审计日志"]
```

**无人机 CI/CD 检查清单：**

- [ ] 固件编译无警告 (`-Wall -Werror`)
- [ ] 单元测试覆盖率 > 80%
- [ ] 静态分析零高危问题
- [ ] MISRA C 合规性检查通过
- [ ] 固件大小不超过 Flash 限制
- [ ] RAM 使用不超过限制
- [ ] 安全启动签名验证通过
- [ ] HIL 基本飞行测试通过
- [ ] OTA 更新测试通过
- [ ] 性能基准无退化

---

## 关键资源

- [GitHub Actions 文档](https://docs.github.com/en/actions) — CI/CD 平台
- [Renode 官网](https://renode.io/) — 嵌入式仿真框架
- [Ceedling](https://github.com/ThrowTheSwitch/Ceedling) — 嵌入式测试框架
- [OpenOCD](https://openocd.org/) — 开源调试/烧录工具
- [PlatformIO CI](https://docs.platformio.org/en/latest/integration/ci/) — 嵌入式 CI 平台

## 延伸阅读

- [03-单元测试与集成测试](./03-单元测试与集成测试.md) — 测试框架详解
- [05-代码质量与静态分析](./05-代码质量与静态分析.md) — 静态分析集成
- [02-安全启动与固件保护](./02-安全启动与固件保护.md) — 固件签名流程
- [../09-工程实战与就业/02-版本控制与协作.md](../09-工程实战与就业/02-版本控制与协作.md) — Git 工作流与 CI 集成

## 思考题

1. 如何为一个没有仿真器支持的 MCU 设计 CI 流水线？有哪些替代方案？
2. 在 CI 流水线中，如何平衡测试覆盖率和构建时间？冒烟测试和完整测试应该如何划分？
3. 无人机固件的 OTA 更新测试需要考虑哪些安全场景？如何设计回滚测试？

<details>
<summary>参考答案</summary>

**1. 无仿真器的 CI 方案：**
- 使用 QEMU 模拟通用 ARM Cortex-M 架构
- 仅运行 Host 端单元测试 (Mock 硬件层)
- 使用自托管 Runner 连接真实开发板
- 使用 Docker 容器化交叉编译环境
- 使用 Renode（支持大量 MCU 模型）

**2. 测试分层策略：**
- 冒烟测试 (每次 push)：编译 + 核心模块测试，< 5 分钟
- 功能测试 (PR)：全部单元测试 + 静态分析，< 30 分钟
- 集成测试 (merge)：HIL + 仿真，< 2 小时
- 使用并行执行减少总时间
- 使用缓存加速工具链安装

**3. OTA 安全测试场景：**
- 正常升级流程测试
- 升级中断电恢复测试 (固件损坏时应自动回滚)
- 签名验证失败测试 (拒绝非法固件)
- 版本回退测试 (防降级机制)
- 双分区切换测试 (A/B 分区方案)
- 网络中断恢复测试

</details>
