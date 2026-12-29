---
name: project-goals
description: Define and track how success is measured for the whole project and each subsystem. Use when starting a project, before prioritizing work, when asked "is this done / is this better", or when the user says "set our goals" / "what should we measure".
---

# /project-goals

Goals define "better" in numbers or checkable facts. They live in `GOALS.md` at the repo root.

## If GOALS.md doesn't exist: draft it
1. Read the repo and `PRINCIPLES.md` (if it exists) and list the subsystems (e.g. API, UI, data pipeline, build).
2. For the **project** and for **each subsystem**, propose:
   - **Goal:** the outcome, in one line.
   - **Metric:** how to measure it, e.g. p95 latency, test pass rate, bundle size, error rate, time-to-first-render, or a manual checklist.
   - **How to check:** the exact command, script or steps an agent can run.
   - **Current value:** measure it now if you can. Otherwise write `unknown` and say how to get it.
   - **Target:** what counts as success.
3. Show the list to the user and ask them to keep, edit or delete. **Do not write the file until the user approves.**

## Use it
- Before starting a task, name the goal it moves.
- After finishing, re-run the "how to check" and report before → after. If no goal moved, say so.
- If a task helps one goal but hurts another, flag the trade-off before merging.

## Keep it honest
- No vanity metrics. Every metric must be something a change can move.
- Re-measure current values at least once per milestone and update the file.
