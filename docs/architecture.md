# ReAct Agent Framework - 技术架构设计

## 文档信息

| 项目 | 内容 |
|------|------|
| 产品名称 | ReActFlow |
| 版本 | v1.0 |
| 作者 | AI Agent Research Team |
| 创建时间 | 2026-03-17 |

---

## 1. 架构概述

### 1.1 设计原则

| 原则 | 描述 |
|------|------|
| **极简主义** | 核心代码不超过1000行，易于理解和维护 |
| **零依赖核心** | 核心模块仅依赖Python标准库 |
| **渐进式复杂度** | 从简单到复杂，用户按需使用高级功能 |
| **完全可观测** | 每一步操作都有日志和轨迹记录 |
| **生产就绪** | 内置错误处理、重试、超时机制 |

### 1.2 架构全景图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           ReActFlow Architecture                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                        Application Layer                          │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────────┐ │  │
│  │  │   CLI App   │  │  Web App    │  │      SDK Integration       │ │  │
│  │  │  (click)    │  │  (FastAPI)  │  │      (Direct Import)       │ │  │
│  │  └──────┬──────┘  └──────┬──────┘  └─────────────┬───────────────┘ │  │
│  └─────────┼────────────────┼───────────────────────┼─────────────────┘  │
│            │                │                       │                    │
│            ▼                ▼                       ▼                    │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                          Core Layer                               │  │
│  │  ┌─────────────────────────────────────────────────────────────┐  │  │
│  │  │                     Agent Engine                             │  │  │
│  │  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌───────────┐ │  │  │
│  │  │  │  Prompt    │ │    LLM     │ │   Action   │ │   Loop    │ │  │  │
│  │  │  │  Manager   │ │   Client   │ │  Executor  │ │ Controller│ │  │  │
│  │  │  └────────────┘ └────────────┘ └────────────┘ └───────────┘ │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  │                                                                    │  │
│  │  ┌─────────────────────────────────────────────────────────────┐  │  │
│  │  │                     Tool System                              │  │  │
│  │  │  ┌────────────┐ ┌────────────┐ ┌────────────┐              │  │  │
│  │  │  │  Registry  │ │  Validator │ │  Executor  │              │  │  │
│  │  │  └────────────┘ └────────────┘ └────────────┘              │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  │                                                                    │  │
│  │  ┌─────────────────────────────────────────────────────────────┐  │  │
│  │  │                   Memory System                              │  │  │
│  │  │  ┌────────────┐ ┌────────────┐ ┌────────────┐              │  │  │
│  │  │  │   Short    │ │   Long     │ │   Vector   │              │  │  │
│  │  │  │   Term     │ │   Term     │ │   Store    │              │  │  │
│  │  │  └────────────┘ └────────────┘ └────────────┘              │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                      Infrastructure Layer                         │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐    │  │
│  │  │  Tracing   │ │  Logging   │ │  Metrics   │ │  Config    │    │  │
│  │  │  System    │ │  System    │ │  Collector │ │  Manager   │    │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────┘    │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                        External Services                          │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐    │  │
│  │  │  OpenAI    │ │ Anthropic  │ │   Ollama   │ │  Vector    │    │  │
│  │  │   API      │ │   API      │ │   Local    │ │   DB       │    │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────┘    │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 技术栈选择

### 2.1 核心技术栈

| 层级 | 技术 | 选择理由 |
|------|------|----------|
| **语言** | Python 3.8+ | AI生态主流，LLM SDK支持完善 |
| **CLI框架** | Click / Typer | 简洁优雅，自动生成帮助 |
| **Web框架** | FastAPI | 高性能，自动API文档 |
| **异步** | asyncio | 支持流式响应，并发执行 |
| **配置** | Pydantic | 类型安全，自动验证 |
| **日志** | loguru | 简单易用，功能丰富 |
| **测试** | pytest | 生态完善，插件丰富 |

### 2.2 可选依赖

| 功能 | 技术 | 备注 |
|------|------|------|
| 向量存储 | ChromaDB | 轻量级，嵌入式 |
| 缓存 | Redis / SQLite | 结果缓存 |
| 搜索 | DuckDuckGo API | 免费无需Key |
| 代码执行 | Docker / E2B | 安全沙盒 |

### 2.3 LLM支持

```python
# 多LLM后端支持
SUPPORTED_LLM_PROVIDERS = {
    "openai": {
        "models": ["gpt-4", "gpt-4-turbo", "gpt-3.5-turbo"],
        "sdk": "openai",
    },
    "anthropic": {
        "models": ["claude-3-opus", "claude-3-sonnet", "claude-3-haiku"],
        "sdk": "anthropic",
    },
    "ollama": {
        "models": ["llama3", "mistral", "codellama"],
        "sdk": "ollama",
    },
    "custom": {
        "models": "any",
        "sdk": "openai-compatible",
    }
}
```

---

## 3. 核心模块设计

### 3.1 Agent Engine

#### 3.1.1 类图

```
┌─────────────────────────────────────────────────────────────┐
│                        Agent Engine                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    <<interface>>                     │   │
│  │                    IAgentEngine                      │   │
│  │─────────────────────────────────────────────────────│   │
│  │+ run(task: str) -> AgentResult                      │   │
│  │+ run_stream(task: str) -> Iterator[AgentStep]       │   │
│  │+ reset() -> None                                    │   │
│  │+ get_trajectory() -> Trajectory                     │   │
│  └──────────────────────┬──────────────────────────────┘   │
│                         │ implements                        │
│                         ▼                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   ReActEngine                        │   │
│  │─────────────────────────────────────────────────────│   │
│  │- prompt_manager: PromptManager                      │   │
│  │- llm_client: LLMClient                              │   │
│  │- tool_registry: ToolRegistry                        │   │
│  │- memory: MemorySystem                               │   │
│  │- loop_controller: LoopController                    │   │
│  │- tracer: Tracer                                     │   │
│  │─────────────────────────────────────────────────────│   │
│  │+ run(task: str) -> AgentResult                      │   │
│  │+ run_stream(task: str) -> Iterator[AgentStep]       │   │
│  │+ reset() -> None                                    │   │
│  │+ get_trajectory() -> Trajectory                     │   │
│  │- _think() -> str                                    │   │
│  │- _act() -> Action                                   │   │
│  │- _observe(action: Action) -> str                    │   │
│  │- _should_continue() -> bool                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### 3.1.2 核心流程伪代码

```python
class ReActEngine:
    """ReAct核心引擎实现"""

    async def run(self, task: str) -> AgentResult:
        """
        执行ReAct循环

        核心流程：
        1. 初始化状态
        2. 循环：思考 -> 行动 -> 观察
        3. 检测终止条件
        4. 返回结果
        """
        # 初始化
        self.tracer.start(task)
        state = AgentState(task=task)

        try:
            while not self._should_terminate(state):
                # 思考阶段
                thought = await self._think(state)
                state.add_thought(thought)
                self.tracer.log_thought(thought)

                # 行动阶段
                action = await self._act(state, thought)

                if action.is_finish():
                    # 任务完成
                    break

                state.add_action(action)
                self.tracer.log_action(action)

                # 观察阶段
                observation = await self._observe(action)
                state.add_observation(observation)
                self.tracer.log_observation(observation)

                # 检查循环
                if self._detect_loop(state):
                    raise LoopDetectedError(state.get_loop_info())

            return AgentResult(
                success=True,
                answer=state.get_final_answer(),
                trajectory=self.tracer.get_trajectory(),
                total_tokens=state.total_tokens,
                total_cost=state.total_cost
            )

        except Exception as e:
            self.tracer.log_error(e)
            return AgentResult(
                success=False,
                error=str(e),
                trajectory=self.tracer.get_trajectory()
            )

    async def _think(self, state: AgentState) -> str:
        """生成思考"""
        prompt = self.prompt_manager.build_thought_prompt(
            task=state.task,
            history=state.history,
            tools=self.tool_registry.get_descriptions()
        )
        response = await self.llm_client.generate(prompt)
        return self._parse_thought(response)

    async def _act(self, state: AgentState, thought: str) -> Action:
        """解析并返回行动"""
        prompt = self.prompt_manager.build_action_prompt(
            thought=thought,
            tools=self.tool_registry.get_descriptions()
        )
        response = await self.llm_client.generate(prompt)
        return self._parse_action(response)

    async def _observe(self, action: Action) -> str:
        """执行行动并获取观察"""
        tool = self.tool_registry.get(action.tool_name)
        result = await tool.execute(**action.args)
        return result
```

### 3.2 Tool System

#### 3.2.1 架构图

```
┌─────────────────────────────────────────────────────────────┐
│                       Tool System                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                   Tool Registry                        │  │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐     │  │
│  │  │ search  │ │ calc    │ │  file   │ │ custom  │     │  │
│  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘     │  │
│  │       │           │           │           │           │  │
│  └───────┼───────────┼───────────┼───────────┼───────────┘  │
│          │           │           │           │              │
│          ▼           ▼           ▼           ▼              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                   Tool Interface                       │  │
│  │  + name: str                                           │  │
│  │  + description: str                                    │  │
│  │  + parameters: Dict                                    │  │
│  │  + execute(**kwargs) -> str                           │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                   Tool Executor                        │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │  │
│  │  │  Validator  │  │   Runner    │  │  ErrorHandler│   │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘   │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### 3.2.2 核心实现

```python
from typing import Callable, Dict, Any, Optional
from dataclasses import dataclass
import inspect

@dataclass
class ToolParameter:
    """工具参数定义"""
    name: str
    type: str
    description: str
    required: bool = True
    default: Any = None

@dataclass
class ToolDefinition:
    """工具完整定义"""
    name: str
    description: str
    parameters: list[ToolParameter]
    func: Callable

class Tool:
    """工具基类"""

    _registry: Dict[str, ToolDefinition] = {}

    @classmethod
    def define(
        cls,
        func: Optional[Callable] = None,
        *,
        name: Optional[str] = None,
        description: Optional[str] = None
    ):
        """
        装饰器：将函数注册为工具

        @Tool.define
        def search(query: str) -> str:
            '''搜索网络获取信息'''
            return f"搜索结果: {query}"
        """
        def decorator(f: Callable) -> Callable:
            tool_name = name or f.__name__
            tool_desc = description or inspect.getdoc(f) or f.__name__

            # 解析参数
            params = cls._parse_parameters(f)

            # 注册工具
            cls._registry[tool_name] = ToolDefinition(
                name=tool_name,
                description=tool_desc,
                parameters=params,
                func=f
            )

            return f

        if func is not None:
            return decorator(func)
        return decorator

    @staticmethod
    def _parse_parameters(func: Callable) -> list[ToolParameter]:
        """从函数签名解析参数"""
        sig = inspect.signature(func)
        params = []

        for name, param in sig.parameters.items():
            # 获取类型
            param_type = "string"
            if param.annotation != inspect.Parameter.empty:
                type_map = {
                    str: "string",
                    int: "integer",
                    float: "number",
                    bool: "boolean",
                    list: "array",
                    dict: "object"
                }
                param_type = type_map.get(param.annotation, "string")

            # 获取默认值
            required = param.default == inspect.Parameter.empty
            default = None if required else param.default

            params.append(ToolParameter(
                name=name,
                type=param_type,
                description=f"参数 {name}",
                required=required,
                default=default
            ))

        return params

    @classmethod
    def get(cls, name: str) -> Optional[ToolDefinition]:
        """获取工具定义"""
        return cls._registry.get(name)

    @classmethod
    def list(cls) -> Dict[str, ToolDefinition]:
        """列出所有工具"""
        return cls._registry.copy()

    @classmethod
    def get_openai_tools_format(cls) -> list[Dict]:
        """获取OpenAI函数调用格式"""
        tools = []
        for name, tool in cls._registry.items():
            tools.append({
                "type": "function",
                "function": {
                    "name": tool.name,
                    "description": tool.description,
                    "parameters": {
                        "type": "object",
                        "properties": {
                            p.name: {
                                "type": p.type,
                                "description": p.description
                            }
                            for p in tool.parameters
                        },
                        "required": [
                            p.name for p in tool.parameters if p.required
                        ]
                    }
                }
            })
        return tools


# 内置工具
@Tool.define
def search(query: str) -> str:
    """搜索网络获取信息

    Args:
        query: 搜索关键词

    Returns:
        搜索结果文本
    """
    # 实际实现会调用搜索API
    return f"搜索 '{query}' 的结果..."

@Tool.define
def calculator(expression: str) -> str:
    """计算数学表达式

    Args:
        expression: 数学表达式，如 "2+2" 或 "sqrt(16)"

    Returns:
        计算结果
    """
    try:
        import math
        result = eval(expression, {"__builtins__": {}, "sqrt": math.sqrt})
        return str(result)
    except Exception as e:
        return f"计算错误: {e}"

@Tool.define
def finish(answer: str) -> str:
    """完成任务并返回答案

    Args:
        answer: 最终答案

    Returns:
        确认消息
    """
    return f"[FINISH] {answer}"
```

### 3.3 Prompt Management

#### 3.3.1 Prompt模板设计

```python
# 系统提示词
SYSTEM_PROMPT = """你是一个ReAct智能助手，能够通过"思考-行动-观察"循环来解决复杂问题。

## 你的能力
- 深度思考：分析问题，制定计划
- 执行行动：使用工具获取信息
- 观察反馈：根据结果调整策略

## 可用工具
{tools_description}

## 响应格式
你必须按以下格式响应：

Thought: [你的思考过程]
Action: [工具名称]
Action Input: [工具参数JSON]

或者当你有最终答案时：

Thought: [最终思考]
Final Answer: [你的最终答案]

## 重要规则
1. 每次只能执行一个行动
2. 行动必须是可用工具之一
3. 参数必须是有效的JSON格式
4. 如果任务完成，使用"Final Answer"结束
"""

# 思考提示词模板
THOUGHT_PROMPT = """## 任务
{task}

## 历史记录
{history}

## 当前状态
请思考下一步应该做什么。

Response:"""

# 行动提示词模板
ACTION_PROMPT = """## 思考
{thought}

## 可用工具
{tools}

## 要求
根据上述思考，选择要执行的行动。

格式：
Action: [工具名称]
Action Input: {参数JSON}

Response:"""
```

#### 3.3.2 Prompt Manager实现

```python
class PromptManager:
    """Prompt模板管理器"""

    def __init__(self, custom_prompts: Optional[Dict] = None):
        self.prompts = {
            "system": SYSTEM_PROMPT,
            "thought": THOUGHT_PROMPT,
            "action": ACTION_PROMPT
        }
        if custom_prompts:
            self.prompts.update(custom_prompts)

    def build_system_prompt(self, tools: List[ToolDefinition]) -> str:
        """构建系统提示词"""
        tools_desc = self._format_tools(tools)
        return self.prompts["system"].format(tools_description=tools_desc)

    def build_thought_prompt(
        self,
        task: str,
        history: List[Dict],
        tools: List[ToolDefinition]
    ) -> List[Dict]:
        """构建思考提示词"""
        messages = [
            {"role": "system", "content": self.build_system_prompt(tools)}
        ]

        # 添加历史记录
        for step in history:
            messages.append({
                "role": "user",
                "content": f"Thought: {step['thought']}"
            })
            if step.get("action"):
                messages.append({
                    "role": "assistant",
                    "content": f"Action: {step['action']}\nAction Input: {step['action_input']}"
                })
            if step.get("observation"):
                messages.append({
                    "role": "user",
                    "content": f"Observation: {step['observation']}"
                })

        # 添加当前思考请求
        messages.append({
            "role": "user",
            "content": "请继续思考下一步..."
        })

        return messages

    def _format_tools(self, tools: List[ToolDefinition]) -> str:
        """格式化工具描述"""
        lines = []
        for tool in tools:
            params_desc = ", ".join(
                f"{p.name}: {p.type}"
                for p in tool.parameters
            )
            lines.append(f"- {tool.name}({params_desc}): {tool.description}")
        return "\n".join(lines)
```

### 3.4 Loop Controller

```python
class LoopController:
    """循环控制器 - 检测和处理无限循环"""

    def __init__(
        self,
        max_steps: int = 10,
        repeat_threshold: int = 3,
        similarity_threshold: float = 0.9
    ):
        self.max_steps = max_steps
        self.repeat_threshold = repeat_threshold
        self.similarity_threshold = similarity_threshold

    def should_continue(self, state: AgentState) -> bool:
        """判断是否应该继续执行"""
        # 检查步数限制
        if state.step_count >= self.max_steps:
            return False

        return True

    def detect_loop(self, state: AgentState) -> Optional[LoopInfo]:
        """检测是否陷入循环"""
        # 检测完全重复的行动
        action_history = [s.action for s in state.steps if s.action]
        if len(action_history) >= self.repeat_threshold:
            recent = action_history[-self.repeat_threshold:]
            if self._all_same(recent):
                return LoopInfo(
                    type="exact_repeat",
                    actions=recent
                )

        # 检测相似思考
        thought_history = [s.thought for s in state.steps if s.thought]
        if len(thought_history) >= 2:
            similarity = self._calculate_similarity(
                thought_history[-1],
                thought_history[-2]
            )
            if similarity > self.similarity_threshold:
                return LoopInfo(
                    type="similar_thought",
                    similarity=similarity
                )

        return None

    @staticmethod
    def _all_same(actions: List[Action]) -> bool:
        """检查行动是否完全相同"""
        if not actions:
            return False
        first = actions[0]
        return all(a == first for a in actions[1:])

    @staticmethod
    def _calculate_similarity(text1: str, text2: str) -> float:
        """计算文本相似度（简化版）"""
        # 使用简单的词汇重叠
        words1 = set(text1.lower().split())
        words2 = set(text2.lower().split())
        if not words1 or not words2:
            return 0.0
        intersection = words1 & words2
        union = words1 | words2
        return len(intersection) / len(union)
```

### 3.5 Memory System

```python
from abc import ABC, abstractmethod
from typing import List, Optional
from dataclasses import dataclass, field
from datetime import datetime
import json

@dataclass
class Memory:
    """记忆单元"""
    content: str
    timestamp: datetime = field(default_factory=datetime.now)
    metadata: dict = field(default_factory=dict)

class MemorySystem(ABC):
    """记忆系统抽象基类"""

    @abstractmethod
    def add(self, memory: Memory) -> None:
        """添加记忆"""
        pass

    @abstractmethod
    def get_recent(self, n: int = 10) -> List[Memory]:
        """获取最近n条记忆"""
        pass

    @abstractmethod
    def search(self, query: str, k: int = 5) -> List[Memory]:
        """搜索相关记忆"""
        pass

    @abstractmethod
    def clear(self) -> None:
        """清空记忆"""
        pass

class ShortTermMemory(MemorySystem):
    """短期记忆 - 有限长度的对话历史"""

    def __init__(self, max_size: int = 100):
        self.max_size = max_size
        self.memories: List[Memory] = []

    def add(self, memory: Memory) -> None:
        self.memories.append(memory)
        if len(self.memories) > self.max_size:
            self.memories.pop(0)

    def get_recent(self, n: int = 10) -> List[Memory]:
        return self.memories[-n:]

    def search(self, query: str, k: int = 5) -> List[Memory]:
        # 简单的关键词匹配
        results = []
        query_lower = query.lower()
        for m in reversed(self.memories):
            if query_lower in m.content.lower():
                results.append(m)
                if len(results) >= k:
                    break
        return results

    def clear(self) -> None:
        self.memories.clear()

    def to_messages(self) -> List[Dict]:
        """转换为LLM消息格式"""
        return [
            {"role": m.metadata.get("role", "user"), "content": m.content}
            for m in self.memories
        ]

class LongTermMemory(MemorySystem):
    """长期记忆 - 持久化存储"""

    def __init__(self, storage_path: str = "memory.json"):
        self.storage_path = storage_path
        self.memories: List[Memory] = []
        self._load()

    def _load(self):
        """从文件加载"""
        import os
        if os.path.exists(self.storage_path):
            with open(self.storage_path, "r", encoding="utf-8") as f:
                data = json.load(f)
                self.memories = [
                    Memory(
                        content=m["content"],
                        timestamp=datetime.fromisoformat(m["timestamp"]),
                        metadata=m.get("metadata", {})
                    )
                    for m in data
                ]

    def _save(self):
        """保存到文件"""
        data = [
            {
                "content": m.content,
                "timestamp": m.timestamp.isoformat(),
                "metadata": m.metadata
            }
            for m in self.memories
        ]
        with open(self.storage_path, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=2)

    def add(self, memory: Memory) -> None:
        self.memories.append(memory)
        self._save()

    def get_recent(self, n: int = 10) -> List[Memory]:
        return sorted(self.memories, key=lambda m: m.timestamp, reverse=True)[:n]

    def search(self, query: str, k: int = 5) -> List[Memory]:
        # TODO: 实现向量搜索
        return self.get_recent(k)

    def clear(self) -> None:
        self.memories.clear()
        self._save()
```

---

## 4. 数据流设计

### 4.1 核心执行流程

```
┌─────────────────────────────────────────────────────────────┐
│                    ReAct Execution Flow                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  User Input                                                 │
│      │                                                      │
│      ▼                                                      │
│  ┌───────────┐                                             │
│  │  Agent    │                                             │
│  │  .run()   │                                             │
│  └─────┬─────┘                                             │
│        │                                                    │
│        ▼                                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Step 1: Initialize                                  │   │
│  │  ├── Create AgentState                               │   │
│  │  ├── Initialize Tracer                               │   │
│  │  └── Build System Prompt                             │   │
│  └─────────────────────┬───────────────────────────────┘   │
│                        │                                    │
│                        ▼                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Step 2: Think                                       │   │
│  │  ├── Build Thought Prompt                            │   │
│  │  ├── Call LLM                                        │   │
│  │  ├── Parse Thought                                   │   │
│  │  └── Log Thought                                     │   │
│  └─────────────────────┬───────────────────────────────┘   │
│                        │                                    │
│                        ▼                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Step 3: Decide                                      │   │
│  │  ├── Parse Action from Thought                       │   │
│  │  ├── Check if Final Answer                           │   │
│  │  └── If Final Answer -> Return                       │   │
│  └─────────────────────┬───────────────────────────────┘   │
│                        │                                    │
│                        ▼                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Step 4: Act                                         │   │
│  │  ├── Validate Action Parameters                      │   │
│  │  ├── Execute Tool                                    │   │
│  │  ├── Get Observation                                 │   │
│  │  └── Log Action & Observation                        │   │
│  └─────────────────────┬───────────────────────────────┘   │
│                        │                                    │
│                        ▼                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Step 5: Check Loop                                  │   │
│  │  ├── Check Step Count                                │   │
│  │  ├── Detect Loop Pattern                             │   │
│  │  └── If Loop -> Break or Error                       │   │
│  └─────────────────────┬───────────────────────────────┘   │
│                        │                                    │
│           ┌────────────┴────────────┐                      │
│           │                         │                      │
│           ▼                         ▼                      │
│    Continue Loop             Terminate                      │
│        │                         │                          │
│        │                         ▼                          │
│        │              ┌─────────────────────┐              │
│        │              │  Step 6: Return     │              │
│        │              │  ├── Build Result   │              │
│        │              │  ├── Get Trajectory │              │
│        │              │  └── Return         │              │
│        │              └─────────────────────┘              │
│        │                                                   │
│        └──────────────► Go to Step 2                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 数据结构

```python
@dataclass
class AgentState:
    """Agent运行状态"""
    task: str
    steps: List[AgentStep] = field(default_factory=list)
    total_tokens: int = 0
    total_cost: float = 0.0
    start_time: datetime = field(default_factory=datetime.now)

    @property
    def step_count(self) -> int:
        return len(self.steps)

    @property
    def history(self) -> List[Dict]:
        """获取历史记录"""
        return [
            {
                "thought": step.thought,
                "action": step.action.tool_name if step.action else None,
                "action_input": step.action.args if step.action else None,
                "observation": step.observation
            }
            for step in self.steps
        ]

    def add_thought(self, thought: str):
        """添加思考"""
        if self.steps and not self.steps[-1].thought:
            self.steps[-1].thought = thought
        else:
            self.steps.append(AgentStep(
                step_number=len(self.steps) + 1,
                thought=thought
            ))

    def add_action(self, action: Action):
        """添加行动"""
        if self.steps:
            self.steps[-1].action = action

    def add_observation(self, observation: str):
        """添加观察"""
        if self.steps:
            self.steps[-1].observation = observation

@dataclass
class AgentStep:
    """单步执行记录"""
    step_number: int
    thought: Optional[str] = None
    action: Optional[Action] = None
    observation: Optional[str] = None
    tokens_used: int = 0
    latency_ms: int = 0

@dataclass
class Action:
    """行动定义"""
    tool_name: str
    args: Dict[str, Any]

    def is_finish(self) -> bool:
        return self.tool_name == "finish"

    def to_json(self) -> str:
        import json
        return json.dumps({
            "tool": self.tool_name,
            "args": self.args
        })

    @classmethod
    def from_json(cls, json_str: str) -> 'Action':
        import json
        data = json.loads(json_str)
        return cls(
            tool_name=data["tool"],
            args=data.get("args", {})
        )
```

---

## 5. 部署架构

### 5.1 开发环境

```
┌─────────────────────────────────────────────────────────────┐
│                    Development Environment                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Developer Machine                   │   │
│  │  ┌──────────────┐  ┌──────────────┐                 │   │
│  │  │  Python 3.8+ │  │  Virtual Env │                 │   │
│  │  └──────────────┘  └──────────────┘                 │   │
│  │                                                     │   │
│  │  ┌──────────────────────────────────────────────┐  │   │
│  │  │  ReActFlow Framework                         │  │   │
│  │  │  ├── src/reactflow/                         │  │   │
│  │  │  ├── tests/                                 │  │   │
│  │  │  ├── docs/                                  │  │   │
│  │  │  └── examples/                              │  │   │
│  │  └──────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  External Services                   │   │
│  │  ┌──────────────┐  ┌──────────────┐                 │   │
│  │  │  OpenAI API  │  │   .env       │                 │   │
│  │  └──────────────┘  └──────────────┘                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 生产部署

```
┌─────────────────────────────────────────────────────────────┐
│                   Production Deployment                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    Load Balancer                     │   │
│  └──────────────────────────┬──────────────────────────┘   │
│                              │                              │
│              ┌───────────────┼───────────────┐             │
│              │               │               │             │
│              ▼               ▼               ▼             │
│  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐  │
│  │  API Server 1  │ │  API Server 2  │ │  API Server N  │  │
│  │  ┌──────────┐  │ │  ┌──────────┐  │ │  ┌──────────┐  │  │
│  │  │ FastAPI  │  │ │  │ FastAPI  │  │ │  │ FastAPI  │  │  │
│  │  │ Uvicorn  │  │ │  │ Uvicorn  │  │ │  │ Uvicorn  │  │  │
│  │  └──────────┘  │ │  └──────────┘  │ │  └──────────┘  │  │
│  └───────┬────────┘ └───────┬────────┘ └───────┬────────┘  │
│          │                  │                  │           │
│          └──────────────────┼──────────────────┘           │
│                             │                               │
│                             ▼                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Shared Services                     │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐            │   │
│  │  │  Redis   │ │   DB     │ │  Vector  │            │   │
│  │  │  Cache   │ │  SQLite  │ │   DB     │            │   │
│  │  └──────────┘ └──────────┘ └──────────┘            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  External LLM APIs                   │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐            │   │
│  │  │  OpenAI  │ │Anthropic │ │  Ollama  │            │   │
│  │  └──────────┘ └──────────┘ └──────────┘            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 安全设计

### 6.1 安全考虑

| 安全领域 | 措施 |
|----------|------|
| **API密钥保护** | 环境变量存储，不硬编码 |
| **输入验证** | 所有输入经过验证和清理 |
| **工具权限** | 工具白名单机制 |
| **代码注入** | 禁止eval执行用户代码 |
| **资源限制** | 超时、步数限制 |
| **日志脱敏** | 敏感信息不记录 |

### 6.2 安全实现

```python
import os
from functools import lru_cache

class SecureConfig:
    """安全配置管理"""

    @staticmethod
    @lru_cache()
    def get_api_key(provider: str) -> str:
        """安全获取API密钥"""
        key_map = {
            "openai": "OPENAI_API_KEY",
            "anthropic": "ANTHROPIC_API_KEY"
        }
        env_var = key_map.get(provider)
        if not env_var:
            raise ValueError(f"Unknown provider: {provider}")

        key = os.environ.get(env_var)
        if not key:
            raise ValueError(f"Missing API key: {env_var}")

        return key

class InputValidator:
    """输入验证器"""

    @staticmethod
    def sanitize_query(query: str) -> str:
        """清理查询输入"""
        # 移除潜在的恶意字符
        dangerous_chars = ["<", ">", "{", "}", ";", "`"]
        result = query
        for char in dangerous_chars:
            result = result.replace(char, "")
        return result.strip()

    @staticmethod
    def validate_action(action: Action, allowed_tools: set) -> bool:
        """验证行动是否允许"""
        if action.tool_name not in allowed_tools:
            raise SecurityError(f"Tool not allowed: {action.tool_name}")
        return True
```

---

## 7. 性能优化

### 7.1 优化策略

| 优化点 | 策略 |
|--------|------|
| **LLM调用** | 流式响应、并行调用 |
| **缓存** | 相似查询缓存、结果缓存 |
| **Prompt** | 压缩历史、动态截断 |
| **记忆** | 分层存储、向量检索 |

### 7.2 缓存实现

```python
import hashlib
from functools import lru_cache
from typing import Optional
import json

class ResponseCache:
    """LLM响应缓存"""

    def __init__(self, max_size: int = 1000):
        self.cache: Dict[str, str] = {}
        self.max_size = max_size

    def _hash_key(self, messages: List[Dict]) -> str:
        """生成缓存键"""
        content = json.dumps(messages, sort_keys=True)
        return hashlib.md5(content.encode()).hexdigest()

    def get(self, messages: List[Dict]) -> Optional[str]:
        """获取缓存"""
        key = self._hash_key(messages)
        return self.cache.get(key)

    def set(self, messages: List[Dict], response: str):
        """设置缓存"""
        if len(self.cache) >= self.max_size:
            # 简单的FIFO清理
            oldest_key = next(iter(self.cache))
            del self.cache[oldest_key]

        key = self._hash_key(messages)
        self.cache[key] = response

    def clear(self):
        """清空缓存"""
        self.cache.clear()
```

---

## 8. 测试策略

### 8.1 测试层次

```
┌─────────────────────────────────────────────────────────────┐
│                      Testing Pyramid                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                      ┌─────────┐                            │
│                      │   E2E   │                            │
│                      │  Tests  │                            │
│                    ┌─┴─────────┴─┐                          │
│                    │ Integration │                          │
│                    │   Tests     │                          │
│                  ┌─┴─────────────┴─┐                        │
│                  │   Unit Tests    │                        │
│                  │                 │                        │
│                  └─────────────────┘                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 测试用例设计

```python
import pytest
from reactflow import Agent, Tool

class TestAgentCore:
    """Agent核心功能测试"""

    @pytest.fixture
    def agent(self):
        @Tool.define
        def echo(text: str) -> str:
            return text

        return Agent(tools=[echo], model="gpt-3.5-turbo")

    def test_simple_task(self, agent):
        """测试简单任务"""
        result = agent.run("说hello")
        assert result.success
        assert "hello" in result.answer.lower()

    def test_tool_invocation(self, agent):
        """测试工具调用"""
        result = agent.run("用echo工具说'test'")
        assert result.success
        trajectory = agent.get_trajectory()
        assert any("echo" in str(step.action) for step in trajectory.steps)

    def test_max_steps_limit(self, agent):
        """测试最大步数限制"""
        agent.max_steps = 2
        result = agent.run("执行一个复杂的多步骤任务")
        assert result.success or "steps" in result.error.lower()

    def test_loop_detection(self, agent):
        """测试循环检测"""
        # 模拟循环场景
        pass

class TestToolSystem:
    """工具系统测试"""

    def test_tool_registration(self):
        """测试工具注册"""
        @Tool.define
        def custom_tool(x: int) -> str:
            return str(x)

        assert "custom_tool" in Tool.list()

    def test_parameter_validation(self):
        """测试参数验证"""
        @Tool.define
        def add(a: int, b: int) -> int:
            return a + b

        tool = Tool.get("add")
        result = tool.func(1, 2)
        assert result == 3

class TestMemorySystem:
    """记忆系统测试"""

    def test_short_term_memory(self):
        """测试短期记忆"""
        from reactflow.memory import ShortTermMemory

        memory = ShortTermMemory(max_size=5)
        for i in range(10):
            memory.add(Memory(content=f"test {i}"))

        assert len(memory.memories) == 5
```

---

## 9. 目录结构

```
reactflow/
├── src/
│   └── reactflow/
│       ├── __init__.py
│       ├── core/
│       │   ├── __init__.py
│       │   ├── agent.py          # Agent核心类
│       │   ├── engine.py         # ReAct引擎
│       │   └── state.py          # 状态管理
│       ├── tools/
│       │   ├── __init__.py
│       │   ├── base.py           # 工具基类
│       │   ├── registry.py       # 工具注册
│       │   ├── builtin/
│       │   │   ├── __init__.py
│       │   │   ├── search.py
│       │   │   ├── calculator.py
│       │   │   └── file_ops.py
│       │   └── validator.py      # 参数验证
│       ├── prompts/
│       │   ├── __init__.py
│       │   ├── manager.py        # Prompt管理
│       │   └── templates.py      # Prompt模板
│       ├── llm/
│       │   ├── __init__.py
│       │   ├── base.py           # LLM基类
│       │   ├── openai.py         # OpenAI实现
│       │   ├── anthropic.py      # Anthropic实现
│       │   └── ollama.py         # Ollama实现
│       ├── memory/
│       │   ├── __init__.py
│       │   ├── base.py           # 记忆基类
│       │   ├── short_term.py     # 短期记忆
│       │   └── long_term.py      # 长期记忆
│       ├── tracing/
│       │   ├── __init__.py
│       │   ├── tracer.py         # 轨迹追踪
│       │   └── formatter.py      # 格式化输出
│       ├── cli/
│       │   ├── __init__.py
│       │   └── main.py           # CLI入口
│       └── utils/
│           ├── __init__.py
│           ├── config.py         # 配置管理
│           ├── logger.py         # 日志
│           └── cache.py          # 缓存
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_agent.py
│   ├── test_tools.py
│   ├── test_memory.py
│   └── test_integration.py
├── docs/
│   ├── index.md
│   ├── getting_started.md
│   ├── api_reference.md
│   └── examples/
├── examples/
│   ├── basic_agent.py
│   ├── custom_tools.py
│   └── multi_agent.py
├── pyproject.toml
├── requirements.txt
├── README.md
└── README_CN.md
```

---

*架构设计版本: v1.0*
*创建时间: 2026-03-17*