---
name: idea-to-repo
description: |
  Transform fuzzy ideas into actionable GitHub project recommendations. Use when:
  - "我想做个..." / "帮我找个能..." / "有没有开源的..."
  - Any vague product/tool/system idea

  Core: (1) Infer root need, (2) Search with multi-angle queries, (3) Evaluate for decisions, (4) Give next step.
---

# idea-to-repo

Turn "我想做个XX" into "试试这个项目"。

## Execution Flow

```
用户输入 → 根需求推断(如需要) → 多角度搜索 → 评估筛选 → 推荐 + 不推荐 + 下一步
```

---

## 1. 理解需求

**默认先判断输入属于明确型还是模糊型，再决定是否做根需求推断。**

| 输入类型 | 示例 | 处理 |
|----------|------|------|
| 明确型 | "找个记账软件" | 直接搜索 |
| 模糊型 | "减少信息焦虑" | 先做根需求推断 |

→ 路由规则见 [routing-rules.md](references/routing-rules.md)
→ 根需求推断见 [root-needs.md](references/root-needs.md)

**确认原则**：只问1轮，给选项不让填空，不确定时基于假设推进并说明。

---

## 2. 搜索

**默认按 3 类或 6 类生成 query，不要机械全开。**

| 类型 | 思路 | 用途 |
|------|------|------|
| 直译 | 用户词→英文 | 基础覆盖 |
| 意图 | 用户想完成什么 | 跳出字面 |
| 产品 | 这是什么类型工具 | 找成熟品类 |
| 替代 | 知名产品的开源版 | 找验证过的方向 |
| 场景流 | 按工作流搜 | 找完整解决方案 |
| 相邻解法 | 不同命名同问题 | 跳出词汇绑架 |

**策略**：
- 需求明确 → 3类（直译+意图+产品）
- 需求模糊 → 6类全用
- 每类1-2个query，总数6-10个

→ 生成方法见 [query-patterns.md](references/query-patterns.md)
→ 词汇速查见 [search-mapping.md](references/search-mapping.md)

---

## 3. 评估

**先按核心维度快速筛，再按 evaluation-criteria.md 做最终判断。先排除，再排序。**

| 维度 | 问题 |
|------|------|
| 匹配度 | README描述是否解决用户问题？ |
| 活跃度 | 还在维护吗？ |
| 可用性 | 能直接用吗？ |
| 定位 | 是成品工具还是框架/Demo？ |

主文件只列核心维度；完整评估维度与排除细则见 [evaluation-criteria.md](references/evaluation-criteria.md)。

**Star不是排序依据**，只是辅助信号。

---

## 4. 输出

### 输出原则

- **结论优先**：前5-8行必须出现方向
- **能简就简**：先给方向，再补充理由
- **不机械套模板**：根据信息量自动收缩

### 双模式

| 模式 | 触发 | 重点 |
|------|------|------|
| 快速发现 | 默认 | 1-3个候选 + 下一步 |
| 深入研究 | 用户说"深入研究XX" | 单项目适配评估 |

→ 完整模板见 [output-templates.md](references/output-templates.md)

---

## 禁止

- ❌ 编造不存在的项目
- ❌ 只看标题不看README
- ❌ 推荐框架当工具
- ❌ 问超过1轮问题
- ❌ 结论不在前5-8行出现
- ❌ 输出不给下一步

---

## 辅助文件

| 文件 | 职责 |
|------|------|
| [routing-rules.md](references/routing-rules.md) | 调度逻辑：何时推断、何时确认、何时用几类query |
| [root-needs.md](references/root-needs.md) | 根需求分类与推断方法 |
| [query-patterns.md](references/query-patterns.md) | 6类Query生成方法 |
| [search-mapping.md](references/search-mapping.md) | 中英词汇速查、抽象痛点速查 |
| [evaluation-criteria.md](references/evaluation-criteria.md) | 完整评估维度、排除规则 |
| [output-templates.md](references/output-templates.md) | 所有输出模板 |
