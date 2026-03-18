# ReActFlow

<p align="center">
  <strong>轻量级、可观测的 ReAct Agent 框架</strong>
</p>

<p align="center">
  <a href="#特性">特性</a> •
  <a href="#安装">安装</a> •
  <a href="#快速开始">快速开始</a> •
  <a href="#文档">文档</a> •
  <a href="#贡献">贡献</a>
</p>

---

## 特性

- 🚀 **5分钟上手** - 最少的代码即可开始
- 🔍 **完全可观测** - 追踪每一个思考、行动和观察
- 💰 **成本透明** - 实时Token使用量和成本追踪
- 🛠 **易于定制** - 使用简单的装饰器定义工具
- 🔄 **循环检测** - 自动检测陷入循环的Agent
- 📦 **零依赖核心** - 核心模块依赖最小化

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

# 创建Agent
agent = Agent(tools=[search])

# 执行任务
result = agent.run("法国的首都是什么？")
print(result.answer)
```

### 命令行使用

```bash
# 运行单个任务
reactflow run "计算 25 * 17"

# 启动交互模式
reactflow interactive

# 导出执行轨迹
reactflow run "什么是Python？" --export trajectory.json
```

## 内置工具

ReActFlow 自带多个内置工具：

| 工具 | 描述 |
|------|------|
| `search` | 搜索信息 |
| `calculator` | 计算数学表达式 |
| `datetime` | 获取当前日期时间 |
| `text_analyzer` | 文本分析 |

## 自定义工具

轻松创建自定义工具：

```python
from reactflow import Tool

@Tool.define
def my_tool(query: str, count: int = 5) -> str:
    """
    我的自定义工具描述。

    Args:
        query: 搜索查询
        count: 结果数量

    Returns:
        结果字符串
    """
    return f"找到 {count} 个关于 '{query}' 的结果"

# 使用
agent = Agent(tools=[my_tool])
```

## 追踪执行

每次执行都会生成完整的轨迹：

```python
result = agent.run("2+2等于几？")

# 获取轨迹
trajectory = agent.get_trajectory()

# 导出为 Markdown
trajectory.export("my_trajectory.md", format="markdown")

# 或导出为 JSON
trajectory.export("my_trajectory.json", format="json")
```

## 配置选项

```python
agent = Agent(
    tools=[search, calculator],
    model="gpt-4",           # LLM 模型
    max_steps=10,            # 最大推理步数
    debug=True,              # 启用调试输出
    temperature=0.7,         # LLM 温度
)
```

## 架构

```
ReActFlow 架构
│
├── Agent              # 主接口
│   ├── Engine         # ReAct 执行循环
│   ├── Tools          # 工具注册和执行
│   ├── State          # 执行状态追踪
│   └── Memory         # 对话记忆
│
└── CLI                # 命令行接口
```

## 为什么选择 ReActFlow？

| ReActFlow | 其他框架 |
|-----------|----------|
| 5行代码启动 | 20+行配置 |
| 完全可观测 | 黑盒执行 |
| 调试友好 | 难以追踪问题 |
| 成本透明 | Token消耗未知 |
| 最小依赖 | 重依赖链 |

## 贡献

欢迎贡献！请查看 [贡献指南](CONTRIBUTING.md) 了解详情。

## 许可证

MIT 许可证 - 详见 [LICENSE](LICENSE)。

---

<p align="center">
  由 AI Agent Research Team 用 ❤️ 制作
</p>