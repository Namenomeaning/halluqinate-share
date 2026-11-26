# /delete-comment

A Claude Code skill that sorts every code comment into four kinds and deletes the useless ones. It is built from a prompt by [Matt Pocock](https://x.com/mattpocockuk).

## Use it

Copy this folder into your project's `.claude/skills/`, then type `/delete-comment`, or `/delete-comment src/billing` for one part of the code.

## The original prompt

Matt Pocock posted it on X on 20 November 2026: https://x.com/mattpocockuk/status/2123798388227403983

Paste it into any coding agent to run the clean-up once. It also asks the agent to write the skill for you.

```text
Take a look at every code comment in <my codebase | this section of the code>.

Categorise each comment as:

- Tautology: simply repeats what is already visible from the code
- Excuse: many comments allow the agent to get away with a hacky implementation, which then gets propagated through the code
- Stale: references code or implementation information that is no longer relevant
- Decision Record: documents an important, non-obvious decision about the code

For each comment, take this action:

- Tautology/Stale: delete the comment
- Excuse: delete the comment and file an issue to fix the hacky implementation
- Decision Record: move it into an ADR

Once this is done:

- Create a lint rule banning comments for <my codebase | this section of the code>
- Take a ratchet approach, assuming not all comments will be deleted this PR
- Create a /delete-comment skill in this repository so we can repeat this process later
- Estimate for me how many lines of code we'll shed by deleting all comments
```
