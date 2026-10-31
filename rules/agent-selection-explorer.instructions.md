---
name: Agent Selection - Explorer
description: "MANDATORY — disables VSCode's built-in `Explore` agent; routes all exploration tasks to the custom `@FastExplore` agent. Use when delegating codebase exploration, symbol lookup, call tracing, or architecture questions."
applyTo: "**"
---

# Agent Selection: Explorer

**禁用 VSCode 内置 `Explore` agent。** 所有代码探索任务必须使用 `@FastExplore`。

## 触发场景

遇到以下意图时,dispatch `@FastExplore`:

- 查找定义 / 追踪调用 / 理解架构
- 代码侦察(编辑前的探索)
- "X 在哪里"、"这段代码怎么组织的"

## 执行规则

```
runSubagent({
  agentName: "FastExplore",  // 必须是这个,大小写敏感
  prompt: "目标 + 范围 + thoroughness (quick/medium/thorough)"
})
```

**禁止**: `agentName: "Explore"` 或 `agentName: "explore"`。
