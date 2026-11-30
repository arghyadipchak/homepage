# ⚙️ AI Prompt Playbook & Customization Guide

This repository ships agent skills in `.agents/skills/` and rules in [`AGENTS.md`](../AGENTS.md) for AI coding assistants (**Claude Code**, **Gemini CLI**, **Antigravity**). Ask in plain words, and the assistant picks the matching skill

> [!NOTE]
> **Claude Code** loads the skills automatically through `.claude/skills/`. You can also invoke them directly: `/academicpages-add-publication`, `/academicpages-content-operations`, and `/academicpages-template-sync`. Antigravity and Gemini CLI discover `.agents/skills/` on their own. If an assistant does not pick a skill up, name its path in the prompt, e.g. "following `.agents/skills/academicpages-content-operations/SKILL.md`"

> [!TIP]
> The [Astro docs MCP server](https://docs.astro.build/en/guides/build-with-ai/) is preconfigured for Claude Code (`.mcp.json`) and Gemini CLI (`.gemini/settings.json`), so assistants check current Astro APIs instead of remembered ones

---

## ✍️ Content Authoring

```markdown
Add this paper to my site: https://arxiv.org/abs/2501.01234
```

```markdown
Add my invited talk "[Title]" at [Venue] on [YYYY-MM-DD], slides at `/files/slides.pdf`
```

```markdown
Add the course I taught in Spring 2026: CS 101 at [University], an undergraduate intro course
```

```markdown
Add a portfolio project "[Title]" to `src/content/portfolio/` with timeline [Dates] and repo [URL]
```

```markdown
Write a blog post about [topic] with the key equations typeset in KaTeX
```

```markdown
Update my CV in `src/data/cv.ts` and `src/pages/cv.astro` with [new entry details]
```

---

## 🔄 Template Upgrades

```markdown
Upgrade my site to the latest academicpages-astro template release
```

---

## 📚 Operational Reference

| Focus Area            | Technical Reference             | Operational Skill                                                                                                 |
| :-------------------- | :------------------------------ | :---------------------------------------------------------------------------------------------------------------- |
| **Configuration**     | [docs/CONFIG.md](CONFIG.md)     | —                                                                                                                 |
| **Content Authoring** | [docs/CONTENT.md](CONTENT.md)   | [`.agents/skills/academicpages-content-operations/`](../.agents/skills/academicpages-content-operations/SKILL.md) |
| **Adding Papers**     | [docs/CONTENT.md](CONTENT.md)   | [`.agents/skills/academicpages-add-publication/`](../.agents/skills/academicpages-add-publication/SKILL.md)       |
| **Markdown & Math**   | [docs/MARKDOWN.md](MARKDOWN.md) | —                                                                                                                 |
| **Template Upgrades** | [docs/SYNC.md](SYNC.md)         | [`.agents/skills/academicpages-template-sync/`](../.agents/skills/academicpages-template-sync/SKILL.md)           |

> 🤖 **Master AI Rules**: For engineering standards, quality gates, and agent rules, see [**AGENTS.md**](../AGENTS.md)
