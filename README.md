# ReActFlow

<p align="center">
  <strong>A lightweight, observable ReAct Agent framework</strong>
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#installation">Installation</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#documentation">Documentation</a> •
  <a href="#contributing">Contributing</a>
</p>

---

## Features

- 🚀 **5-minute setup** - Get started with minimal code
- 🔍 **Fully observable** - Track every thought, action, and observation
- 💰 **Cost transparent** - Real-time token usage and cost tracking
- 🛠 **Easy customization** - Define tools with simple decorators
- 🔄 **Loop detection** - Automatic detection of stuck agents
- 📦 **Zero dependencies core** - Minimal dependencies for maximum flexibility

## Installation

```bash
pip install reactflow
```

## Quick Start

### Basic Usage

```python
from reactflow import Agent, Tool

# Define a custom tool
@Tool.define
def search(query: str) -> str:
    """Search for information"""
    return f"Results for: {query}"

# Create an agent
agent = Agent(tools=[search])

# Run a task
result = agent.run("What is the capital of France?")
print(result.answer)
```

### CLI Usage

```bash
# Run a single task
reactflow run "Calculate 25 * 17"

# Start interactive mode
reactflow interactive

# Export trajectory
reactflow run "What is Python?" --export trajectory.json
```

## Built-in Tools

ReActFlow comes with several built-in tools:

| Tool | Description |
|------|-------------|
| `search` | Search for information |
| `calculator` | Evaluate mathematical expressions |
| `datetime` | Get current date and time |
| `text_analyzer` | Analyze text in various ways |

## Custom Tools

Create custom tools easily:

```python
from reactflow import Tool

@Tool.define
def my_tool(query: str, count: int = 5) -> str:
    """
    My custom tool description.

    Args:
        query: The search query
        count: Number of results

    Returns:
        The result string
    """
    return f"Found {count} results for '{query}'"

# Use it
agent = Agent(tools=[my_tool])
```

## Tracking Execution

Every execution generates a complete trajectory:

```python
result = agent.run("What is 2+2?")

# Get the trajectory
trajectory = agent.get_trajectory()

# Export as Markdown
trajectory.export("my_trajectory.md", format="markdown")

# Or as JSON
trajectory.export("my_trajectory.json", format="json")
```

## Configuration

```python
agent = Agent(
    tools=[search, calculator],
    model="gpt-4",           # LLM model
    max_steps=10,            # Maximum reasoning steps
    debug=True,              # Enable debug output
    temperature=0.7,         # LLM temperature
)
```

## Architecture

```
ReActFlow Architecture
│
├── Agent              # Main interface
│   ├── Engine         # ReAct execution loop
│   ├── Tools          # Tool registry and execution
│   ├── State          # Execution state tracking
│   └── Memory         # Conversation memory
│
└── CLI                # Command-line interface
```

## Why ReActFlow?

| ReActFlow | Other Frameworks |
|-----------|------------------|
| 5 lines to start | 20+ lines of setup |
| Full observability | Black box execution |
| Debug-friendly | Hard to trace issues |
| Cost transparent | Unknown token usage |
| Minimal dependencies | Heavy dependency chains |

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

## License

MIT License - see [LICENSE](LICENSE) for details.

---

<p align="center">
  Made with ❤️ by AI Agent Research Team
</p>