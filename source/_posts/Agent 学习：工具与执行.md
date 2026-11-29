---
title: Agent 学习：工具与执行
date: 2026-11-29 16:06:29
tags:
  - Agent
---

大语言模型本身是“无状态、纯文本输入输出”的推理引擎。要让它从一个只会聊天的问答机器人，演变成能真正能干活的 Agent，核心只需要三块拼图：

1. **最小循环**：让模型能够多轮“思考 → 行动 → 观察结果”，直到任务完成。
2. **工具调用**：为模型提供感知和修改本地环境的手和眼。
3. **权限检查**：在模型执行危险或越界操作前加上安全护栏。

<!-- more-->

### 最小循环：让模型“动起来”

#### 外层循环：维护对话历史

在程序入口，我们用一个简单的 `messages` 列表保存对话历史，并在初始化时注入系统提示词：

```python
SYSTEM = (
    "你是一个代码助手，帮助用户解决代码相关问题。"
    "在需要时可以通过调用工具来获取更多信息。"
)

if __name__ == "__main__":
    print("输入问题，回车发送")
    messages = [{"role": "system", "content": SYSTEM}]
    while True:
        user_input = input("用户: ")
        if user_input.lower() in ["exit", "quit"]:
            break
        messages.append({"role": "user", "content": user_input})
        agent_loop(messages)
        print("助手: ", messages[-1]["content"])
```

每当用户输入问题时，代码将其追加到历史消息中，随后交给 `agent_loop` 处理，并在循环结束后打印最后一条 Agent 的回复。

#### 内层循环：推理与行动的闭环

普通聊天机器人只调用一次模型 API 就结束了，而 Agent 的关键在于**把单次调用变成循环**：

```python
def agent_loop(messages: list):
    while True:
        completion = client.chat.completions.create(
            model=os.getenv("MODEL_NAME"),
            messages=messages,
            tools=TOOLS,
        )
        response = completion.choices[0].message
        messages.append(response.model_dump(exclude_none=True))

        if not response.tool_calls:
            return
        ...
```

这段循环体现了最经典的 **ReAct（Reasoning + Acting）** 闭环：

1. **发起推理**：将完整历史 `messages` 与可用工具清单一并传给模型。
2. **记录响应**：把模型返回的消息追加进 `messages`。
3. **执行并回填执行结果**：如果模型请求调用工具，则逐个执行并将结果封装为工具消息追加到 `messages` 中，让模型根据工具输出继续思考。



### 工具调用：赋予 Agent 操作本地环境的能力

有了循环发动机，接下来需要给模型“装上手脚”。

#### 工具声明

模型并不知道本地有哪些可执行函数，我们需要把可执行函数转成符合模型客户端规范格式。当前项目定义了三个基础工具：

| 工具名  | 参数              | 对应实现函数 | 用途                          |
|:------- |:----------------- |:------------ |:----------------------------- |
| `read`  | `path`            | `run_read`   | 读取指定文件                  |
| `write` | `path`, `content` | `run_write`  | 将内容写入指定文件            |
| `bash`  | `command`         | `run_bash`   | 在当前工作目录执行 Shell 命令 |

将可执行函数定义维护到 ``TOOLS``，并通过 `TOOL_FUNCS` 字典将工具名映射到具体函数：

```python
# 工具集
TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "bash",
            "description": "执行 shell 命令",
            "parameters": {
                "type": "object",
                "properties": {
                    "command": {
                        "type": "string",
                        "description": "要执行的 shell 命令",
                    },
                },
                "required": ["command"],
            },
        }
    }
    #,...
]

TOOL_FUNCS = {
    "bash": run_bash
    #,..
}
```

#### 实现的细节

在工具执行中，有几个值得注意的设计：

- **错误即观察**：工具执行会捕获异常并返回可读的错误提示，而不是直接让整个程序崩溃。这样模型能看到报错信息，并有机会自行修正重试。
- **上下文长度保护**：在将工具执行结果回填给模型时，代码使用了 `result[-1000:]` 仅保留最后 1000 个字符，避免大文件或冗长的终端输出瞬间撑爆模型的上下文窗口。

---

### 权限检查：为高危操作装上安全护栏

一旦 Agent 拥有了执行任务的能力，它也同时具备了破坏系统的能力。因此，在“模型发出工具调用”与“真正执行 ”之间，必须插入一道权限拦截层。

#### 风险等级划分

我们将操作风险划分为三个等级：

- `ALLOW`：安全操作，直接放行。
- `CONFIRM`：敏感或不确定操作，暂停并在终端提示用户人工确认。
- `DENY`：明确禁止的高危操作，直接拒绝。

#### 基于规则的权限校验

```python
PERMISSION_RULES = [
    {
        "tools": ["read", "write"],
        "check": lambda path: CheckResult.CONFIRM if not safe_path(path) else CheckResult.ALLOW
    },
    {
        "tools": ["bash"],
        "check": lambda command: CheckResult.DENY if check_command_in_deny_list(command) else CheckResult.CONFIRM
    }
]
def check_permission(tool_name: str, **kwargs):
    """
    检查工具调用的权限，根据规则返回 ALLOW、CONFIRM 或 DENY。
    """
    check_result = CheckResult.CONFIRM
    for rule in PERMISSION_RULES:
        if tool_name in rule["tools"]:
            check_result = rule["check"](**kwargs)
    if check_result == CheckResult.DENY:
        return False, f"权限不足，无法执行 {tool_name} 工具。"
    if check_result == CheckResult.CONFIRM:
        # 这里可以实现用户确认逻辑，例如通过输入提示用户确认
        user_input = input(f"你正在尝试执行 {tool_name} 工具，参数为 {kwargs}。是否继续？(y/n): ")
        if user_input.lower() == "y":
            return True, None
        else:
            return False, "用户取消了操作。"
    return True, None
```

再针对不同工具，针对性地加上不同的校验规则：

1. **文件读写边界检查（`read` / `write`）**：
   判断目标路径的绝对路径是否位于当前工作目录之内：
   - 在工作目录内 → 返回 `ALLOW`（无需打扰用户）。
   - 试图访问工作目录之外的路径 → 返回 `CONFIRM`（弹窗让用户确认是否放行）。
2. **命令黑名单与人工兜底（`bash`）**：
   首先通过黑名单检查命令是否包含危险操作：
   - 命中黑名单 → 返回 `DENY`。
   - 未命中黑名单 → 返回 `CONFIRM`（所有 Shell 命令默认都需要用户确认后才执行）。

#### 拒绝后的闭环反馈

当权限校验不通过时，将不通过的原因加入到会话历史：

```python
is_allowed, message = check_permission(call.function.name, **args)
if not is_allowed:
    tool_results.append({"role": "tool", "tool_call_id": call.id, "content": message})
    continue
```

这里的设计非常关键：**权限被拒不会终止对话**。无论是命中 `DENY` ，还是用户拒绝执行，对应的信息都会作为一条正常的工具执行结果消息发回给模型。模型得知后，可以向用户解释原因或换一种更安全的方案继续工作。



### 小结

从这版最小实现中，我们可以清晰看到一个 Agent 的核心骨架：**外层循环管对话历史，内层循环管多步推理，同时打通本地工具执行，在执行前通过权限护栏在执行前守住安全底线。**

```mermaid
flowchart TD
    U["用户输入"] ----> M["messages"]
    M --> LLM["推理并思考下一步操作?"]
    LLM -- "否" --> Return(["返回最终结果"])
    LLM -- "是" --> Check

    subgraph Check["权限检查"]
        direction LR
        G1["黑名单"] ~~~ G2["权限规则"] ~~~ G3["用户审批"]
    end

    Check -- "通过" --> Handlers["工具调用"]
    Check -- "拒绝" --> ToolResult["执行结果"]
    Handlers -.-> ToolResult
    ToolResult -.-> M

```
