# doctor

A skill for coding agents (Codex, Gemini CLI, Antigravity, Claude Code) that checks your setup after a model change. It finds which model you are on, reads that model's official guide, and audits your AGENTS.md / CLAUDE.md / GEMINI.md, rules, skills and prompts against it.

Nothing changes until you say so. You get a one-page HTML report and reply with the labels you want, for example `C1 D1`.

## Install

Paste this to your coding agent:

```text
Install the skill in https://github.com/Namenomeaning/halluqinate-share/tree/main/doctor for this project.
```

Or copy the `doctor/` folder yourself:

| Agent | For every project | For one project | Call it |
| --- | --- | --- | --- |
| Codex ([docs](https://learn.chatgpt.com/docs/build-skills)) | `~/.agents/skills/` | `.agents/skills/` | `$doctor` |
| Gemini CLI ([docs](https://geminicli.com/docs/cli/skills/)) | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` | "use the doctor skill" |
| Antigravity ([docs](https://antigravity.google/docs/skills)) | `~/.agents/skills/` | `.agents/skills/` | `/doctor` |
| Claude Code ([docs](https://code.claude.com/docs/en/skills)) | `~/.claude/skills/` | `.claude/skills/` | see below |

**On Claude Code** you already have `/doctor prompt-audit`, and a skill named `doctor` would replace `/doctor`. To have both, rename the folder and the `name` line in `SKILL.md` to `prompt-doctor`, then call `/prompt-doctor`.

**Any other agent:** put the folder where it loads skills, or ask it to read `doctor/SKILL.md` and follow it.

## What the report shows

1. Your model, and the guide it used. If there is no guide for exactly your model, it says so.
2. **Clashes:** two instructions that pull against each other, like "never touch the DB" next to a migration procedure.
3. **Drop** and **Fix:** the line now, the new line, why, and a quote from the guide when there is one.
4. **Keep:** what looks removable but only you know.

So far it has been tried on Codex only. A removal is a guess until you try it: apply one, run a task that line was for, and put it back if the result gets worse.

## Sources

- Anthropic's public [prompt-audit guide](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md), for the general questions, in our own words
- The guide of the model you use, which the skill looks up each time
