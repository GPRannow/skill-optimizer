---
name: skill-optimizer
description: Audit, test, select, clean, and optimize an AI agent skill pack. Removes duplicates, dead skills, and heavy descriptions, protects token-saving, precision, and efficiency skills, builds a lean pack for another agent, and reports real before/after numbers. Use when a skill pack feels big, slow, or duplicated, before exporting skills to another agent, or before installing a large new pack. Created by Guilherme Rannow with Muse, 2026, after cleaning a real pack from 91 to 88 skills and building a lean 32-skill pack from it.
---

# Skill Optimizer

Rule behind this skill: everyone tells you to install more skills, nobody cleans them. An unused skill is weight, tokens, and slowness.

## When to use

- A skill pack that grew large, slow, or full of duplicates
- Before exporting skills to another agent (OpenCode, Hermes, Claude Code, or any SKILL.md-compatible agent)
- Before installing a new skill or a large pack — compare first, install second

## Process

1. **Inventory.** Count the skills, total size, and the biggest ones. A folder without `SKILL.md` is dead: it never loads, it is pure weight.
2. **Duplicates.** Same job done by two skills: keep the best one, remove the rest with the owner's approval.
3. **Dead weight.** Unused, no `SKILL.md`, or an abandoned topic: remove with the owner's approval.
4. **Protected, never delete.** Token-saving, precision, and efficiency skills. If a better one in those categories shows up, flag it; install directly only if the owner pre-authorized that category.
5. **Heavy descriptions.** Disk size is not token cost. What weighs on every conversation is the description sitting in context. Cut useless description text.
6. **Test.** If a skill behaves irregularly, warn the owner, uninstall it, and delete all of it.
7. **Lean pack.** For another agent, export only the essentials, with a README giving the exact install path and rules ready to paste into a free LLM.
8. **Report.** How many there were, how many left, how many stayed, size before/after. Never invent speed gains.

## Limits

- Never delete without the owner seeing the list, unless a category was pre-authorized.
- Never install a giant pack without comparing it against what is already installed.
- This skill audits and cleans on demand. It is not an autonomous robot and does not run, install, or publish anything on its own; scheduling is optional and up to the owner.
- Curation and optimization are not authorship of other people's skills. Say so plainly.
