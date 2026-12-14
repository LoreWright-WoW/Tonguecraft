# Tonguecraft V2

**Author:** LoreWright  
**Version:** 2.1.1
**Status:** Active Testing  

Tonguecraft is a modular World of Warcraft roleplay (RP) dialect translator. It converts standard English chat into lore-accurate racial dialects natively in-game, supporting both automatic chat translation and manual previewing.

---

## Features

- **Modular Architecture:** Lightweight core engine (`Tonguecraft`) paired with 27 optional, standalone race dialect packs (`Tonguecraft_<Race>`). Install only the races needed.
- **Auto-Detection & Overrides:** Automatically detects the active character's race and class via `UnitRace` / `UnitClass`, with manual override controls in the Options tab.
- **Class RP Flavor:** Optional subtle vocabulary blending for all 13 WoW classes (e.g., Paladin Light terminology, Warlock Fel terms, Druid Nature phrasing).
- **Adjustable Accent Intensity:** Switch between `LIGHT` (phrases only), `MEDIUM` (balanced readability), and `HEAVY` (full dictionary and phonetic rules).
- **Per-Channel Filters:** Independently toggle automatic translation for Say, Yell, Party, Raid/Instance, Guild/Officer, Whispers, and Public channels (`/1` General, `/2` Trade).
- **Chat Safety:** Preserves WoW item/spell/quest hyperlinks and automatically bypasses Out-Of-Character (OOC) messages starting with `((`, `[[`, or `(OOC)`.
- **Per-Character Profiles:** Settings are saved per character via `SavedVariablesPerCharacter`.
- **Draggable Minimap Button:** Quick access to the translator window and one-click auto-translate toggling.

---

## Supported WoW Versions

- **Retail** (*Midnight* — `12.1.7` / `12.1.5`)
- **WoW: Forever** (`1.16.x`)
- **Mists of Pandaria Classic** (`5.5.4`)
- **The Burning Crusade Classic Anniversary** (`2.5.6`)
- **Classic Era / Hardcore / Season of Discovery** (`1.15.9`)

---

## Installation

1. Download the latest release from the **Releases** page (or download the `AddOns/` folder from this repository).
2. Copy **`Tonguecraft`** (Core — required) into the WoW `Interface\AddOns\` directory.
3. Copy any desired **`Tonguecraft_<Race>`** dialect pack folders alongside it in `Interface\AddOns\`.
4. Launch (or restart) World of Warcraft and ensure **Tonguecraft V2.1 (Core)** and the desired race packs are enabled in the **AddOns** menu.

Expected folder structure:

    Interface/
    └── AddOns/
        ├── Tonguecraft/
        │   ├── Tonguecraft.toc
        │   └── Tonguecraft.lua
        ├── Tonguecraft_Troll/
        │   ├── Tonguecraft_Troll.toc
        │   └── Dialect.lua
        └── ...

---

## Usage & Slash Commands

| Command / Control | Action |
| :--- | :--- |
| `/tc` or `/tonguecraft` | Open or close the Tonguecraft window (Translator tab) |
| `/tc options` or `/tc config` | Open directly to the Options tab |
| `/tc reset` | Reset Window Scale and Center Position |
| `/tc toggle` | Toggle Auto-Translate ON / OFF |
| **Minimap Left-Click** | Open or close the Tonguecraft window |
| **Minimap Right-Click** | Toggle Auto-Translate ON / OFF |
| **Start message with `((` or `[[`** | Send an untranslated OOC message while Auto-Translate is ON |

---

## Available Race Packs (27)

- **Horde:** Troll (Darkspear), Orc, Undead (Forsaken), Tauren, Blood Elf, Goblin, Skyborne (Windshaper), Nightborne, Highmountain Tauren, Mag'har Orc, Zandalari Troll, Vulpera
- **Alliance:** Human, Dwarf, Night Elf, Gnome, Draenei, Worgen, Skyborne (High Order), Void Elf, Lightforged Draenei, Dark Iron Dwarf, Kul Tiran, Mechagnome
- **Neutral:** Pandaren, Dracthyr, Earthen

---

## Contributing

Bug reports, dialect suggestions, and Pull Requests are welcome.

- **Dialect Feedback:** Open a GitHub Issue with the race name, the English input, the current translation, and the suggested improvement.
- **Code Contributions:** Fork the repository, make targeted changes, and submit a Pull Request for review. By submitting a Pull Request, contributors agree that accepted changes become part of this project under the same copyright terms.

---

## License & Rights

**Copyright © 2026 LoreWright. All Rights Reserved.**

- You may download, install, and use this addon for personal gameplay in World of Warcraft.
- You may fork this repository solely for the purpose of submitting Pull Requests or testing local changes.
- **No Redistribution or Commercial Use:** You may not copy, re-upload, redistribute, bundle into addon packs, or sell any part of this codebase or its dialect dictionaries without explicit written permission from the author.
