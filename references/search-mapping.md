# 中英搜索词映射表

## 高频需求

| 用户说 | English Search Terms |
|--------|---------------------|
| 笔记/记事/备忘 | `note taking`, `memo`, `wiki`, `journal` |
| 记账/理财/财务 | `expense tracker`, `budget`, `personal finance` |
| 待办/任务/清单 | `todo`, `task manager`, `checklist`, `kanban` |
| 自动化/批量 | `automation`, `workflow`, `bot`, `script` |
| 客户/销售/CRM | `crm`, `customer management`, `lead tracking` |
| 学习/练习/背词 | `flashcard`, `spaced repetition`, `vocabulary` |
| 知识库/文档 | `knowledge base`, `wiki`, `second brain` |
| 书签/收藏/稍后读 | `bookmark`, `read later`, `pocket alternative` |
| 聊天/机器人 | `chatbot`, `bot`, `messenger` |
| 博客/网站 | `blog`, `static site`, `cms` |
| 看板/项目管理 | `kanban`, `project management`, `trello alternative` |
| 数据分析/报表 | `analytics`, `dashboard`, `visualization` |

## 平台/形态

| 用户说 | English Search Terms |
|--------|---------------------|
| 浏览器扩展 | `chrome extension`, `browser extension` |
| 手机App | `mobile app`, `ios`, `android` |
| 命令行 | `cli`, `terminal`, `command line` |
| 自托管/私有 | `self-hosted`, `self host` |
| 微信相关 | `wechat`, `wechaty`, `wecom` |

## 知名产品替代

| 领域 | 知名产品 | 搜索词 |
|------|----------|--------|
| 笔记 | Notion | `notion alternative` |
| 书签 | Pocket | `pocket alternative` |
| 任务 | Trello, Todoist | `trello alternative`, `todoist alternative` |
| CRM | Salesforce | `salesforce alternative`, `open source crm` |
| 密码 | 1Password | `password manager self-hosted` |
| 图床 | - | `image hosting`, `photo gallery` |
| 阅读 | Kindle | `ebook reader`, `epub reader` |

## 排除词

搜索时遇到这些词在标题/描述中的，要警惕：

| 类型 | 关键词 | 处理 |
|------|--------|------|
| 已废弃 | `archived`, `deprecated`, `no longer` | 排除 |
| 框架 | `framework`, `library`, `sdk` | 标记为"需开发" |
| 教程 | `tutorial`, `course`, `learn` | 排除 |
| Demo | `demo`, `example`, `sample` | 检查是否有实际功能 |

## 查询生成模板

用户输入: "我想做个 [动作] [对象] 的工具"

```
直译: [动作] [对象] → English translation
意图: 用户想完成什么任务？
产品: 这是什么类型的工具？
替代: 有什么知名产品？搜它的开源替代
```

示例: "我想做个整理 AI 信息的工具"

```
直译: ai content organizer, ai bookmark
意图: bookmark manager, content curation
产品: knowledge management, rss reader
替代: pocket alternative, hoarder alternative
```
