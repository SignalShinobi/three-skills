# three-skills

![The 2027 agent playbook](assets/01.png)

Three elemental skills for coding agents, for **Claude Code** and **Codex**:

| Skill | What it gives your agent |
|---|---|
| `/design-principles` | The durable rules it uses to make decisions when you're not there |
| `/project-goals` | How success is measured, for the whole project and each subsystem |
| `/empirical-research` | Every new ask is tested against your principles and goals, with evidence |

Inspired by [Lauren Tan's post](https://x.com/poteto/status/2137630422595231887): *"in 2027 you will probably only need these 3 elemental ones so your agents can work more autonomously."* These are my own implementations of her one-line descriptions, not her files.

## Install: send this to your agent

```
Read https://github.com/SignalShinobi/three-skills and install the 3 skills from /skills into my skills folder.
Then run /design-principles and /project-goals on this repo. Draft both files, show me every item and wait for my approval before writing anything.
```

Or install manually: copy the `skills/` folders into `~/.claude/skills/` (Claude Code), or into your Codex skills folder and reference them from `AGENTS.md`.

## How to use them
1. **Week 1: stay in the loop.** Let the agent draft `PRINCIPLES.md` and `GOALS.md`, and correct it a lot.
2. **Then let it decide.** It cites a principle for each decision and reports goal movement after each task.
3. **New idea? Run `/empirical-research`.** It forms hypotheses, runs the smallest experiment on a scratch branch and gives a verdict with numbers. You decide.

Rules baked in: nothing is written without your approval, no result without evidence, and experiments never touch the main branch.

---
Made by [@SignalShinobi](https://x.com/SignalShinobi). Follow for more agent setups.
