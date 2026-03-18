# ReActFlow

<p align="center">
  <strong>轻量级、可观测的 ReAct Agent 框架</strong>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README_CN.md">中文文档</a>
</p>

<p align="center">
  <a href="#特性">特性</a> •
  <a href="#安装">安装</a> •
  <a href="#快速开始">快速开始</a> •
  <a href="#架构设计">架构设计</a> •
  <a href="#核心流程">核心流程</a>
</p>

---

## 特性

- 🚀 **5分钟上手** - 最少代码即可开始
- 🔍 **完全可观测** - 追踪每一步思考、行动和观察
- 💰 **成本透明** - 实时追踪 Token 使用量和成本
- 🛠 **易于定制** - 使用简单装饰器定义工具
- 🔄 **循环检测** - 自动检测陷入循环的 Agent
- 📦 **零依赖核心** - 最小依赖，最大灵活性

## 安装

```bash
pip install reactflow
```

## 快速开始

### 基本使用

```python
from reactflow import Agent, Tool

# 定义自定义工具
@Tool.define
def search(query: str) -> str:
    """搜索信息"""
    return f"搜索结果: {query}"

# 创建 Agent
agent = Agent(tools=[search])

# 运行任务
result = agent.run("法国的首都是什么?")
print(result.answer)
```

### 命令行使用

```bash
# 运行单个任务
reactflow run "计算 25 * 17"

# 启动交互模式
reactflow interactive

# 导出执行轨迹
reactflow run "什么是Python?" --export trajectory.json
```

## 架构设计

ReActFlow 采用分层架构设计，核心组件清晰分离：

```
ReActFlow 架构
│
├── Agent（智能体）
│   ├── 入口点，管理工具和配置
│   └── 提供 run() 方法执行任务
│
├── Engine（执行引擎）
│   ├── ReAct 循环实现
│   ├── 思考 → 行动 → 观察 迭代
│   └── 终止条件判断
│
├── Tools（工具系统）
│   ├── 工具注册表
│   ├── 装饰器定义 @Tool.define
│   └── 内置工具库
│
├── State（状态管理）
│   ├── 执行状态追踪
│   ├── 步骤计数
│   └── Token 统计
│
├── Memory（记忆系统）
│   ├── 对话历史
│   └── 上下文管理
│
└── Result（结果输出）
    ├── 最终答案
    ├── 执行轨迹 Trajectory
    └── 导出（JSON/Markdown）
```

### 核心组件说明

| 组件 | 职责 | 关键方法 |
|------|------|----------|
| `Agent` | 对外接口，协调各组件 | `run()`, `add_tool()` |
| `ReActEngine` | 执行推理循环 | `execute()`, `should_continue()` |
| `Tool` | 工具注册与执行 | `define()`, `execute()` |
| `AgentState` | 状态追踪 | `add_step()`, `to_dict()` |
| `Trajectory` | 执行轨迹记录 | `to_markdown()`, `to_json()` |

## 核心流程

ReActFlow 实现了经典的 **ReAct（推理+行动）** 范式：

```
┌─────────────────────────────────────────────────────────────┐
│                     ReAct 执行循环                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    ┌──────────┐    ┌──────────┐    ┌──────────┐           │
│    │  Thought │───▶│  Action  │───▶│Observation│           │
│    │  (思考)  │    │  (行动)  │    │  (观察)   │           │
│    └──────────┘    └──────────┘    └──────────┘           │
│         ▲                                 │                 │
│         │                                 │                 │
│         └─────────────────────────────────┘                 │
│                    (循环直到完成)                            │
│                                                             │
│    终止条件：                                                │
│    1. Agent 调用 finish 工具                                │
│    2. 达到最大步数限制                                       │
│    3. 检测到循环                                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 执行步骤详解

1. **输入任务**: 用户提供自然语言任务
2. **Thought (思考)**: LLM 分析当前状态，决定下一步行动
3. **Action (行动)**: 调用工具执行具体操作
4. **Observation (观察)**: 获取工具执行结果
5. **循环迭代**: 重复 2-4 直到任务完成
6. **输出结果**: 返回最终答案和执行轨迹

### 示例执行流程

```
任务: "北京今天天气怎么样?"

Step 1:
  Thought: 我需要查询天气信息
  Action: weather("北京")
  Observation: 晴，温度 25°C，空气质量良好

Step 2:
  Thought: 我已获得天气信息，可以回答用户
  Action: finish("北京今天天气晴朗，温度25度，空气质量良好")

Result: 北京今天天气晴朗，温度25度，空气质量良好
```

## 内置工具

| 工具 | 描述 |
|------|------|
| `calculator` | 计算数学表达式 |
| `datetime` | 获取当前日期时间 |
| `finish` | 完成任务并返回答案 |

## 自定义工具

使用装饰器轻松创建自定义工具：

```python
from reactflow import Tool

@Tool.define
def my_tool(query: str, count: int = 5) -> str:
    """
    我的自定义工具

    Args:
        query: 搜索查询
        count: 返回结果数量

    Returns:
        结果字符串
    """
    return f"找到 {count} 条关于 '{query}' 的结果"

# 使用自定义工具
agent = Agent(tools=[my_tool])
```

## 执行轨迹追踪

每次执行都会生成完整的轨迹记录：

```python
result = agent.run("2+2等于几?")

# 获取轨迹
trajectory = agent.get_trajectory()

# 导出为 Markdown
trajectory.export("trajectory.md", format="markdown")

# 或导出为 JSON
trajectory.export("trajectory.json", format="json")
```

## 配置选项

```python
agent = Agent(
    tools=[search, calculator],
    model="gpt-4",           # LLM 模型
    max_steps=10,            # 最大推理步数
    debug=True,              # 启用调试输出
    temperature=0.7,         # LLM 温度参数
)
```

## 为什么选择 ReActFlow？

| ReActFlow | 其他框架 |
|-----------|----------|
| 5行代码启动 | 20+行配置 |
| 完全可观测 | 黑盒执行 |
| 调试友好 | 难以追踪问题 |
| 成本透明 | Token消耗未知 |
| 最小依赖 | 重依赖链 |

## 学术引用

本框架实现了 **ReAct（推理+行动）** 范式，来自以下论文：

> **ReAct: Synergizing Reasoning and Acting in Language Models**
>
> Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik R. Narasimhan, Yuan Cao
>
> *ICLR 2023*
>
> 论文链接: https://arxiv.org/abs/2210.03629

```bibtex
@inproceedings{yao2023react,
  title={ReAct: Synergizing Reasoning and Acting in Language Models},
  author={Yao, Shunyu and Zhao, Jeffrey and Yu, Dian and Du, Nan and Shafran, Izhak and Narasimhan, Karthik R and Cao, Yuan},
  booktitle={International Conference on Learning Representations (ICLR)},
  year={2023}
}
```

## 许可证

本项目采用 [MIT 许可证](LICENSE) 开源。

```
MIT License

Copyright (c) 2024 AI Agent Research Team

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

## 贡献

欢迎贡献代码！请查看 [贡献指南](CONTRIBUTING.md) 了解详情。

---

<p align="center">
  由 AI Agent Research Team 用 ❤️ 构建
</p>