---
title: Agent 学习：规划与协调
date: 2026-12-05 16:00:21
tags:
  - Agent
---

在上一篇中，我们用 **最小循环 + 工具调用 + 权限检查** 搭起了一个最小可用的 Agent 骨架。它已经能够读文件、写文件、跑命令，并在高危操作前请求人工确认。

但当任务变复杂时，单靠一个扁平的循环很快会遇到三个瓶颈：

1. **容易跑偏或遗漏步骤**：多步骤任务做到一半，模型可能忘记最初的计划。
2. **上下文容易被占满**：知识全塞进 `SYSTEM` 提示词，Token 消耗会迅速失控。
3. **主上下文污染**：为了查一个问题翻看十几个文件，大量中间过程会把主对话历史挤满。

如何解决呢？

<!-- more-->

### Todo 规划：给 Agent 一个“显式任务板”

面对包含多个步骤的复杂请求，隐式在对话里“心里默念”很容易出错。更好的做法是让模型通过工具把计划外化出来，并实时追踪状态。

#### 任务状态定义

任务枚举 ：

- `pending`：待处理
- `in_progress`：进行中
- `completed`：已完成

#### 任务更新与反馈

更新全局任务列表，返回最新的任务进度：

```text
当前任务：

1. 分析现有权限模块 [completed]
2. 实现技能扫描与加载 [in_progress]
3. 编写单元测试 [pending]
```

#### Reminder 机制

在实际多轮执行中，为了防止模型任务状态进度抛在脑后。为此，引入“Reminder” 机制，形成“计数—重置—提醒”的闭环：

```python
if rounds_since_todo >= 3 and messages:
    # 超过三轮没有更新待办事项，提醒更新待办
    messages.append({"role": "user", "content": "请注意，已经超过两轮没有更新待办事项，请确保任务进度。"})
    rounds_since_todo = 0
```

---

### 技能加载：按需加载专业知识

Agent 在启动时只加载技能的“目录摘要”，需要时再读取“完整说明书”。

#### 初始化技能列表

在启动时执行扫描技能目录，将技能添加到技能注册表：

```python
def _scan_skills():
    """
    扫描 skills 目录下的技能文件，注册技能。
    """
    if not SKILLS_DIR.exists():
        print(f"技能目录 {SKILLS_DIR} 不存在。")
        return
    for d in sorted(SKILLS_DIR.iterdir()):
        if not d.is_dir():
            continue
        manifest = d / "SKILL.md"
        if manifest.exists():
            manifest_content = manifest.read_text(encoding="utf-8")
            meta, content = _parse_frontmatter(manifest_content)
            skill_name = meta.get("name", d.name)
            description = meta.get("description", content.split("\n")[0].lstrip("#").strip())
            SKILL_REGISTRY[skill_name] = {
                "name": skill_name,
                "description": description,
                "path": str(d),
                "content": content,
            }
```

将技能列表及描述注入到系统提示词，告模型有哪些技能可用：

```python
def build_system() -> str:
    """
    构建系统消息，包含技能列表。
    """
    # 只包含名称和描述
    skills_info = list_skills()
    system_message = (
        "你是一个代码助手，帮助用户解决代码相关问题。"
        "在需要时可以通过调用工具来获取更多信息。"
        "当任务包含两个或以上可区分的步骤时，必须先调用 todo_write 创建待办事项列表；"
        "开始处理某项时将状态设为 in_progress，完成时更新为 completed。"
        "每项待办都必须包含 content 和 status，状态只能是 pending、in_progress 或 completed。"
        "简单任务不要调用 todo_write。\n\n"
        f"当前可用技能:\n{skills_info}"
    )
    return system_message
```

#### 按需调用

按需加载特写技能的完整内容：

```python
def load_skill(skill_name: str) -> str:
    """
    加载指定技能的内容。
    """
    skill = SKILL_REGISTRY.get(skill_name)
    if not skill:
        return f"技能 {skill_name} 不存在。"
    return skill["content"]
```

### 子 Agent 执行：隔离上下文的“分身术”

当主 Agent 需要完成一项独立的子任务时，如果直接在主循环里多次调用工具，主对话历史会被大量过程信息淹没。子 agent 工具作用就是**用一个上下文完全隔离子 agent 去执行任务，只把最终结论带回来**。

#### 独立的消息历史与步数上限

在子 agent 中：

- 创建全新的历史消息列表，初始化独立的系统提示词与任务描述，**不继承主 Agent 的历史消息**。
- 限制子 Agent 最多执行 5 轮推理与工具调用，防止子任务陷入死循环。

```python
def spawn_sub_agent(description: str) -> str:
    """
    创建一个子代理，处理特定任务。
    """
    print(f"创建子代理处理任务: {description}")
    sub_messages = [{"role": "system", "content": "你是一个子代理，专门给定的任务，并返回最终结论。"}]
    sub_messages.append({"role": "user", "content": description})
    for _ in range(5):  # 最多尝试 5 次
        completion = client.chat.completions.create(
            model=os.getenv("MODEL_NAME"),
            messages=sub_messages,
            tools=SUB_TOOLS
        )
        response = completion.choices[0].message
        sub_messages.append(response.model_dump(exclude_none=True))

        if not response.tool_calls:
            break
        tool_results = []
        for call in response.tool_calls:
            print(f"sub-agent tool call: {call.function.name}, args: {call.function.arguments}")
            tool_results.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": execute_tool_call(call)
            })
        sub_messages.extend(tool_results)
    result_text = extract_text_from_response(response.content)
    if result_text:
        return result_text
    return "子代理未能完成任务。"
```

#### 工具集隔离

1. **工具集隔离**：为子 Agent 裁剪工具集——既避免子 Agent 再次调用子 agent 无限递归。
2. **统一权限管控**：主 Agent 与子 Agent 共同复用同一份权限检查规则。

### 小结

现在，我们的 Agent 完成了从“能干活”到“有条理的干活“的进步：

- **Todo 规划** 让复杂任务有迹可循，并在多轮执行偏离时及时提醒更新进度；
- **技能加载** 让领域知识按需注入、节省上下文；
- **子 Agent** 让繁重的局部探索与主对话上下文隔离，复用统一的权限检查规则。

此时 Agent 的完整工作流示意图：

```mermaid
flowchart TD
    S["启动扫描 skills/ 并构建 SYSTEM"] -.-> M
    U["用户输入"] ----> M["messages"]
    M --> Rem{"rounds_since_todo >= 3?"}
    Rem -- "是" --> Inject["注入更新待办提醒并归零计数"]
    Inject --> LLM["推理并思考下一步操作?"]
    Rem -- "否" --> LLM
    LLM -- "否" --> Return(["返回最终结果"])
    LLM -- "是" --> Check

    subgraph Check["权限检查"]
        direction LR
        G1["黑名单"] ~~~ G2["权限规则"] ~~~ G3["用户审批"]
    end

    Check -- "通过" --> Handlers["工具调用"]
    Check -- "拒绝" --> ToolResult["执行结果"]

    Handlers --> T1["todo_write: 更新待办并归零 rounds_since_todo"]
    Handlers --> T2["load_skill: 按需加载技能正文"]
    Handlers --> T3["read / write / bash: 基础工具"]
    Handlers --> SubLoop

    subgraph SubLoop["子Agent (最多 5 轮, 隔离主 Agent 消息)"]
        direction TB
        SubLLM["子模型推理 (子 Agent 工具集排除特定工具)"] -- "调用工具" --> SubCheck["复用权限检查"]
        SubCheck -.-> SubLLM
        SubLLM -- "完成" --> SubOut["提取子 Agent 最终结论"]
    end

    T1 -.-> ToolResult
    T2 -.-> ToolResult
    T3 -.-> ToolResult
    SubOut -.-> ToolResult
    ToolResult -.-> M
```
