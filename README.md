# AI evals

How many real bugs does an AI code review find, and how often does it raise a false alarm?

This repository tests that on bugs that really happened, using a project's own git history.

**Status:** just started. There are no results yet.

## Method

1. **Collect cases.** Find fixed bugs in the git history. The commit just before a fix still has the bug. Add a few changes with no known bug, to count false alarms.
2. **Write the right answer** for each case by hand: what breaks, an example, and how serious it is.
3. **Run the review** three times per case. The AI sees only the old code, never the fix, the answer or later commits.
4. **Score each run:** bug found or missed, and the number of false alarms.
5. **Read every miss** and group the misses by reason.
6. **Change one thing** in the prompt, run again and compare. Keep some cases aside for a final check.

## Limits

- A small set gives rough numbers. A small change in the score can be luck.
- Bugs that were first found by an AI review make the score look better than it is, so each case records who found the bug.
- "No known bug" does not prove that a change has no bug.

## Use it on your own project

Copy [`template/`](template) into a folder named after your project and fill it in. Read [`RULES.md`](RULES.md) before you publish anything.
