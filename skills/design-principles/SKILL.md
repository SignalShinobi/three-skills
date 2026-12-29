---
name: design-principles
description: Draft, maintain and apply the durable principles this project uses to make decisions. Use when starting work on a project, when a decision has trade-offs (architecture, UX, dependencies, scope), or when the user says "write our principles" / "what would we decide here".
---

# /design-principles

Principles are the rules you use to decide when the user isn't there. They live in `PRINCIPLES.md` at the repo root.

## If PRINCIPLES.md doesn't exist: draft it
1. Read the repo: README, docs, recent commits, code style, tests and open TODOs.
2. Infer 5–10 principles the codebase **already** follows. Each one has:
   - **Principle:** one imperative line, e.g. "Prefer boring, well-known dependencies."
   - **Why:** the reason, in one or two lines.
   - **Evidence:** file paths or commits that show it.
   - **Trade-off:** what we knowingly give up.
3. Mark each as `confirmed` or `proposed`. Show the list to the user and ask them to keep, edit or delete each one. **Do not write the file until the user approves.**

## If PRINCIPLES.md exists: apply it
- Before any non-trivial decision, cite the principle(s) it follows, e.g. "Following P3: …".
- If two principles conflict, or none covers the case, stop and ask. Then propose a new principle or an edit, and add it once the user approves.
- Never silently break a principle. If breaking one is right, say so and propose the change.

## Keep it alive
- Max 12 principles. If a new one is needed, merge or retire an old one.
- Every principle must be testable: a reviewer could point at a diff and say "this violates P4".
