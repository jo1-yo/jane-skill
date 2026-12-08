# jane

Jane Zhang's prompting playbook as an agent skill. It covers fiction, images, video and voice. Your agent learns the patterns behind work that shipped.

Install page: https://imjane.top/jane-skill

## Install

**Claude Code**
```
/plugin marketplace add jo1-yo/jane-skill
/plugin install jane@jane
```

**Any agent that reads skills** (Claude.ai, Codex, Cursor, Gemini CLI, etc.): copy `skills/jane/` into that tool's skills folder. For Claude Code, that folder is `~/.claude/skills/jane`.

**Anywhere else:** paste `skills/jane/SKILL.md` into your system prompt, and add the reference file you need.

## What's inside

| File | For |
|---|---|
| `SKILL.md` | 10 rules and quick fixes |
| `references/fiction.md` | Mini-novel standard, logline formula, the writing prompt, character chat |
| `references/image.md` | LOOK strings, portrait/cover/place templates, face consistency |
| `references/video.md` | Shot-writer prompt, image-to-video clips, short-form ads, loops, sound |
| `references/voice.md` | Character voices that don't sound like AI |
| `references/orchestra.md` | Running big batches with many agents |

Each technique is tagged with how strong the evidence is: approved, rejected-and-fixed, or shipped.

## License
MIT
