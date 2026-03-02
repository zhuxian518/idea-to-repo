# idea-to-repo

> 把"我想做个 XX"变成"试试这个开源项目"

一个 Claude Code Skill，帮你把模糊想法转化成可执行的开源项目推荐。

[English](README_en.md) | 中文

## 功能特点

- **模糊输入也能懂** - 说"我想做个记账的"就够了
- **多角度搜索** - 不只搜字面意思，还搜意图、替代品、相关概念
- **按匹配度推荐** - 看 README 描述，不看 Star 数
- **排除废项目** - 自动过滤已废弃、框架、教程类仓库
- **极简输出** - 结论在最前面，链接可点击

## 安装方法

将此目录放入你的 Claude Code skills 目录：

```bash
# 方法 1: 克隆
cd ~/.claude/skills
git clone https://github.com/zhuxian518/idea-to-repo.git

# 方法 2: 下载
# 下载并解压到 ~/.claude/skills/idea-to-repo/
```

## 使用方法

在 Claude Code 中说：

```
我想做个帮我整理每天看到的信息的工具
```

或者：

```
有没有开源的记账软件推荐
```

Skill 会自动：
1. 理解你的需求（问 ≤1 轮选择题）
2. 多角度搜索 GitHub
3. 排除不相关/废弃项目
4. 给出最推荐的 1-3 个项目 + 可点击链接

## 输出示例

```markdown
## 🎯 最推荐

**Hoarder** - AI 自动标签的书签管理器

👉 [GitHub](https://github.com/hoarder-app/hoarder) | [Demo](https://hoarder.app)

---

## 也值得看

| 项目 | 一句话 | 上手难度 |
|------|--------|----------|
| [Omnivore](https://github.com/omnivore-app/omnivore) | 稍后读功能强大 | ⭐⭐⭐ |
| [Linkding](https://github.com/sissbruecker/linkding) | 轻量简单 | ⭐⭐⭐⭐ |

---

## 👇 下一步

1. **[点我试用 Hoarder](https://hoarder.app)** - 5分钟看看
2. 对我说 "深入研究 Hoarder"
3. 对我说 "都不满意"
```

## 文件结构

```
idea-to-repo/
├── SKILL.md                      # 核心执行指令 (146行)
├── README.md                     # 中文说明
├── README_en.md                  # English README
└── references/
    ├── search-mapping.md         # 中英搜索词映射表
    └── evaluation-criteria.md    # 项目评估标准
```

## 核心原则

| 原则 | 说明 |
|------|------|
| 搜得准 > 搜得多 | 4 类查询覆盖，不漏不错 |
| 看 README > 看 Star | 判断依据是功能描述，不是热度 |
| 先排除 > 后排序 | 先扔掉废弃/不相关的 |
| 结论先行 | 用户 5 秒内看到重点 |

## 排除规则

自动过滤以下类型：

- ❌ `archived` / `deprecated` 仓库
- ❌ 18 个月无更新 + issue 无响应
- ❌ 标题相关但 README 描述不相关
- ❌ 是框架/库，不是直接能用的工具
- ❌ 是教程/课程，不是工具本身

## License

MIT
