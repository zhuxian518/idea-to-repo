# idea-to-repo

> Turn "I want to build XX" into "Try this open source project"

A Claude Code Skill that transforms fuzzy ideas into actionable GitHub project recommendations.

English | [中文](README.md)

## Core Capabilities

| Capability | Description |
|------------|-------------|
| **Vague input understanding** | Handles abstract expressions like "reduce information anxiety" |
| **Root need inference** | Infers what users actually want, not just literal keywords |
| **6-angle search** | Literal, intent, product, alternative, workflow, adjacent solutions |
| **Decision-ready recommendations** | Shows "who it fits", "what it needs", "what to avoid" |
| **Dual-mode loop** | Quick discovery → Deep research, with clear next steps |

## Installation

```bash
cd ~/.claude/skills
git clone https://github.com/zhuxian518/idea-to-repo.git
```

## Usage

You can use either English or Chinese prompts. In Claude Code, simply say:

```
I want a tool to organize AI information I read every day
```

Or:

```
Any open-source budgeting app you recommend?
```

Or something vague:

```
I want something that reduces information anxiety
```

The skill will automatically:
1. Infer your root need (with ≤1 round of confirmation if needed)
2. Search GitHub from multiple angles
3. Filter out irrelevant/abandoned projects
4. Give recommendations + "not recommended" + next steps

### Dual-Mode Usage

- **Default**: Quick discovery mode — get 1-3 candidates + next steps
- **Go deeper**: Interested in one? Say `research XXX in depth`
- **System will**: Switch to single-project fit evaluation

## Abstract Need Examples

| User says | System infers | Search directions |
|-----------|---------------|-------------------|
| "reduce information anxiety" | Behavior intervention + Organizing | `focus tool`, `content curation`, `digital minimalism` |
| "easier to stick with learning" | Behavior intervention + Learning aid | `habit tracker`, `spaced repetition`, `streak` |
| "make information more organized" | Organizing + Knowledge capture | `knowledge management`, `wiki`, `organizer` |

### Highly Abstract Input Demo

**Input**: `I want something that reduces information anxiety`

**System infers**: Behavior intervention + Organizing → User wants to control information intake

**First directions**: `focus tool` / `content curation` / `digital minimalism` (not generic "productivity tools")

**First suggestion**: Try content curation tools like Hoarder, Omnivore; or focus limiters like website blockers

## Example Output

```markdown
## 🎯 I understand you want...

A tool to collect and organize AI-related information

---

## Top Pick

**Hoarder** [Ready-to-use]

> AI-powered bookmark manager with auto-tagging and full-text search

- Fit: ⭐⭐⭐⭐⭐ | Deploy: Medium (Docker)
- For: Self-hosters with a server
- 👉 [GitHub](link) | [Demo](link)

---

## Also Worth Checking

| Project | Summary | Ease |
|---------|---------|------|
| [Omnivore](link) | Read-later + highlights | ⭐⭐ |
| [Linkwarden](link) | Team bookmarks | ⭐⭐ |

---

## ⚠️ Looks Related, But Skip

| Project | Reason |
|---------|--------|
| [awesome-ai-tools](link) | Just a resource list, not a tool |

---

## 👇 Next Steps

1. **[Try Demo](link)** - 5 minutes to see if it fits
2. "research Hoarder in depth" - Deep dive analysis
3. "not satisfied, try another direction" - Try something else
```

## File Structure

```
idea-to-repo/
├── SKILL.md                      # Core execution instructions
├── README.md                     # Chinese documentation
├── README_en.md                  # English documentation
└── references/
    ├── routing-rules.md          # Routing logic
    ├── root-needs.md             # Root need classification
    ├── query-patterns.md         # 6 query types generation
    ├── search-mapping.md         # Term mapping quick reference
    ├── evaluation-criteria.md    # Evaluation standards
    └── output-templates.md       # Output templates
```

## Design Principles

| Principle | Description |
|-----------|-------------|
| Conclusion first | Direction given within first 5-8 lines |
| Minimal questions | At most 1 round of multiple choice |
| README fit first | Feature fit prioritized, popularity as secondary signal |
| Show "not recommended" | Help users save time |
| Clear next steps | Always know what to do next |

## Exclusion Rules

Automatically filters out:
- `archived` / `deprecated` repos
- Long inactive + no issue response
- Title matches but README doesn't
- Frameworks/libraries (not ready-to-use tools)
- Tutorials/courses (not actual tools)

## License

MIT
