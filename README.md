# Agent Skills

A portable library of skills for AI agents. Each skill is a small folder with a `SKILL.md` and any files it needs. The library uses the [Agent Skills format](https://agentskills.io/specification) and does not require a particular agent or a library-wide install.

## Skills

| Skill | What it does | Status |
| --- | --- | --- |
| [Skill Creator](skills/skill-creator/SKILL.md) | Turns one repeatable task into a portable skill. | Draft |
| [Project Handoff](skills/project-handoff/SKILL.md) | Gives the next agent enough context to resume a project. | Draft |
| [Job Application](skills/job-application/SKILL.md) | Preflights, prepares, submits with approval, and verifies receipt of a selected application. | Draft |

Draft means the instructions are available for review, but independent agent testing is still pending.

## Use a skill

Give your agent the link to the skill folder and tell it what you want done. If it cannot open GitHub, give it the complete folder instead. For an agent that supports installing skills, follow that agent’s setup instructions.

> Read the Project Handoff skill. Use it to write a handoff from the project notes I’ve shared. Keep the current approval boundaries and identify the next concrete step.

## Add a skill

Start with [Skill Creator](skills/skill-creator/SKILL.md). Keep each skill focused on one job. Use a separate folder under `skills/` and add supporting files only when needed. Add the new skill to the table after checking its instructions and links.

[MIT license](LICENSE)
