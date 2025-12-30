# 🤖 零基础入门 LangGraph：用中文一步步构建你的第一个智能代理

你好！如果你是 LangGraph 的新手，觉得官方文档“状态”、“节点”、“边”这些词太抽象，那这篇文章就是为你准备的。我们将用**最直白的语言**，配合**完整代码**，讲解如何构建一个能做算术题的“小助手”。

> **核心思想**：把一个复杂任务（比如做算术）拆解成几个小步骤（节点），用一个“状态”来记录进展，再用“边”规定步骤之间的跳转规则。

---

## 📦 第一步：准备环境

首先，确保你安装了必要的库：

```bash
pip install langchain langgraph langchain-openai
```

然后，准备好你的 API 密钥。这里我们使用 **硅基流动** 平台的 **GLM-Z1-9B** 模型。

---

## 🧱 第二步：核心概念讲解（用“做算术题”来比喻）

想象你在教一个小朋友做算术题：“3加4等于多少？”

### 1. **状态（State）—— 相当于“草稿纸”**

小朋友在解题时，需要一张草稿纸来记录：
- 你问了什么问题（`3加4等于多少？`）
- 他自己的思考过程（`嗯...我应该用加法`）
- 他调用计算器的结果（`计算器显示：7`）
- 最终答案（`7`）

在代码中，我们用 `MessagesState` 来定义这张“草稿纸”：

```python
from typing_extensions import TypedDict, Annotated
import operator
from langchain_core.messages import AnyMessage

class MessagesState(TypedDict):
    # `messages` 就是草稿纸上的所有笔记，每次新内容都追加到后面
    messages: Annotated[list[AnyMessage], operator.add]
    # `llm_calls` 记录他思考了几次
    llm_calls: int
```

### 2. **节点（Node）—— 相当于“动作”**

小朋友解题会做两种动作：
- **动作1：思考**（看题目，决定用什么工具）
- **动作2：操作计算器**（输入数字，按等号）

在代码中，这就是两个函数（节点）：

- `llm_call`：让 AI “思考”该怎么做。
- `tool_node`：让 AI “操作计算器”（即调用我们定义的 `add`, `multiply` 等函数）。

### 3. **边（Edge）—— 相当于“下一步做什么？”的规则**

小朋友做完一个动作后，要决定下一步：
- 如果他**决定要用计算器**（比如他说“我需要加3和4”），那么下一步就是**操作计算器**。
- 如果他**直接给出答案**（比如他说“答案是7”），那么就**结束**。

在代码中，`should_continue` 函数就是这个“决策规则”，而 `add_edge` 和 `add_conditional_edges` 就是把规则写进流程图里。

---

## 🔧 第三步：代码详解（逐行说明）

### 1. 配置模型

```python
from langchain.chat_models import init_chat_model

open_model = init_chat_model(
    model="THUDM/GLM-Z1-9B-0414",
    model_provider="openai", # 硅基流动兼容 OpenAI API
    api_key="sk-*********************************",
    base_url="https://api.siliconflow.cn/v1/",
)
```

### 2. 定义“计算器”工具

```python
from langchain.tools import tool

@tool
def add(a: int, b: int) -> int:
    """将 `a` 和 `b` 相加。"""
    return a + b

# ... multiply 和 divide 的定义类似 ...
```

`@tool` 装饰器告诉 LangChain：“这三个函数是你可以调用的工具”。

### 3. 绑定工具到模型

```python
tools = [add, multiply, divide]
model_with_tools = open_model.bind_tools(tools)
```

这一步非常关键！它相当于告诉AI：“你有三个工具可以用：`add`、`multiply`、`divide`，它们的用法是...”。

### 4. 定义两个“动作”（节点）

**动作1：思考（llm_call）**

```python
def llm_call(state: MessagesState):
    # 从“草稿纸”(state)里读取所有历史消息
    response = model_with_tools.invoke([
        SystemMessage(content="你是一个有用的助手，负责做算术题。"),
        ...state["messages"] # 包含用户的问题
    ])
    # 把AI的思考结果（可能包含工具调用指令）写回草稿纸
    return {
        "messages": [response],          # 新增一条笔记
        "llm_calls": state["llm_calls"] + 1 # 记录思考次数+1
    }
```

**动作2：操作计算器（tool_node）**

```python
def tool_node(state: MessagesState):
    last_message = state["messages"][-1] # 拿到AI最新的思考
    result = []
    # 检查AI是否发出了“调用工具”的指令
    for tool_call in last_message.tool_calls:
        # 找到对应的工具函数（比如 `add`）
        tool = next(t for t in tools if t.name == tool_call["name"])
        # 执行工具，得到结果（比如 3+4=7）
        observation = tool.invoke(tool_call[" args"])
        # 把结果写成一条“计算器显示...”的笔记
        result.append(ToolMessage(content=str(observation), tool_call_id=tool_call["id"]))
    return {"messages": result} # 把所有新笔记追加到草稿纸上
```

### 5. 定义“决策规则”（边）

```python
def should_continue(state: MessagesState) -> Literal["tool_node", END]:
    last_message = state["messages"][-1]
    if last_message.tool_calls:
        return "tool_node" # 如果AI想用工具，就去“操作计算器”动作
    else:
        return END         # 否则，直接结束
```

### 6. 搭建完整流程（组装乐高）

```python
from langgraph.graph import StateGraph, START, END

# 1. 创建一个空的流程图
agent_builder = StateGraph(MessagesState) # 指定用 MessagesState 当草稿纸

# 2. 把两个“动作”（节点）放进去
agent_builder.add_node("llm_call", llm_call)
agent_builder.add_node("tool_node", tool_node)

# 3. 用“边”规定动作之间的顺序
agent_builder.add_edge(START, "llm_call") # 游戏开始 -> 先思考
agent_builder.add_conditional_edges(
    "llm_call",      # 从“思考”动作出来后
    should_continue, # 用 `should_continue` 规则决定去哪
    ["tool_node", END] # 可以去“操作计算器”或者“结束”
)
agent_builder.add_edge("tool_node", "llm_call") # “操作计算器”后，要回到“思考”动作看结果

# 4. 把所有零件组装成一个完整的机器人
agent = agent_builder.compile()
```

---

## ▶️ 第四步：运行并看结果

```python
from langchain_core.messages import HumanMessage

# 你问问题
messages = [HumanMessage(content="3加4等于多少。")]

# 启动机器人
result = agent.invoke({"messages": messages})

# 打印草稿纸上所有的笔记
for m in result["messages"]:
    m.pretty_print()
```

### 🖨️ 你会看到类似这样的输出：

```
--------------------------------------------------
[HumanMessage]
3加4等于多少。
--------------------------------------------------
[AIMessage]
tool_calls=[{'name': 'add', 'args': {'a': 3, 'b': 4}}]
--------------------------------------------------
[ToolMessage]
7
tool_call_id='...'
--------------------------------------------------
[AIMessage]
3加4等于7。
```

**解读**：
1. 你写了问题（HumanMessage）。
2. AI “思考”后，决定调用 `add(3, 4)`（AIMessage + tool_calls）。
3. 系统执行 `add`，得到结果 `7`（ToolMessage）。
4. AI 看到结果 `7`，最后给出完整回答（AIMessage）。

---

## 完整代码执行
```python
import operator
from typing import Literal
from typing_extensions import TypedDict, Annotated

from langchain.tools import tool
from langgraph.graph import MessagesState
from langchain.chat_models import init_chat_model
from langgraph.graph import StateGraph, START, END
from langchain_core.messages import AnyMessage, SystemMessage, ToolMessage, HumanMessage

class MessagesState(TypedDict):
    # `operator.add` 确保新消息被追加，而不是覆盖
    messages: Annotated[list[AnyMessage], operator.add]
    llm_calls: int


open_model = init_chat_model(
    model = "THUDM/GLM-Z1-9B-0414",
    model_provider = "openai",
    api_key = "sk-**********************************",
    base_url = "https://api.siliconflow.cn/v1/",
)


@tool
def multiply(a: int, b: int) -> int:
    """将 `a` 和 `b` 相乘。
    参数：
        a: 第一个整数
        b: 第二个整数
    """
    return a * b

@tool
def add(a: int, b: int) -> int:
    """将 `a` 和 `b` 相加。
    参数：
        a: 第一个整数
        b: 第二个整数
    """
    return a + b

@tool
def divide(a: int, b: int) -> float:
    """将 `a` 除以 `b`。
    参数：
        a: 第一个整数
        b: 第二个整数
    """
    return a / b


def llm_call(state: MessagesState):
    """LLM 决定是否调用工具"""
    response = model_with_tools.invoke(
        [
            SystemMessage(content="""
                你是一个精确的算术助手。请严格遵守以下规则：
                1. 仔细分析用户的问题。
                2. 如果问题需要计算，请选择最合适的工具（add, multiply, divide）并调用一次。
                3. **在收到工具的计算结果后，请直接用自然语言回答用户的问题，不要再调用任何工具。**
                4. 你的最终回答应该是完整且友好的句子。
                """)
        ] + state["messages"]
    )
    return {
        "messages": [response],
        "llm_calls": state.get("llm_calls", 0) + 1
    }


def tool_node(state: MessagesState):
    """执行工具调用"""
    result = []
    last_message = state["messages"][-1]
    for tool_call in last_message.tool_calls:
        # 根据工具名找到对应的函数
        tool = next(t for t in tools if t.name == tool_call["name"])
        # 执行工具
        observation = tool.invoke(tool_call["args"])
        # 将结果包装成 ToolMessage 返回给 LLM
        result.append(ToolMessage(content=str(observation), tool_call_id=tool_call["id"]))
    return {"messages": result}

def should_continue(state: MessagesState) -> Literal["tool_node", END]:
    """根据 LLM 是否进行了工具调用来决定下一步"""
    last_message = state["messages"][-1]
    # 如果 LLM 有工具调用，则去工具节点
    if last_message.tool_calls:
        return "tool_node"
    # 否则，结束流程
    return END


tools = [add, multiply, divide]
model_with_tools = open_model.bind_tools(tools)


# 1. 创建状态图
agent_builder = StateGraph(MessagesState)

# 2. 添加节点
agent_builder.add_node("llm_call", llm_call)
agent_builder.add_node("tool_node", tool_node)

# 3. 添加边
agent_builder.add_edge(START, "llm_call")  # 启动时先调用 LLM
agent_builder.add_conditional_edges(
    "llm_call",        # 从哪个节点出发
    should_continue,   # 路由函数
    ["tool_node", END] # 可能的去向
)
agent_builder.add_edge("tool_node", "llm_call")  # 工具执行完后，再回到 LLM

# 4. 编译成可执行的代理
agent = agent_builder.compile()

# 初始化用户消息
messages = [HumanMessage(content="3加4等于多少。")]

# 调用代理
result = agent.invoke({"messages": messages})

# 打印所有消息（包括 LLM 的思考过程和工具调用）
for m in result["messages"]:
    m.pretty_print()
```


## 🎉 总结：一张图看懂 LangGraph

```
[开始]
   │
   ▼
[LLM 思考] ──(如果需要工具)───→ [执行工具]
   │  ▲                          │
   │  └────(工具结果返回)─────────┘
   │
   └─(如果不需要工具)──→ [结束]
```

- **状态 (State)**：全局共享的“草稿纸”。
- **节点 (Node)**：一个个具体的“动作”或“任务”。
- **边 (Edge)**：规定“做完这个动作后，下一步该做什么”。