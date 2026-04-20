---
name: ck3-mod
description: "CK3 (Crusader Kings III) modding assistant for the repo at ~/Development/CK3-Mods-For-Achievement-Hunting. Use this skill whenever the user wants to create a new CK3 mod, edit existing mod files, look up correct CK3 effect/trigger/modifier names, understand mod file structure, or debug why a mod isn't working. Trigger on any mention of CK3 modding, Paradox scripting, decisions, scripted triggers, localization yml, descriptor.mod, or anything related to Crusader Kings III mod files."
---

# CK3 Modding Assistant

This skill captures conventions and correct syntax for the CK3-Mods-For-Achievement-Hunting repo.

## Repo layout

```
~/Development/CK3-Mods-For-Achievement-Hunting/
├── .gitignore
├── README.md
└── <mod_name>/
    ├── descriptor.mod               ← tracked in git
    ├── common/
    │   ├── decisions/
    │   ├── modifiers/
    │   └── scripted_triggers/
    └── localization/english/
```

- **CK3 mod folder (macOS):** `~/Documents/Paradox Interactive/Crusader Kings III/mod/`
- **CK3 game files:** `~/Library/Application Support/Steam/steamapps/common/Crusader Kings III/game/`
- The outer `<mod_name>.mod` launcher file lives in the CK3 mod folder and is **not tracked in git** — it contains an absolute machine path. Only `descriptor.mod` inside the mod folder is tracked.
- Symlink the mod folder into the CK3 mod directory so edits are live immediately.

## Current mod: `legendary_bloodline` (prefix `lb_`)

```
legendary_bloodline/
├── descriptor.mod
├── common/
│   ├── decisions/lb_decisions.txt
│   ├── modifiers/lb_modifiers.txt
│   └── scripted_triggers/00_title_triggers.txt
└── localization/english/lb_l_english.yml
```

New mods should follow the same pattern: pick a short prefix, use it for all identifiers and filenames.

## descriptor.mod

```
name="Mod Display Name"
supported_version="*.*.*"
version="1.0.0"
tags={
	"Gameplay"
}
```

Use `supported_version = "*.*.*"` to avoid the launcher flagging the mod as outdated.

## .gitignore conventions

```gitignore
# macOS
.DS_Store

# VS Code
.vscode/

# Paradox launcher files are machine-specific
*.mod
!*/descriptor.mod
```

## Decisions (`common/decisions/`)

```pdxscript
my_decision = {
    picture = {
        reference = "gfx/interface/illustrations/decisions/decision_personal_religious.dds"
    }
    desc = my_decision_desc

    is_shown = {
        is_ai = no
        NOT = { has_character_modifier = my_modifier }
    }

    is_valid = {
        # conditions shown greyed-out with tooltip when not met
    }

    cost = {
        gold = 0
        prestige = 0
        piety = 0
    }

    effect = {
        # effects here
    }

    ai_will_do = {
        base = 0
    }
}
```

Key rules:
- `picture` requires block syntax: `picture = { reference = "path.dds" }` — plain string form does NOT work
- Use `desc`, not `title` — the decision name in the UI comes from the localization key matching the decision's ID (e.g. `my_decision:0 "Display Name"`)
- `is_shown` hides the decision entirely; `is_valid` shows it greyed-out with a tooltip explaining why it's blocked
- One-time-use gate: apply a modifier in the effect, then check `NOT = { has_character_modifier = that_modifier }` in `is_shown` — no separate flag needed
- In debug mode, CK3 forces all decisions visible regardless of `is_shown` — this is normal, not a bug

## Common effects (character scope)

| Effect | Usage |
|--------|-------|
| Skills | `change_diplomacy = 20`, `change_martial = 20`, `change_stewardship = 20`, `change_intrigue = 20`, `change_learning = 20` |
| Lifestyle XP | `add_diplomacy_lifestyle_xp = 1500`, `add_martial_lifestyle_xp = 1500`, `add_stewardship_lifestyle_xp = 1500`, `add_intrigue_lifestyle_xp = 1500`, `add_learning_lifestyle_xp = 1500` |
| Traits | `add_trait = <trait_id>` |
| Gold | `add_gold = 10000` |
| Legitimacy | `add_legitimacy = 100` |
| Dynasty renown | `dynasty = { add_dynasty_prestige = 15000 }` — must use dynasty scope |
| Apply modifier | `add_character_modifier = modifier_name` — no duration = permanent |

## Common trait IDs

| Display name | ID |
|---|---|
| Beautiful | `beauty_good_3` |
| Herculean | `physique_good_3` |
| Genius | `intellect_good_3` |
| Pure-Blooded | `pure_blooded` |
| Fecund | `fecund` |

## Modifiers (`common/modifiers/`)

```pdxscript
my_modifier = {
    domain_limit = 5
    knight_limit = 5
    vassal_limit = 50
}
```

Available character modifier fields: `domain_limit`, `knight_limit`, `vassal_limit`.
There is **no `duchy_limit` modifier field** — duchy limits require a scripted trigger override (see below).

## Duchy limit override (`common/scripted_triggers/00_title_triggers.txt`)

CK3 has no character-scoped duchy limit modifier. To change the threshold, override `has_too_many_held_duchies_trigger` in `common/scripted_triggers/00_title_triggers.txt`:

```pdxscript
has_too_many_held_duchies_trigger = {
    highest_held_title_tier >= tier_kingdom
    any_held_title = {
        count >= 8    # vanilla default is 3; this raises it by 5
        title_counts_towards_too_many_duchies_trigger = yes
    }
}
```

**Important:** This is a full file override — the entire vanilla `00_title_triggers.txt` must be copied and only this trigger modified. The override applies globally to all characters including AI. If Paradox updates the vanilla file, the mod copy will drift and need manual updating.

## Localization (`localization/english/<prefix>_l_english.yml`)

```yaml
l_english:
 my_decision:0 "Decision Display Name"
 my_decision_desc:0 "Description shown in the decision panel."
 my_modifier:0 "Modifier Display Name"
 my_modifier_desc:0 "Short description shown on hover."
```

- File encoding: UTF-8 with BOM ideally; works without BOM in practice
- The decision name in the UI comes from the key matching the decision ID (e.g. `my_decision:0`)
- Modifier tooltip uses `<modifier_name>_desc:0`
- Rich text tags: `#bold text#!`, `[img=icon_trait_beauty_good_3]`, `[icon_gold]`

## Scoping into spouse

```pdxscript
if = {
    limit = { exists = spouse }
    spouse = {
        # effects applied to spouse
    }
}
```

## Achievement compatibility

Mods do **not** disable achievements as of CK3 patch 1.9+, as long as:
- No debug mode (`-debug_mode` launch flag)
- No console commands used in effects

A mod that only uses normal scripted effects, decisions, modifiers, and trigger overrides is achievement-compatible.

## Debugging

- **Error log:** `~/Documents/Paradox Interactive/Crusader Kings III/logs/error.log` — check here first when something isn't working
- In debug mode, all decisions are forced visible regardless of `is_shown` — expected behavior

## Looking up vanilla effect/trigger names

If unsure whether an effect or trigger exists, check game files at:
`~/Library/Application Support/Steam/steamapps/common/Crusader Kings III/game/`

Key subdirectories:
- `common/decisions/` — vanilla decision examples
- `common/character_modifiers/` — valid modifier fields
- `common/scripted_triggers/` — vanilla triggers to reference or override
- `localization/english/` — vanilla localization key patterns
