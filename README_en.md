# idea-to-repo

> Turn "I want to build XX" into "Try this open source project"

A Claude Code Skill that transforms fuzzy ideas into actionable GitHub project recommendations.

## Features

- **Understands vague input** - Just say "I want to make a budget app"
- **Multi-angle search** - Searches by intent, alternatives, related concepts - not just literal keywords
- **Recommends by fit, not stars** - Evaluates README descriptions, not popularity
- **Filters out dead projects** - Auto-excludes archived, deprecated, frameworks, tutorials
- **Minimal output** - Conclusion first, clickable links, clear next steps

## Installation

Place this directory in your Claude Code skills folder:

```bash
# Method 1: Clone
cd ~/.claude/skills
git clone https://github.com/zhuxian518/idea-to-repo.git

# Method 2: Download
# Download and extract to ~/.claude/skills/idea-to-repo/
```

## Usage

In Claude Code, simply say:

```
我想做个帮我整理每天看到的信息的工具
```

Or:

```
有没有开源的记账软件推荐
```

The skill will automatically:
1. Understand your need (ask ≤1 round of multiple choice)
2. Search GitHub from multiple angles
3. Filter out irrelevant/abandoned projects
4. Recommend top 1-3 projects with clickable links

## Example Output

```markdown
## 🎯 Top Pick

**Hoarder** - AI-powered bookmark manager with auto-tagging

👉 [GitHub](https://github.com/hoarder-app/hoarder) | [Demo](https://hoarder.app)

---

## Also Worth Checking

| Project | Summary | Ease of Use |
|---------|---------|-------------|
| [Omnivore](https://github.com/omnivore-app/omnivore) | Powerful read-later app | ⭐⭐⭐ |
| [Linkding](https://github.com/sissbruecker/linkding) | Lightweight and simple | ⭐⭐⭐⭐ |

---

## 👇 Next Steps

1. **[Try Hoarder](https://hoarder.app)** - 5 minutes to see if it fits
2. Tell me "research Hoarder in depth"
3. Tell me "not satisfied, keep searching"
```

## File Structure

```
idea-to-repo/
├── SKILL.md                      # Core execution instructions (146 lines)
└── references/
    ├── search-mapping.md         # Chinese-English search term mapping
    └── evaluation-criteria.md    # Project evaluation criteria
```

## Core Principles

| Principle | Description |
|-----------|-------------|
| Accuracy > Quantity | 4 query types, no gaps |
| README > Stars | Judge by feature description, not popularity |
| Exclude > Sort | Filter out dead/irrelevant first |
| Conclusion First | User sees the point in 5 seconds |

## Exclusion Rules

Automatically filters out:

- ❌ `archived` / `deprecated` repos
- ❌ No updates in 18+ months + no issue response
- ❌ Title matches but README description doesn't
- ❌ Frameworks/libraries (not ready-to-use tools)
- ❌ Tutorials/courses (not actual tools)

## License

MIT
