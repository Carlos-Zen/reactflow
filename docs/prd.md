# ReAct Agent Framework - 产品需求文档 (PRD)

## 文档信息

| 项目 | 内容 |
|------|------|
| 产品名称 | ReActFlow |
| 版本 | v1.0 |
| 状态 | 规划中 |
| 作者 | AI Agent Research Team |
| 创建时间 | 2026-03-17 |

---

## 1. 产品概述

### 1.1 产品定位

ReActFlow是一个轻量级、易用、可观测的ReAct Agent框架，帮助开发者快速构建具备推理和行动能力的AI应用。

### 1.2 产品愿景

让每个开发者都能在5分钟内构建自己的AI Agent。

### 1.3 目标用户

- **主要用户**: 独立开发者、AI应用创业者
- **次要用户**: 企业技术团队、研究人员、学生

### 1.4 核心价值主张

| 价值 | 描述 |
|------|------|
| 极简上手 | 5行代码启动一个Agent |
| 完全可观测 | 每一步决策清晰可见 |
| 成本可控 | 实时Token消耗监控 |
| 高度可定制 | 灵活的工具和Prompt扩展 |

---

## 2. 用户故事

### 2.1 核心用户故事

#### US-001: 快速启动Agent
```
作为 开发者
我想要 用最少的代码启动Agent
以便于 快速验证想法
```
**验收标准**:
- 5行以内代码可启动Agent
- 支持pip安装
- 提供Hello World示例

#### US-002: 自定义工具
```
作为 开发者
我想要 轻松定义和注册自定义工具
以便于 Agent能执行我需要的操作
```
**验收标准**:
- 装饰器方式定义工具
- 自动生成工具描述
- 支持参数类型提示

#### US-003: 轨迹追踪
```
作为 开发者
我想要 查看Agent的完整执行轨迹
以便于 调试和优化Agent行为
```
**验收标准**:
- 记录每个Thought-Action-Observation
- 显示Token消耗
- 支持导出轨迹

#### US-004: 成本预估
```
作为 开发者
我想要 在运行前预估成本
以便于 控制API调用费用
```
**验收标准**:
- 显示预估Token数
- 显示预估费用
- 支持设置预算上限

#### US-005: 循环检测
```
作为 开发者
我想要 Agent能自动检测和打破循环
以便于 避免无限循环浪费资源
```
**验收标准**:
- 检测重复Action
- 检测相似Thought
- 自动终止并报错

### 2.2 进阶用户故事

#### US-006: 自定义Prompt模板
```
作为 高级开发者
我想要 自定义Prompt模板
以便于 优化Agent在特定场景的表现
```

#### US-007: 多模型支持
```
作为 开发者
我想要 支持多种LLM后端
以便于 灵活选择和切换模型
```

#### US-008: 并行工具调用
```
作为 开发者
我想要 支持并行调用多个工具
以便于 提高执行效率
```

#### US-009: 记忆管理
```
作为 开发者
我想要 Agent具备记忆能力
以便于 支持多轮对话和长期任务
```

#### US-010: Web调试界面
```
作为 开发者
我想要 通过Web界面调试Agent
以便于 更直观地观察和干预
```

---

## 3. 功能列表

### 3.1 核心功能 (MVP)

#### F-001: Agent核心引擎
| 字段 | 内容 |
|------|------|
| 功能描述 | ReAct循环的核心实现 |
| 优先级 | P0 |
| 依赖 | 无 |
| 验收标准 | Thought-Action-Observation循环正确执行 |

**子功能**:
- F-001-1: Prompt模板管理
- F-001-2: LLM调用封装
- F-001-3: Action解析执行
- F-001-4: 循环控制逻辑

#### F-002: 工具系统
| 字段 | 内容 |
|------|------|
| 功能描述 | 工具定义、注册、调用机制 |
| 优先级 | P0 |
| 依赖 | F-001 |
| 验收标准 | 自定义工具可正确注册和调用 |

**子功能**:
- F-002-1: 工具装饰器
- F-002-2: 工具注册表
- F-002-3: 参数验证
- F-002-4: 返回值处理

#### F-003: 内置工具集
| 字段 | 内容 |
|------|------|
| 功能描述 | 常用工具的内置实现 |
| 优先级 | P0 |
| 依赖 | F-002 |
| 验收标准 | 至少5个工具可用 |

**工具列表**:
| 工具名 | 功能 | 优先级 |
|--------|------|--------|
| search | 网络搜索 | P0 |
| calculator | 数学计算 | P0 |
| text_analyzer | 文本分析 | P1 |
| file_reader | 文件读取 | P1 |
| code_runner | 代码执行 | P2 |

#### F-004: 轨迹追踪
| 字段 | 内容 |
|------|------|
| 功能描述 | 记录和展示执行轨迹 |
| 优先级 | P0 |
| 依赖 | F-001 |
| 验收标准 | 完整轨迹可查看和导出 |

**子功能**:
- F-004-1: 轨迹数据结构
- F-004-2: 轨迹记录器
- F-004-3: 轨迹格式化输出
- F-004-4: 轨迹导出(JSON/Markdown)

#### F-005: 错误处理
| 字段 | 内容 |
|------|------|
| 功能描述 | 完善的错误处理机制 |
| 优先级 | P0 |
| 依赖 | F-001, F-002 |
| 验收标准 | 错误信息清晰，不崩溃 |

**子功能**:
- F-005-1: 工具执行错误处理
- F-005-2: LLM调用错误处理
- F-005-3: 超时处理
- F-005-4: 循环检测

#### F-006: CLI界面
| 字段 | 内容 |
|------|------|
| 功能描述 | 命令行交互界面 |
| 优先级 | P0 |
| 依赖 | F-001 |
| 验收标准 | 可通过CLI运行Agent |

**子功能**:
- F-006-1: 交互式REPL
- F-006-2: 单次执行模式
- F-006-3: 配置加载
- F-006-4: 输出格式化

### 3.2 增强功能 (v1.1)

#### F-007: 多模型支持
| 字段 | 内容 |
|------|------|
| 功能描述 | 支持多种LLM后端 |
| 优先级 | P1 |
| 依赖 | F-001 |
| 验收标准 | 至少支持3种LLM |

**支持列表**:
- OpenAI (GPT-4, GPT-3.5)
- Anthropic (Claude)
- 本地模型 (Ollama, LM Studio)

#### F-008: 成本监控
| 字段 | 内容 |
|------|------|
| 功能描述 | Token消耗统计和成本预估 |
| 优先级 | P1 |
| 依赖 | F-001, F-004 |
| 验收标准 | 实时显示Token消耗 |

#### F-009: 记忆管理基础
| 字段 | 内容 |
|------|------|
| 功能描述 | 基础的记忆管理能力 |
| 优先级 | P1 |
| 依赖 | F-001 |
| 验收标准 | 支持对话历史保存 |

### 3.3 高级功能 (v1.2+)

#### F-010: Web调试界面
| 字段 | 内容 |
|------|------|
| 功能描述 | 基于Web的可视化调试界面 |
| 优先级 | P2 |
| 依赖 | 全部核心功能 |
| 验收标准 | 可视化展示Agent执行过程 |

#### F-011: 并行工具调用
| 字段 | 内容 |
|------|------|
| 功能描述 | 支持同时调用多个独立工具 |
| 优先级 | P2 |
| 依赖 | F-002 |
| 验收标准 | 独立工具可并行执行 |

#### F-012: Agent模板库
| 字段 | 内容 |
|------|------|
| 功能描述 | 预定义的Agent模板 |
| 优先级 | P2 |
| 依赖 | F-001, F-002 |
| 验收标准 | 至少5个模板可用 |

---

## 4. 用户流程

### 4.1 快速开始流程

```
┌─────────────────────────────────────────────────────────┐
│                    Quick Start Flow                     │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. 安装                                                │
│     $ pip install reactflow                             │
│             │                                           │
│             ▼                                           │
│  2. 编写代码                                            │
│     from reactflow import Agent, Tool                   │
│                                                         │
│     @Tool.define                                        │
│     def search(query: str) -> str:                      │
│         return f"结果: {query}"                         │
│                                                         │
│     agent = Agent(tools=[search])                       │
│     agent.run("帮我搜索Python教程")                      │
│             │                                           │
│             ▼                                           │
│  3. 运行                                                │
│     $ python my_agent.py                                │
│             │                                           │
│             ▼                                           │
│  4. 查看结果                                            │
│     Thought: 用户想搜索Python教程                        │
│     Action: search("Python教程")                        │
│     Observation: 结果: Python教程                        │
│     Thought: 已获取搜索结果，可以回答用户                 │
│     Answer: 我找到了以下Python教程...                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 4.2 自定义工具流程

```
┌─────────────────────────────────────────────────────────┐
│                  Custom Tool Flow                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. 定义工具                                            │
│     @Tool.define(                                       │
│         name="my_tool",                                 │
│         description="工具描述"                           │
│     )                                                   │
│     def my_function(param1: str, param2: int) -> str:   │
│         # 工具逻辑                                       │
│         return result                                   │
│             │                                           │
│             ▼                                           │
│  2. 注册工具                                            │
│     agent = Agent(tools=[my_function])                  │
│             │                                           │
│             ▼                                           │
│  3. Agent自动识别                                       │
│     - 自动生成工具描述                                   │
│     - 自动生成参数说明                                   │
│     - 自动验证参数类型                                   │
│             │                                           │
│             ▼                                           │
│  4. Agent调用                                          │
│     Agent根据任务需要自动决定是否调用工具                  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 4.3 调试流程

```
┌─────────────────────────────────────────────────────────┐
│                    Debug Flow                           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. 启用调试模式                                        │
│     agent = Agent(tools=[...], debug=True)              │
│             │                                           │
│             ▼                                           │
│  2. 查看详细日志                                        │
│     [DEBUG] Prompt: ...                                 │
│     [DEBUG] LLM Response: ...                           │
│     [DEBUG] Parsed Action: ...                          │
│     [DEBUG] Tool Result: ...                            │
│             │                                           │
│             ▼                                           │
│  3. 分析轨迹                                            │
│     trajectory = agent.get_trajectory()                 │
│     print(trajectory.to_markdown())                     │
│             │                                           │
│             ▼                                           │
│  4. 导出分析                                            │
│     trajectory.export("debug_report.json")              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 5. UI/UX设计

### 5.1 CLI界面设计

#### 交互模式
```
╔═══════════════════════════════════════════════════════════╗
║                    ReActFlow Agent                        ║
╠═══════════════════════════════════════════════════════════╣
║                                                           ║
║  🎯 任务: 帮我分析Python的最新版本特性                     ║
║                                                           ║
║  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ ║
║                                                           ║
║  💭 Thought:                                              ║
║  用户想了解Python最新版本的特性，我需要先搜索相关信息       ║
║                                                           ║
║  🔧 Action: search("Python 3.12 new features")           ║
║                                                           ║
║  👁 Observation:                                          ║
║  Python 3.12引入了多项新特性，包括：改进的错误消息...      ║
║                                                           ║
║  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ ║
║                                                           ║
║  📊 统计: Steps: 1 | Tokens: 856 | Est. Cost: $0.02      ║
║                                                           ║
║  ⏳ 继续思考中...                                         ║
║                                                           ║
╚═══════════════════════════════════════════════════════════╝
```

#### 完成界面
```
╔═══════════════════════════════════════════════════════════╗
║                    ✅ 任务完成                             ║
╠═══════════════════════════════════════════════════════════╣
║                                                           ║
║  📝 结果:                                                 ║
║  Python 3.12的主要新特性包括：                             ║
║  1. 改进的错误消息和回溯...                                ║
║  2. 新的语法特性...                                        ║
║  3. 性能优化...                                            ║
║                                                           ║
║  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ ║
║                                                           ║
║  📊 执行统计:                                             ║
║  • 总步数: 3                                              ║
║  • 总Token: 2,456                                         ║
║  • 预估成本: $0.05                                        ║
║  • 执行时间: 12.3s                                        ║
║                                                           ║
║  💾 导出轨迹: reactflow run --export trajectory.json      ║
║                                                           ║
╚═══════════════════════════════════════════════════════════╝
```

### 5.2 Web调试界面设计 (v1.2+)

```
┌─────────────────────────────────────────────────────────┐
│  ReActFlow Debugger                           [─][□][×] │
├─────────────────────────────────────────────────────────┤
│ File  Edit  View  Run  Help                             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ ┌─────────────────────┬───────────────────────────────┐ │
│ │                     │                               │ │
│ │   任务输入区         │    执行轨迹可视化             │ │
│ │                     │                               │ │
│ │   [输入任务...]      │    Step 1 ──► Step 2 ──► ... │ │
│ │                     │    [Thought]                  │ │
│ │   [运行] [停止]      │    [Action]                   │ │
│ │                     │    [Observation]              │ │
│ │                     │                               │ │
│ ├─────────────────────┼───────────────────────────────┤ │
│ │                     │                               │ │
│ │   工具列表          │    Token消耗图表              │ │
│ │                     │                               │ │
│ │   ✓ search         │    ▓▓▓▓▓░░░░░  50%           │ │
│ │   ✓ calculator     │                               │ │
│ │   ○ file_reader    │    当前: 1,234 tokens         │ │
│ │                     │    预算: 5,000 tokens         │ │
│ │                     │                               │ │
│ └─────────────────────┴───────────────────────────────┘ │
│                                                         │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ 日志输出                                             │ │
│ │ [INFO] Agent started...                             │ │
│ │ [DEBUG] LLM response received                       │ │
│ │ [INFO] Action: search("query")                      │ │
│ └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## 6. API设计

### 6.1 核心API

#### Agent类
```python
class Agent:
    """ReAct Agent核心类"""

    def __init__(
        self,
        tools: List[Union[Tool, Callable]],
        model: str = "gpt-4",
        max_steps: int = 10,
        debug: bool = False,
        **kwargs
    ):
        """
        初始化Agent

        Args:
            tools: 工具列表
            model: LLM模型名称
            max_steps: 最大执行步数
            debug: 是否启用调试模式
        """
        pass

    def run(
        self,
        task: str,
        context: Optional[str] = None
    ) -> AgentResult:
        """
        执行任务

        Args:
            task: 任务描述
            context: 可选的上下文信息

        Returns:
            AgentResult: 执行结果
        """
        pass

    def run_stream(
        self,
        task: str,
        context: Optional[str] = None
    ) -> Iterator[AgentStep]:
        """
        流式执行任务

        Yields:
            AgentStep: 每一步的执行结果
        """
        pass

    def get_trajectory(self) -> Trajectory:
        """获取执行轨迹"""
        pass

    def reset(self):
        """重置Agent状态"""
        pass
```

#### Tool类
```python
class Tool:
    """工具基类"""

    @staticmethod
    def define(
        func: Optional[Callable] = None,
        *,
        name: Optional[str] = None,
        description: Optional[str] = None,
        parameters: Optional[Dict] = None
    ):
        """
        装饰器：定义工具

        @Tool.define
        def my_tool(query: str) -> str:
            return f"Result: {query}"
        """
        pass

    @property
    def name(self) -> str:
        """工具名称"""
        pass

    @property
    def description(self) -> str:
        """工具描述"""
        pass

    @property
    def parameters(self) -> Dict:
        """参数定义"""
        pass

    def execute(self, **kwargs) -> str:
        """执行工具"""
        pass
```

#### 结果类
```python
@dataclass
class AgentResult:
    """Agent执行结果"""
    success: bool
    answer: str
    trajectory: Trajectory
    total_tokens: int
    total_cost: float
    execution_time: float
    error: Optional[str] = None

@dataclass
class AgentStep:
    """单步执行结果"""
    step_number: int
    thought: str
    action: Optional[Action]
    observation: Optional[str]
    tokens_used: int

@dataclass
class Trajectory:
    """执行轨迹"""
    steps: List[AgentStep]
    task: str
    start_time: datetime
    end_time: datetime

    def to_markdown(self) -> str:
        """导出为Markdown"""
        pass

    def to_json(self) -> str:
        """导出为JSON"""
        pass

    def export(self, filepath: str):
        """导出到文件"""
        pass
```

### 6.2 配置API

```python
# 配置LLM
from reactflow import config

config.set_llm(
    provider="openai",  # openai, anthropic, ollama
    model="gpt-4",
    api_key="sk-...",
    temperature=0.7
)

# 配置预算
config.set_budget(
    max_tokens=10000,
    max_cost=1.0,  # USD
    alert_threshold=0.8  # 80%预警
)

# 配置记忆
config.set_memory(
    enabled=True,
    max_history=100,
    storage="local"  # local, redis, etc.
)
```

---

## 7. 数据结构设计

### 7.1 核心数据结构

#### 执行轨迹数据结构
```json
{
  "trajectory_id": "traj_abc123",
  "task": "帮我分析Python的最新版本特性",
  "start_time": "2026-03-17T10:30:00Z",
  "end_time": "2026-03-17T10:30:15Z",
  "status": "completed",
  "steps": [
    {
      "step_number": 1,
      "thought": "用户想了解Python最新版本特性，我需要先搜索",
      "action": {
        "tool": "search",
        "args": {"query": "Python 3.12 new features"}
      },
      "observation": "Python 3.12引入了...",
      "tokens": 856,
      "latency_ms": 1234
    },
    {
      "step_number": 2,
      "thought": "已获取搜索结果，可以总结回答",
      "action": null,
      "observation": null,
      "tokens": 432,
      "latency_ms": 567
    }
  ],
  "total_tokens": 1288,
  "total_cost": 0.03,
  "model": "gpt-4"
}
```

#### 工具定义数据结构
```json
{
  "name": "search",
  "description": "搜索网络获取信息",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "搜索关键词"
      }
    },
    "required": ["query"]
  },
  "returns": {
    "type": "string",
    "description": "搜索结果文本"
  }
}
```

### 7.2 配置文件结构

```yaml
# reactflow.yaml
agent:
  name: "MyAgent"
  model: "gpt-4"
  max_steps: 10
  timeout: 300

llm:
  provider: "openai"
  model: "gpt-4"
  temperature: 0.7
  max_tokens: 4096

tools:
  builtin:
    - search
    - calculator
  custom:
    - path: "./my_tools.py"

memory:
  enabled: true
  backend: "local"
  max_history: 100

logging:
  level: "INFO"
  file: "reactflow.log"

budget:
  max_tokens: 100000
  max_cost: 10.0
```

---

## 8. 非功能需求

### 8.1 性能需求

| 指标 | 要求 | 备注 |
|------|------|------|
| 启动时间 | < 1s | 不含LLM调用 |
| 单步响应 | < 5s | 含LLM调用 |
| 内存占用 | < 100MB | 基础框架 |
| 并发支持 | 10+ | 多Agent并行 |

### 8.2 可靠性需求

| 指标 | 要求 |
|------|------|
| 错误恢复 | 100% |
| 数据持久化 | 不丢失 |
| 循环检测 | 准确率 > 95% |

### 8.3 安全性需求

- API Key加密存储
- 敏感信息过滤
- 工具权限控制
- 代码注入防护

### 8.4 兼容性需求

- Python 3.8+
- Windows/macOS/Linux
- 支持主流LLM API

---

## 9. 发布计划

### 9.1 版本规划

| 版本 | 时间 | 功能范围 |
|------|------|----------|
| v0.1.0 | Week 2 | 基础框架+CLI |
| v0.5.0 | Week 4 | 完整MVP |
| v1.0.0 | Week 6 | 正式发布版 |
| v1.1.0 | Week 8 | 增强功能 |
| v1.2.0 | Week 12 | Web界面 |

### 9.2 里程碑

```
Week 1-2: 核心开发
├── Agent核心引擎
├── 工具系统
└── 基础CLI

Week 3-4: 功能完善
├── 内置工具集
├── 错误处理
├── 轨迹追踪
└── 文档编写

Week 5-6: 测试与发布
├── 单元测试
├── 集成测试
├── 文档完善
└── v1.0发布
```

---

## 10. 附录

### 10.1 术语表

| 术语 | 定义 |
|------|------|
| ReAct | Reasoning + Acting，推理与行动交替范式 |
| Trajectory | Agent执行的完整轨迹 |
| Thought | Agent的思考步骤 |
| Action | Agent的行动步骤 |
| Observation | 行动的观察结果 |

### 10.2 参考资料

- ReAct论文: https://arxiv.org/abs/2210.03629
- LangChain文档: https://python.langchain.com/
- OpenAI API文档: https://platform.openai.com/docs/

---

*PRD版本: v1.0*
*创建时间: 2026-03-17*