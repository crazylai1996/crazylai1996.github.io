---
title: Agent 学习：消息压缩与记忆管理
date: 2026-12-06 16:37:08
tags:
  - Agent
---

在上一篇中，我们用 **Todo 规划 + 技能加载 + 子 Agent** 让 Agent 具备了规划与协调能力。但当 Agent 真正开始处理长对话、跨会话使用时，很快会遇到两个新的瓶颈：

1. **单次会话上下文膨胀**：几十轮工具调用和动辄上万字符的文件或命令输出，会迅速占满上下文窗口、推高成本并稀释注意力。
2. **跨会话“失忆”**：用户新建会话后，会开启新的消息记录，用户偏好、项目背景与历史约定全部丢失。

如何解决呢？

<!-- more-->

### 消息历史压缩：四层渐进式瘦身

在每次调用模型推理之前，系统会按“**先轻量无损、后重度摘要**”的顺序执行四层压缩：

1. **超大工具输出落盘**：单条结果超过特定大小时写入本地文件，正文替换为路径提示。
2. **历史消息裁剪**：消息超过设定条数时保留头尾、裁剪中间，同时保证成对的调用和结果不被拆散。
3. **旧工具执行结果占位替换**：仅保留最近的工具执行结果，更早的结果替换为占位文本。
4. **兜底全量持久化与摘要**：总字符数仍超过特写大小时，先全量落盘，再由模型生成摘要替换历史消息。

#### 超大工具输出落盘

当单条工具返回超过特写大小时，将完整内容保存到特定目录，仅在消息中保留文件路径：

```python
def compact_large_tool_result(messages: list):
    """
    检查工具调用结果的大小，如果超过阈值则保存到文件并替换为文件路径。
    """
    for message in messages:
        if _is_tool_result(message):
            content = message.get("content", "")
            if isinstance(content, str) and len(content) > TOOL_RESULT_PERSIST_THRESHOLD:
                tool_call_id = message.get("tool_call_id", "unknown")
                new_content = persist_large_output(tool_call_id, content)
                message["content"] = new_content
    return messages
```

#### 历史消息裁剪

当消息总数超过设定条数时，默认保留头部少量的几条和尾部的多条记录，但如果裁剪边界落在某个工具调用组内部，会自动向外扩展边界以完整保留该组：

```python
    for span_start, span_end in tool_spans:
        # 边界落在调用和结果之间时，完整保留该工具调用组。
        if span_start < head_end < span_end:
            head_end = span_end
        if span_start < tail_start < span_end:
            tail_start = span_start
```

#### 旧工具执行结果占位替换

保留最近的完整内容，更早的结果保留替换为占位提示：

```python
    for message in messages:
        if _is_tool_result(message):
            if id(message) in recent_result_indexes:
                continue
            if isinstance(message, dict):
                message["content"] = "工具调用结果已被压缩，如需可重新调用工具获取"
```

#### 兜底全量持久化与摘要

经过前三层轻量压缩后，如果总字符数依然超过特写大小，则先将完整历史逐行 JSON 保存到 磁盘，再调用模型生成摘要替换掉被压缩内容：

```python
def compact_messages(messages: list):
    """
    压缩消息，先持久化，再生成总结
    """
    persisted_path = persist_full_messages(messages)
    summary = summarize_messages(messages)
    system_messages = [message for message in messages if message.get("role") == "system"]
    return system_messages + [
        {"role": "user", "content": f"消息过长，已保存到 {persisted_path}，以下为总结:\n{summary}"}
    ]
```

---

### 长期记忆管理：跨会话的“外挂大脑”

前面介绍的消息压缩，治理的是 Agent 的**短期记忆**（即当前会话消息历史），一旦进程退出就会清空。而**长期记忆**则是持久化到磁盘、能够跨会话保留的稳定知识——比如用户的编码偏好、项目背景与持续性约定

为了让 Agent 既能“记住”又不会把所有历史硬塞进提示词，我们在启动时只常驻记忆索引，提问时按需检索相关正文，回合结束后再自动提取与整理。

#### 索引与独立记忆文件

每条记忆以独立的文件存储，更新记忆时同时更新索引：

```python
def write_memory_index(entries: list[dict]) -> None:
    """原子更新 Markdown 记忆索引。"""
    MEMORY_DIR.mkdir(parents=True, exist_ok=True)
    temporary_path = MEMORY_INDEX_PATH.with_suffix(".md.tmp")
    temporary_path.write_text(render_memory_index(entries), encoding="utf-8")
    temporary_path.replace(MEMORY_INDEX_PATH)
```

#### 会话开始：索引常驻与按需检索

每次处理用户请求时，Agent 会先清理上一轮注入的临时记忆上下文，再刷新系统提示词中的常驻记忆索引，随后由模型从索引中挑出最相关的 0 至 `3` 条记忆，将正文注入到会话历史：

```python
    # 查找与用户请求相关的记忆条目，并注入到系统消息中
    relevant_entries = find_relevant_memories(user_request, memory_entries)
    if relevant_entries:
        relevant_text = load_relevant_memory_text(relevant_entries)
        messages.insert(
            1,
            {"role": "system", "content": f"{MEMORY_CONTEXT_PREFIX}{relevant_text}"},
        )
```

#### 回合结束：自动提取与记忆合并

当模型不再调用工具、准备返回最终回复时，Agent 会从本轮对话中提炼值得跨会话保留的稳定信息。当记忆总数超过一定数量时，自动合并重复或过时记忆，并清理不再被引用的旧文件：

```python
    existing_entries = load_memory_entries()
    updated_entries = existing_entries + [
        _new_memory_entry(record) for record in new_records
    ]
    write_memory_index(updated_entries)
    if len(updated_entries) > MAX_MEMORY_COUNT:
        consolidate_memories(updated_entries)
```

---

### 小结

现在，我们的 Agent 在长对话与跨会话场景下也具备了完整的上下文治理能力：

- **四层消息压缩** 让超长工具输出与多轮历史在不破坏协议的前提下持续瘦身；
- **长期记忆** 通过“索引常驻 + 按需检索 + 回合提取 + 超限合并”，让 Agent 跨会话依然记得关键背景与偏好。

此时 Agent 的完整工作流示意图：

```mermaid
flowchart TD
    S["启动扫描 skills/ 与 memory 索引并构建系统提示词"] -.-> M
    U["用户输入"] --> Retrieve["检索相关长期记忆并注入"]
    Retrieve --> M["messages"]

    subgraph Compact["四层消息历史压缩"]
        direction TB
        C1["超大工具输出落盘"] --> C2["历史消息裁剪"]
        C2 --> C3["旧工具结果占位替换 (保留最近几条)"]
        C3 --> C4{"总字符数 > 超过特写大小"}
        C4 -- "是" --> C5["全量落盘 + 生成摘要替换原消息"]
    end

    M --> C1
    C4 -- "否" --> Rem{"rounds_since_todo >= 3?"}
    C5 --> Rem
    Rem -- "是" --> Inject["注入更新待办提醒并归零计数"]
    Inject --> LLM["推理并思考下一步操作?"]
    Rem -- "否" --> LLM

    LLM -- "否" --> SaveMem["提取并保存本轮长期记忆"]
    SaveMem --> MemLimit{"记忆总数超过指定大小？"}
    MemLimit -- "是" --> Consolidate["合并去重并清理旧记忆"]
    Consolidate --> Return(["返回最终结果"])
    MemLimit -- "否" --> Return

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
