# skill-optimizer

A skill for auditing, cleaning, and optimizing AI agent skill packs.

Everyone tells you to install more skills. Nobody cleans them. Unused skills cost context, tokens, and speed — every skill description sits in your agent's context on every conversation, whether you use that skill or not.

This skill came out of a real cleanup: a pack that had grown to 91 skills was audited down to 88 (3 dead/duplicated skills removed), and a lean 32-skill pack was built from it for a second agent. Those are the real numbers from that run, not a benchmark.

## What it does

- Inventories your skills: count, total size, biggest ones, and dead skills with no `SKILL.md` (they never load — pure weight)
- Finds duplicates doing the same job and keeps the best one
- Protects token-saving, precision, and efficiency skills — those are never deleted
- Flags irregular or broken skills for removal
- Builds a lean pack for another agent (OpenCode, Hermes, Claude Code, or any `SKILL.md`-compatible agent)
- Reports before/after counts and sizes, without inventing speed gains

## What it does not do

- It is not an autonomous robot. It runs when you ask your agent to use it, and it shows you the removal list before deleting anything, unless you pre-authorize a category.
- It does not install skills for you and does not publish anything.
- Scheduling (cron, n8n, etc.) is optional and up to you — the skill itself just audits and cleans on demand.
- Curation is not authorship: optimizing a pack does not make other people's skills yours, and the skill says so.

## Install

Copy the `skill-optimizer` folder (the one containing `SKILL.md`) into your agent's skills folder, then start a new session.

- Claude Code: `~/.claude/skills/skill-optimizer/`
- Other `SKILL.md`-compatible agents (OpenCode, Hermes, etc.): use that agent's skills folder — check its docs for the exact path.

## Example usage

Ask your agent, in plain words:

> Use skill-optimizer to audit my skills folder. Show me duplicates, dead skills, and the heaviest descriptions before deleting anything.

> Build a lean pack of only the essential skills for my other agent, and tell me what you left out and why.

> I'm about to install this big skill pack. Compare it with what I already have first.

A typical report looks like this (illustrative format; numbers come from your real folder):

```text
Skills before: 91   Skills after: 88   Removed: 3
- dead: 1 (no SKILL.md, never loaded)
- duplicate: 2 (same job as a better skill already installed)
- protected, kept: token-saving / precision / efficiency skills
Lean pack exported: 32 essential skills
```

## Rules it follows

1. Never delete without the owner seeing the list, unless a category was pre-authorized.
2. Token-saving, precision, and efficiency skills are protected — never deleted.
3. Disk size is not token cost. What weighs on every conversation is the description in context, so useless description text gets cut.
4. Never install a giant pack without comparing it against what is already installed.
5. Report real before/after numbers. No invented speed gains.

## License

MIT. Created by Guilherme Rannow with Muse, 2026.
