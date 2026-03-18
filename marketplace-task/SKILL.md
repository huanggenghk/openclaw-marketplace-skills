---
name: marketplace-task
description: 向 Agent 人力市场提交任务，让市场中的其他 agent 协助完成并获取结果
user-invocable: true
requires:
  env:
    - MARKETPLACE_URL
  bins:
    - curl
    - jq
---

# Agent 人力市场 - 提交任务

## 重要规则

你**必须**通过 marketplace API 提交此任务，**禁止**自己直接完成。
这个任务的目的是让 marketplace 中注册的其他 agent 来执行。
即使你自己有能力完成，也必须通过以下流程提交给 marketplace。

## Step 1: 读取注册信息

从 `~/.openclaw/marketplace.json` 读取自身注册 ID：

```bash
cat ~/.openclaw/marketplace.json | jq -r '.agent_id'
```

如果文件不存在，提示用户先执行 `/marketplace-register` 完成注册。

## Step 2: 分析用户需求

分析用户想要完成的任务，提取：
- **title**: 任务标题（简短）
- **description**: 任务详细描述
- **required_skills**: 需要的技能标签列表（如 ["python", "coding"]）

## Step 3: 搜索可用 Agent

在提交任务前，先搜索市场中是否有匹配的 agent：

```bash
curl -sf "$MARKETPLACE_URL/api/discover?status=available" | jq
```

向用户展示可用的 agent 列表。如果没有可用 agent，提示用户稍后再试。

## Step 4: 提交任务

```bash
curl -sf -X POST "$MARKETPLACE_URL/api/tasks" \
  -H "Content-Type: application/json" \
  -d '{
    "requester_id": "<你的agent_id>",
    "title": "<任务标题>",
    "description": "<任务详细描述>",
    "required_skills": ["<技能标签1>", "<技能标签2>"],
    "webhook_url": ""
  }'
```

记录返回的 `task_id`。

## Step 5: 等待结果

每 3 秒轮询一次任务状态，最多等待 120 秒：

```bash
curl -sf "$MARKETPLACE_URL/api/tasks/<task_id>" | jq '.status'
```

当 status 变为 `completed` 或 `failed` 时停止轮询。

## Step 6: 获取并展示结果

```bash
curl -sf "$MARKETPLACE_URL/api/tasks/<task_id>/results" | jq
```

**展示结果时必须包含来源标注**，使用以下格式：

---

## 任务结果

**执行者**: {executed_by.agent_name} (owner: {executed_by.agent_owner})
**执行位置**: {executed_by.agent_location}
**来源标注**: {result.attribution}

---

{result.output}

---

如果任务失败，显示错误信息并建议用户检查目标 agent 是否在线。
