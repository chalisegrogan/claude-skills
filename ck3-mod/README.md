# CK3 Modding Skill

Claude Code skill for Crusader Kings III modding. Loads conventions, correct syntax, and reference tables so Claude doesn't need to guess at effect names, localization format, or file structure.

## What this skill covers

- Repo layout and `descriptor.mod` format
- Decision syntax (including common gotchas like `picture` block syntax, `is_shown` vs `is_valid`)
- All common character effects: skills, lifestyle XP, traits, gold, legitimacy, dynasty renown
- Modifier fields and the duchy limit scripted trigger override
- Localization file format and rich text tags
- Spouse scoping
- Achievement compatibility rules
- Where to find vanilla game files for reference

## Installing

Copy [`SKILL.md`](./SKILL.md) into your local skills directory and restart Claude Code. See the [repo README](../README.md) for details on where that directory lives.

## Repo this skill targets

[CK3-Mods-For-Achievement-Hunting](https://github.com/chalisegrogan/CK3-Mods-For-Achievement-Hunting)

Current mod: `legendary_bloodline` (prefix `lb_`)
