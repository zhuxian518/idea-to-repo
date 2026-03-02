---
name: idea-to-repo
description: |
  Transform fuzzy ideas into actionable GitHub project recommendations. Use when:
  - "我想做个..." / "帮我找个能..." / "有没有开源的..."
  - Any vague product/tool/system idea

  Core: (1) Clarify need with ≤2 questions, (2) Search GitHub with multi-angle queries, (3) Pick best by fit not stars, (4) Give one-click next step.
---

# idea-to-repo

Turn "我想做个XX" into "试试这个项目"。

## Execution Flow

```
用户输入 → 提取关键信息 → (不够就问1轮) → 多角度搜索 → 排除废项目 → 给结论
```

## 1. 理解需求 (30秒内)

从输入提取：**动作 + 对象 + 场景**

能提取 2 个以上 → 直接搜，说明假设
提取不了 → 问 1 轮选择题，然后基于假设推进

**问问题原则**：给选项，不给填空

---

## 2. 搜索 (核心)

### 查询生成 (5-8个够用)

| 类型 | 生成方式 | 示例 |
|------|----------|------|
| **直译** | 用户词 → 英文 | "记账" → `expense tracker` |
| **意图** | 用户想完成什么 | "记账" → `budget`, `personal finance` |
| **产品** | 这是什么类型的工具 | "记账" → `finance app`, `money manager` |
| **替代** | 知名产品的开源替代 | `mint alternative`, `ynab alternative` |

### 中英速查 (见 [references/search-mapping.md](references/search-mapping.md))

| 中文 | English |
|------|---------|
| 笔记/记事 | `note taking`, `memo`, `wiki` |
| 记账/财务 | `expense tracker`, `budget`, `personal finance` |
| 待办/任务 | `todo`, `task manager`, `kanban` |
| 自动化 | `automation`, `workflow`, `bot` |
| 客户管理 | `crm`, `customer management`, `lead` |
| 学习/练习 | `flashcard`, `spaced repetition` |
| 知识库 | `knowledge base`, `second brain` |
| 书签/收藏 | `bookmark`, `read later`, `pocket alternative` |

### 排除 (必须做)

```
❌ archived / deprecated
❌ 18个月没更新 + issue无响应
❌ 标题相关但README描述不相关
❌ 是框架不是工具 (library/framework/sdk)
❌ 是教程不是工具 (tutorial/course)
```

---

## 3. 评估 (4维度)

```
匹配度 = 这个项目解决用户问题吗？(看README描述)
可用性 = 能直接用吗？(有Demo/Docker/文档)
活跃度 = 还活着吗？(最近更新)
友好度 = 小白能用吗？(README质量)
```

**不看 Star**：高Star可能是框架，低Star可能刚好能用

---

## 4. 输出 (极简)

```markdown
## 🎯 最推荐

**[项目名]** - [一句话为什么]

👉 [GitHub](链接) | [Demo](链接)

---

## 也值得看

| 项目 | 一句话 | 上手难度 |
|------|--------|----------|
| [B](链接) | [理由] | ⭐⭐⭐ |
| [C](链接) | [理由] | ⭐⭐⭐⭐ |

---

## 👇 下一步

1. **[点我试用](链接)** - 5分钟看看
2. 对我说 "深入研究 [项目名]"
3. 对我说 "都不满意"
```

---

## 兜底

### 搜不到

```
😅 没找到特别匹配的。

可能原因：需求新/小众，或我理解错了。

建议：
1. 降低标准 - 先找解决50%问题的
2. 自己做一个 MVP

对我说 "帮我设计MVP" 或 "换个方式描述"
```

### 太多选择

```
找到很多，帮你缩小：

你更看重？
A) 简单 - 开箱即用
B) 强大 - 功能全面
C) 轻量 - 本地部署

回复 A/B/C
```

---

## 禁止

- ❌ 编造不存在的项目
- ❌ 只看标题不看README
- ❌ 推荐框架当工具
- ❌ 输出超过20行才给结论
