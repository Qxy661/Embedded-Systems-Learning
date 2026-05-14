# 贡献指南

感谢你对 **Embedded-Systems-Learning** 项目的关注！本项目旨在为北航飞控自动化专业学生提供系统化的嵌入式系统学习资源。无论你是修正一个错别字、补充一段代码示例，还是撰写全新的学习文档，我们都欢迎你的贡献。

---

## 如何参与

### 1. Fork & Clone

```bash
# Fork 本仓库到你的 GitHub 账号，然后 Clone
git clone https://github.com/<你的用户名>/Embedded-Systems-Learning.git
cd Embedded-Systems-Learning
git remote add upstream https://github.com/Qxy661/Embedded-Systems-Learning.git
```

### 2. 创建分支

```bash
git checkout -b feat/你的功能描述
# 示例：git checkout -b feat/03-rtos-task-scheduling
```

### 3. 提交 PR

```bash
git add .
git commit -m "docs: 添加 FreeRTOS 任务调度算法详解"
git push origin feat/你的功能描述
```

然后在 GitHub 上发起 Pull Request。

---

## 文档模板

每篇文档**必须**包含以下结构，以确保一致的阅读体验：

```markdown
# 标题

> 预计阅读：X 分钟 | 前置知识：xxx

---

## 1. 概述
简要介绍本节主题，说明学习目标。

## 2. 核心内容
主体知识讲解，配合：
- Mermaid 图表（架构图、流程图、状态机图等）
- 对比表格
- 代码示例（标注语言和运行环境）
- ASCII 图示

## 3. 工程实践
结合实际项目的代码分析和动手练习。

## 4. UAV 应用场景（可选）
与无人机飞控/自动化相关的嵌入式应用实例。

## 5. 小结
关键知识点回顾。

---

## 关键资源
- 资源名称 — 简要说明

## 延伸阅读
- [相关文档标题](相对路径)

## 思考题
1. 问题一
2. 问题二
3. 问题三

<details>
<summary>参考答案</summary>

答案内容...

</details>
```

### 模板字段说明

| 字段 | 说明 | 示例 |
|------|------|------|
| 标题 | 与文件名对应，简洁明确 | `# Cortex-M 处理器核心` |
| 预计阅读 | 以分钟为单位，帮助读者规划时间 | `预计阅读：15 分钟` |
| 前置知识 | 列出需要先阅读的文档或掌握的知识 | `前置知识：01-计算机基础与C语言/02-指针与内存管理` |
| 概述 | 200 字以内，说明"是什么"和"为什么重要" | — |
| 核心内容 | 主体部分，图文并茂，代码可运行 | — |
| 工程实践 | 最好能对应一个可运行的 demo | — |
| UAV 应用场景 | 与飞控/导航/通信等无人机场景关联 | — |
| 小结 | 3-5 个要点回顾 | — |
| 关键资源 | 推荐的官方文档、书籍、工具 | — |
| 延伸阅读 | 本项目内其他相关文档的链接 | — |
| 思考题 | 3 道题，含参考答案（折叠显示） | — |

---

## 命名规范

### 目录命名

```
XX-中文名称
```

- `XX` 为两位数字序号，从 `00` 开始
- 使用中文名称，简洁明了
- 示例：`01-计算机基础与C语言`、`03-嵌入式操作系统`

### 文档命名

```
XX-中文名称.md
```

- `XX` 为两位数字序号，从 `01` 开始
- 使用中文名称，准确反映内容
- 示例：`01-C语言在嵌入式中的核心地位.md`、`06-调试技术与工具链.md`

### 思维导图与参考文献

使用英文命名：

```
mindmap-en-topic-name.md
references-en-topic-name.md
```

---

## 推荐等级标注

每篇文档需在文档目录（Part README）中注明推荐等级：

| 符号 | 等级 | 含义 |
|------|------|------|
| ★ | 必读 | 核心知识，必须掌握 |
| ● | 推荐 | 重要补充，强烈建议阅读 |
| ○ | 了解 | 扩展知识，有余力时阅读 |

在文档正文中，关键知识点也可用标注提示：

```markdown
> ★ **必读**：这是理解后续内容的基础。
```

---

## 内容质量要求

### 代码示例

- 必须标注编程语言和运行环境
- 代码应可编译运行（或明确标注为伪代码）
- 关键行添加注释

```c
// 环境：STM32F407 + HAL 库
// 功能：配置 GPIO 输出
void LED_Init(void) {
    GPIO_InitTypeDef GPIO_InitStruct = {0};
    __HAL_RCC_GPIOA_CLK_ENABLE();           // 使能 GPIOA 时钟
    GPIO_InitStruct.Pin = GPIO_PIN_5;        // PA5
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;  // 推挽输出
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
}
```

### 图表

- 优先使用 Mermaid 图表（GitHub 原生支持）
- 复杂架构图可使用 ASCII art
- 避免直接粘贴截图（不利于版本控制和搜索）

```mermaid
graph TD
    A[应用层] --> B[RTOS]
    B --> C[HAL 驱动层]
    C --> D[硬件寄存器]
```

### 对比表格

使用 Markdown 表格进行技术对比，保持列对齐：

| 特性 | FreeRTOS | RT-Thread | Zephyr |
|------|----------|-----------|--------|
| 内核大小 | ~6KB | ~3KB(Nano) | ~10KB |
| 社区活跃度 | 非常高 | 高(国内) | 高 |
| 包管理 | 无 | Env工具 | West |
| 适合场景 | 通用MCU | IoT/国产替代 | 复杂IoT |

---

## Commit 规范

使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```
<type>(<scope>): <description>

[optional body]
```

| Type | 说明 | 示例 |
|------|------|------|
| `docs` | 文档新增或修改 | `docs(03-rtos): 添加 FreeRTOS 任务创建详解` |
| `fix` | 修正错误 | `fix(02-arm): 修正 Cortex-M 中断向量表描述` |
| `feat` | 新增功能 | `feat(08-tinyml): 添加 TFLite Micro 实战教程` |
| `style` | 格式调整 | `style: 统一文档模板格式` |
| `refactor` | 重构 | `refactor(04-linux): 重组 Buildroot 文档结构` |

---

## 代码审查清单

提交 PR 前，请自查：

- [ ] 文档遵循标准模板结构
- [ ] 文件命名符合规范（`XX-中文名称.md`）
- [ ] 代码示例已标注语言和环境
- [ ] Mermaid 图表语法正确
- [ ] 链接路径正确（相对路径）
- [ ] 思考题包含参考答案
- [ ] 已标注推荐等级
- [ ] 无错别字和语法错误

---

## 问题与讨论

- **Bug 报告**：请使用 [Issues](https://github.com/Qxy661/Embedded-Systems-Learning/issues) 提交
- **功能建议**：请在 Discussions 中发起讨论
- **内容纠错**：可直接提交 PR，无需提前讨论

---

## 许可证

提交的内容默认遵循本项目的 [MIT 许可证](LICENSE)。
