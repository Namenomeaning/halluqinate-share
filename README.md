# halluqinate-share

Prompts and skills from [halluqinate](https://github.com/Namenomeaning) videos about AI coding and AI agents.

| Skill | What it does | Source |
| --- | --- | --- |
| [`/delete-comment`](delete-comment/) | Sorts every code comment into four kinds and deletes the useless ones. | Matt Pocock's prompt |
| [`/gardener`](gardener/) | Finds the mistakes agents keep repeating, pulls them out, and adds a check so they can't grow back. | Lauren Tan's codebase gardener |
| [`doctor`](doctor/) | Checks your rules, skills and prompts against the official guide of the model you use, for Codex, Gemini and other agents. | Anthropic's prompt-audit guide |

## Install a skill in Claude Code

Copy the skill's folder into your project's `.claude/skills/`:

```sh
git clone https://github.com/Namenomeaning/halluqinate-share
mkdir -p .claude/skills
cp -r halluqinate-share/delete-comment .claude/skills/
```

Then type `/delete-comment` in Claude Code.

For Codex, Gemini CLI and Antigravity, see [`doctor`](doctor/#install).
