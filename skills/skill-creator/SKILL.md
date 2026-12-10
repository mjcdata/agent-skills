---
name: skill-creator
description: Create or revise a portable Agent Skill from a repeatable task. Use when turning an existing workflow into a skill, adding a skill to a library, or improving an existing SKILL.md.
---

# Skill Creator

Turn one repeatable job into a folder that another agent can use without the original conversation. A skill is instructions and optional supporting files, not a new app or permission grant.

## Inputs and output

Use the job to be done, when it should run, the inputs it needs, the expected result, and any limits. If revising a skill, read its current instructions, references, and examples first. Return the skill folder (or clearly labeled file contents if you cannot write files), a short change summary, and what was tested.

## Check the current standard

At the start of each creation or revision, read the official [Agent Skills specification](https://agentskills.io/specification). Use it for the current package layout, required fields, and naming rules. Distinguish requirements from recommendations and client-specific features. Examples and templates in this skill are starting points, not the source of truth.

- **If the standard changes:** Apply the current requirements to the skill in scope. Preserve its intended behavior and unrelated files. Describe what changed and any compatibility tradeoff. If following a new rule would break a declared target or require migrating other skills, flag the conflict before making that broader change. Do not rewrite this skill or the rest of the library automatically.
- **If the standard is unavailable:** Use a dated, previously verified reference if one was supplied; otherwise use the existing skill or the minimal example as a starting point. Label the output as a draft with current-spec compliance unverified. Do not present it as validated against the latest standard.
- **When reporting validation:** Name the source, the date checked, and any published version or revision actually visible. Say whether you checked manually or with a validator. If a compatible official validator is already available, run it; otherwise compare with the specification and report that no validator ran. A format check does not prove that an agent can find or use the skill.

## Workflow

1. Define one job and one observable result. Name one request that should trigger the skill and one nearby request that should not. If a missing decision changes the result, permissions, or stopping point, ask one focused question. Otherwise work from a stated assumption.
2. Write `skills/<name>/SKILL.md` in a library, or `<name>/SKILL.md` when handing over a standalone folder. Follow the current specification for the folder name, metadata, and entry file. The minimal shape used by this library today is YAML with `name` and `description` at the top of `SKILL.md`; use it as a draft starting point if you cannot check the standard.
3. In the body, explain the inputs, steps, result, what to do when information or tools are missing, and how to check the output. Include an example. Keep the instructions usable without a specific product when possible. State actual tool requirements and give a text fallback when one exists.
4. Add supporting files only when they earn their place. Put detailed guidance in `references/`, executable helpers in `scripts/`, and reusable templates in `assets/` if needed. Link to them using relative paths. Keep sample data fictional and never copy credentials or private project notes into a public skill.
5. Verify the package. Follow the validation guidance above. Check that paths resolve and that a normal case and a missing-input case produce the expected result. If a fresh agent is available, give it only the folder and a task, then check what it actually did. Report guided checks separately from independent agent tests. Update the library index if there is one; do not call the skill published until verified in the intended location.

## Example

“Make a skill that lets the next agent resume an in-progress project.” Create `project-handoff/SKILL.md`. It should produce a short handoff with the outcome, verified status, next action, and approval boundaries. It should not assign new permissions or ask the user to repeat details already in the notes.
