# Getting Started

## Installation

### 1. Install the skill globally

Copy the skill file to your Claude Code global commands directory:

```bash
cp .claude/commands/campaign.md ~/.claude/commands/campaign.md
```

You can now invoke `/campaign` in any Claude Code session.

### 2. Copy templates to your campaigns folder

Copy the `templates/` directory to wherever you keep your campaign files. You can reference them manually or let the `/campaign init` command build from them automatically.

---

## Invoking the Skill

In any Claude Code session, type:

```
/campaign
```

This opens the command menu. You can also pass commands directly:

```
/campaign init
/campaign new-session
/campaign add-npc Kanan Jarrus
/campaign verify-lore "Darth Maul dies on Tatooine in 2 BBY"
/campaign post-session
```

---

## Starting a New Campaign

1. Navigate to your campaigns folder in the terminal or open it in VS Code
2. Run `/campaign init`
3. Answer the prompts:
   - Campaign name
   - TTRPG system
   - Setting/era
   - Campaign number (standalone or part of a series)
   - Session format
4. Claude will scaffold the full directory structure and generate:
   - `README.md`
   - `Campaign_Synopsis.md` (blank template)
   - `master_knowledge_repository.yaml` (pre-populated with your system's canon timeline)
   - All subdirectory `README.md` files
   - Foundry VTT template JSON files

---

## Recommended Workflow

### Before Session
1. `/campaign new-session` — generate the session prep document
2. Review scenes, adjust timing, add personal notes
3. Verify any canon NPC/event references: `/campaign verify-lore [claim]`

### During Session
- Keep the plot file open for reference
- Take rough notes — bullets are fine

### After Session
1. `/campaign post-session` — paste in your notes or a transcript
2. Claude generates `dm_notes/YYYY-MM-DD_Session_X_DM_Notes.md`
3. Claude updates `master_knowledge_repository.yaml` with new facts

---

## Multi-Campaign Series

When setting up a series:
- Create a shared `master_knowledge_repository.yaml` at the top level
- Each campaign init will ask if it links to prior campaigns
- Provide the previous campaign's repository — Claude will extract legacy threads automatically
- Non-canon inclusions are tagged `[NON-CANON: INTENTIONAL]` and tracked across all campaigns

---

## Lore Verification

The skill checks lore against published canon wikis before writing. For Star Wars:
- Source: https://starwars.fandom.com/
- Flags: `[CANON CONFIRMED]`, `[CANON CONFLICT]`, `[LEGENDS ONLY]`, `[NON-CANON: INTENTIONAL]`

For D&D Forgotten Realms:
- Source: https://forgottenrealms.fandom.com/

You can add custom canon sources for homebrew settings.

---

## Supported Systems

| System | Notes |
|---|---|
| SW5e (Star Wars 5e) | Full support — lore verification via starwars.fandom.com |
| D&D 5e | Full support |
| Pathfinder 2e | Full support |
| Any TTRPG | Generic templates work for any system |
