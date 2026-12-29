---
name: empirical-research
description: Research a new request or idea against the project's principles and goals, then check it empirically before recommending it. Use for feature requests, "should we use X", refactors, new dependencies, perf ideas, or any ask where the answer should be tested rather than guessed.
---

# /empirical-research

Opinions are cheap. Run the experiment.

## Steps
1. **Restate the ask** in one line, and name the goal(s) in `GOALS.md` it should move.
2. **Check principles.** List the principles in `PRINCIPLES.md` it supports or conflicts with. If it conflicts, say so up front.
3. **Form 1–3 hypotheses**, e.g. "Switching to X cuts build time by >20% without breaking tests."
4. **Design the smallest experiment** that could prove each one wrong:
   - a benchmark, a spike branch, a prototype, a test, a profile or a doc and source check;
   - timebox it (default 20 minutes) and say what you'll measure.
5. **Run it.** Use a scratch branch or worktree, never the main branch. Record the commands and raw numbers.
6. **Report:**
   - **Verdict:** adopt / reject / needs more data.
   - **Evidence:** before → after numbers and the commands to reproduce them.
   - **Principles and goals:** which ones it helps or hurts.
   - **Cost:** complexity, maintenance, risk.
7. **Stop** and let the user decide. Don't merge experiment code unless asked.

## Rules
- No result without evidence. If you couldn't test it, say "untested" and say why.
- Prefer primary sources (official docs, source code, your own measurements) over blog posts.
- If the experiment shows a principle or goal is wrong, propose an update through `/design-principles` or `/project-goals`.
