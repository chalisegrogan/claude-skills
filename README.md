# Claude Skills

Personal Claude Code skills: reusable context files that load into Claude when working on specific tasks.

## What is a skill?

A skill is a `SKILL.md` file that Claude Code loads at the start of a session. It contains domain knowledge, conventions, and reference material that would otherwise need to be re-explained every conversation. Skills are invoked via `/skill-name` in Claude Code.

## Installing a skill

Skills are managed through the Claude Code skills plugin. To install a skill from this repo, copy the skill's `SKILL.md` into your local skills directory and restart Claude Code. The exact path depends on your Claude Code setup. Check the skills plugin settings or the [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code) for the correct location on your machine.

## Skills in this repo

| Skill | Description |
|-------|-------------|
| [ck3-mod](./ck3-mod/) | CK3 modding assistant: decisions, modifiers, localization, scripted triggers, achievement compatibility |
| [meeting-notes](./meeting-notes/) | Convert raw meeting transcripts into structured notes; supports standups, kickoffs, design reviews, technical discussions, planning, and interview evals |
