# Claude DND Campaign Manager

A Claude Code skill and template system for running professional, organized TTRPG campaigns — from first session to final climax.

Built from real campaign experience running **SW5e (Star Wars 5e)**, designed to work with any TTRPG system.

---

## What It Does

The `/campaign` skill gives Claude Code full DM assistant capabilities:

| Command | What it does |
|---|---|
| `/campaign init` | Scaffold a new campaign with full directory structure |
| `/campaign new-session` | Generate a complete session prep document with scenes, encounters, and dialogue |
| `/campaign post-session` | Turn rough notes or transcripts into organized DM notes |
| `/campaign add-pc` | Create or update a player character sheet |
| `/campaign add-npc` | Create or update an NPC profile |
| `/campaign add-location` | Create or update a location entry |
| `/campaign verify-lore` | Verify story elements against published canon |
| `/campaign sync-foundry` | Generate Foundry VTT JSON for characters, scenes, or journals |
| `/campaign knowledge` | Update the master knowledge repository |
| `/campaign synopsis` | Draft or update the campaign synopsis |

---

## Features

- **Canon verification** — Cross-checks against setting wikis (Star Wars, Forgotten Realms, etc.) before writing. Flags conflicts. Tags intentional non-canon inclusions.
- **Time-budgeted sessions** — Every session prep includes a pacing guide. Sessions are built for 1–2 hour play.
- **Multi-campaign series support** — Tracks plot threads, legacy characters, and unresolved hooks across multiple campaigns.
- **DM / Player separation** — Clearly separates secret DM information from player-facing content throughout all documents.
- **Foundry VTT integration** — Generates importable JSON for characters, scenes, NPCs, and journals.
- **Master knowledge repository** — Single YAML file that stores the full canon timeline, campaign history, characters, locations, factions, and secrets.

---

## Quick Start

### 1. Install the skill

```bash
cp .claude/commands/campaign.md ~/.claude/commands/campaign.md
```

### 2. Open Claude Code in your campaigns folder

```bash
cd ~/your-campaigns-folder
claude
```

### 3. Start a new campaign

```
/campaign init
```

---

## Directory Structure Generated

```
Your Campaign/
├── README.md
├── Campaign_Synopsis.md
├── master_knowledge_repository.yaml
├── player_characters/
├── npcs/
├── locations/
├── plot/                    ← Session prep files live here
├── dm_notes/                ← Post-session notes live here
├── rules_reference/
├── sessions/                ← Raw transcripts/recordings
├── conversations/           ← Claude planning logs
└── foundry_vtt/
    ├── actors/
    │   ├── player_characters/
    │   ├── npcs/
    │   └── enemies/
    ├── scenes/
    ├── journal/
    └── templates/
```

---

## Template Library

All templates are in the `templates/` directory:

```
templates/
├── campaign/
│   ├── README_template.md
│   └── Campaign_Synopsis_template.md
├── characters/
│   ├── player_character_template.md
│   └── npc_template.md
├── locations/
│   └── location_template.md
├── sessions/
│   ├── plot_template.md         ← Full session prep
│   └── dm_notes_template.md     ← Post-session notes
└── knowledge/
    └── master_knowledge_repository_template.yaml
```

---

## Supported Systems

- **SW5e** (Star Wars 5e) — full canon verification via [Wookieepedia](https://starwars.fandom.com/)
- **D&D 5e** — full support
- **Pathfinder 2e** — full support
- **Any TTRPG** — generic templates work for any system

---

## Multi-Campaign Series

Designed for long-form storytelling across multiple campaigns. The master knowledge repository tracks:
- Plot threads and their resolution targets
- NPC status across campaigns
- Canon timeline with campaign annotations
- DM secrets with planned reveal timelines
- Non-canon inclusions with `[NON-CANON: INTENTIONAL]` tags

---

## Documentation

- [Getting Started](docs/getting_started.md)

---

## Built With

- [Claude Code](https://claude.ai/code) — AI coding and campaign assistant
- [SW5e](https://sw5e.com/) — Star Wars 5th Edition TTRPG system
- [Foundry VTT](https://foundryvtt.com/) — Virtual tabletop integration
- [Higgsfield / Sora](https://higgsfield.ai/) — AI visual generation for campaign art

---

## License

MIT — use freely, adapt for your table.
