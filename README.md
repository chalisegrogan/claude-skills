# Claude Skills

Personal Claude Code skills — reusable context files that load into Claude when working on specific tasks.

## What is a skill?

A skill is a `SKILL.md` file that Claude Code loads at the start of a session. It contains domain knowledge, conventions, and reference material that would otherwise need to be re-explained every conversation. Skills are invoked via `/skill-name` in Claude Code.

For more on how skills work, see the [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code).

## Installing a skill

1. Copy the skill's `SKILL.md` into your Claude Code skills directory:
   ```
   ~/.claude/skills/<skill-name>/SKILL.md
   ```
2. Restart Claude Code — the skill will appear in your available skills list.

## Skills in this repo

| Skill | Description |
|-------|-------------|
| [ck3-mod](./ck3-mod/) | CK3 modding assistant — decisions, modifiers, localization, scripted triggers, achievement compatibility |
