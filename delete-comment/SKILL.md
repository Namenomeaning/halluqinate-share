---
name: delete-comment
description: Sort every code comment into Tautology, Excuse, Stale or Decision Record, then delete, file an issue, or move it into an ADR. Use when the user types /delete-comment or asks to clean up code comments.
---

Scope: the path the user names. With no path, the whole codebase.

## Steps

1. Read every code comment in scope. Done when each comment has one category:
   - **Tautology:** simply repeats what is already visible from the code.
   - **Excuse:** lets a hacky implementation stand, which then gets propagated through the code.
   - **Stale:** references code or implementation information that is no longer relevant.
   - **Decision Record:** documents an important, non-obvious decision about the code.

2. Act on each comment. Done when every comment in scope has had its action:
   - **Tautology, Stale:** delete the comment.
   - **Excuse:** delete the comment and file an issue to fix the hacky implementation.
   - **Decision Record:** move it into an ADR.

3. Keep comments out. Done when a lint rule bans comments in scope:
   - Create the rule if the project has none.
   - Take a ratchet approach: assume not every comment is deleted in this PR, so the rule allows the count that remains and fails on any more.

4. Report the count of comments in each category, the issues filed, the ADRs written, and how many lines of code the deletions shed.

## Source

Adapted from Matt Pocock's "Prompt of the day", posted on X on 20 November 2026: https://x.com/mattpocockuk/status/2123798388227403983
