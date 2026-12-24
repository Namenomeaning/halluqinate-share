---
name: gardener
description: Walk the codebase like a gardener, find the mistakes coding agents keep repeating (comments everywhere, a forgotten rule, a second copy of a function that already exists), pull each one out, and add a check that fails if it grows back. Use when the user types /gardener or asks to deslop the codebase.
disable-model-invocation: true
---

Scope: the path the user names. With no path, the whole codebase, with most weight on recent changes.

Assume every contributor is an agent that reads only the files it opened, copies the nearest example, and takes the shortest path that compiles. When the code and the rules disagree, the code wins. So a weed left in the code gets copied, and a rule in a doc does not stop it.

## Steps

1. **Find the weeds.** Read the recent commits, reverts, review comments, the agent instruction files (`AGENTS.md`, `CLAUDE.md`) and the comments that explain workarounds. Look for:
   - a helper written again where one already exists;
   - a comment that repeats the code, or excuses a hack;
   - a workaround copied from file to file;
   - a rule in the instruction file that the code breaks;
   - a lint suppression creeping in.

   Leave alone generated files, and code that a comment or a rule says differs on purpose.

   Group them into kinds. A kind counts once it has shown up twice. Rank the kinds by how many fixes each one caused, and take three at most. Done when each kind you take has its evidence: the files and commits where it shows.

2. **Stop it growing back.** Do this before you clean up, so no new copy lands while you work. Fix each kind at the highest level that works:
   1. **Structure.** Give each job one owner and hide internals, so the wrong import fails.
   2. **Types.** Make the bad state impossible to write.
   3. **A lint rule.** If bad code still compiles, add a lint or CI check. Its error names what to use instead, for example `Use formatDate from utils/date.ts`. If the pattern is still common, ratchet: allow the count that remains and fail on any more.
   4. **A test** for behaviour that none of the above can catch.
   5. **A line in the instruction file**, last, and only for a judgement call. Nothing fails when an agent skips it.

   Done when each kind has its check, and the check fails on a real past mistake from step 1. Run it once against that mistake to prove it.

3. **Pull the weed.** Keep one way and delete the others: point every caller of a copied helper at the original, then delete the copy; delete comments that repeat the code; delete the old way an agent would copy. Two copies can look the same and act differently, so compare how they behave before you merge them, and keep a difference that a caller needs. Done when one way is left, or, for a ratchet, when the allowed count is lower than when you started.

4. **Prove nothing broke.** Run the project's tests, types, and lint on the result. A weed whose fix you cannot check goes in the report, not in a pull request.

5. **Deliver small.** One small pull request per weed, each with its check. If a weed already has an open pull request, or the owner closed one for it, skip it. Never merge your own pull requests without the owner's approval.

6. **Report.** For each kind: what you pulled, the evidence, the level you picked and why a higher one did not work, and the check that now stops it. List the kinds you left for the next run. If you found nothing, say so in one line.

## Run it again

Run `/gardener` after a busy week, or each time you catch an agent repeating a mistake. When a mistake comes back that already had a rule in a doc, it is a weed: move it up to a check.

## Source

The idea is Lauren Tan's: samwise, the codebase gardener she introduced on X on 5 December 2026 (https://x.com/poteto/status/2129302748898484386), and her principle from the talk "All Code Is Slop (Except Mine)": trust the test, not the agent (https://www.youtube.com/watch?v=O_zcc6Xl12g). The ladder in step 2 follows her `/correct` skill in pstack (https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md).
