# TongueCraft

**Version:** 2.4.20  
**Author:** LoreWright  

> **Status: Active Development & Testing**  
> TongueCraft is actively being developed and expanded with regular updates—including new racial phrases, refined translations, and ongoing polish based on real in-game testing and community feedback. If you run into a bug or want to suggest a better phrase for a race, please open an issue on the [GitHub Issue Tracker](https://github.com/LoreWright-WoW/Tonguecraft/issues)!

**TongueCraft** is a modular World of Warcraft roleplay (RP) dialect translator addon. Type naturally in English and let TongueCraft translate your chat in real time into lore-accurate racial speech across **all 27 playable races**—complete with auto-detection, customizable accent intensity, class flavor, and an independent RP Emotes drawer.

---

## Features

* **Modular 28-Pack Design:** Install the required **Tonguecraft (Core)** addon plus any combination of the **27 standalone race packs** (`Tonguecraft_<Race>`).
* **Auto-Detect Race & Class:** Automatically detects your character's race and class on login (with manual override controls) and optionally blends subtle **Class RP Flavor** (Paladin Light, Warlock Fel, Druid wilds, etc.).
* **Token-Locking Translation Engine:**
  * Three accent intensity levels: **`LIGHT`** (phrases only), **`MEDIUM`** (balanced), and **`HEAVY`** (full dialect).
  * Smart RP flavor suffixes (`Auto`, `None`, or `Custom`) that skip questions, short replies, and punctuated lines.
  * Automatically protects **WoW item/spell/quest hyperlinks** and **Out-Of-Character (OOC)** messages starting with `((`, `[[`, or `(OOC)`.
* **Custom Translator Window (`/tc`):**
  * Live 3D character portrait, English input with `0 / 255` counter, live read-only RP preview, and quick-send buttons (`Say`, `Party`, `Raid`, `Guild`, `Yell`, `General`).
  * One-click scene presets (**Tavern**, **Group**, **Manual**) and utility controls (**Send Raw**, **Copy**, **Clear**).
* **Independent RP Emotes Drawer:** Categorized emote window (*Greetings*, *Social & Tavern*, *Combat & Action*, *Reactions*) that is movable, resizable, supports custom opacity (`30%`–`100%`), and can stay open even when the main window is closed.
* **Chat Quick Bar & Minimap Integration:** Includes a movable, lockable chat-attached bar (**TC**, **Auto**, **Emotes**), a draggable minimap button, and native **Retail Addon Compartment** support.
* **Multi-Page Blizzard Options:** Full settings tree under **Esc > Options > AddOns > TongueCraft** (*Identity*, *Dialect & Suffix*, *Channels*, *Dictionary*, and *Profiles & UI*) with per-character profiles, whisper allowlists, and alt profile copying.

---

## Supported Races (27 Packs)

| Horde | Alliance | Neutral |
| :--- | :--- | :--- |
| Blood Elf | Dark Iron Dwarf | Dracthyr |
| Goblin | Draenei | Earthen |
| Highmountain Tauren | Dwarf | Pandaren |
| Mag'har Orc | Gnome | |
| Nightborne | Human | |
| Orc | Kul Tiran | |
| Skyborne (Windshaper) | Lightforged Draenei | |
| Tauren | Mechagnome | |
| Troll (Darkspear) | Night Elf | |
| Undead (Forsaken) | Skyborne (High Order) | |
| Vulpera | Void Elf | |
| Zandalari Troll | Worgen | |

---

## Supported WoW Versions

* **Retail** (*Midnight* — `12.1.7` / `12.1.5`)
* **WoW: Forever** (`1.16.x`)
* **Mists of Pandaria Classic** (`5.5.4`)
* **The Burning Crusade Classic Anniversary** (`2.5.6`)
* **Classic Era / Hardcore / Season of Discovery** (`1.15.9`)

---

## Installation & Updating

### Via CurseForge App (Recommended)
Search for **TongueCraft** in the CurseForge App and click **Install** or **Update**.

### Manual Installation (GitHub Releases)
1. Download **`Tonguecraft-v2.4.20.zip`** from the [Latest Release](https://github.com/LoreWright-WoW/Tonguecraft/releases/latest).
2. Extract **`Tonguecraft`** (Required Core) and any **`Tonguecraft_<Race>`** folders you want directly into your World of Warcraft `Interface\AddOns\` directory (overwrite existing files when updating).
3. Restart World of Warcraft or type `/reload`.

---

## Slash Commands

| Command | Action |
| :--- | :--- |
| `/tc` or `/tonguecraft` | Open or close the TongueCraft translator window |
| `/tc toggle` | Quickly toggle Auto-Translate ON / OFF |
| `/tc options` | Open the Blizzard **Options > AddOns > TongueCraft** panel |
| `/tc suffix` | Cycle RP flavor suffix mode (`Auto` / `None` / `Custom`) |
| `/tc reset` | Reset window positions, scale, and drawer settings to defaults |

---

## What's New in v2.4.20

* **Full 27-Race Dialect & Lore Overhaul:** Audited all 27 race packs to fix grammar/pronoun collisions, mid-sentence capitalization glitches, WoW class/gameplay term conflicts (`lock`, `fire`, `light`, `death`, `skull`, `fury`, `hot`, `kick`, `party`), and overly broad phonetic regex patterns.
* **Lore & Voice Refinements:** Polished race-specific phrasing across Blood Elf, Mechagnome, Nightborne, Draenei, Lightforged Draenei, Worgen, Kul Tiran, Troll, Zandalari Troll, Orc, Mag'har Orc, Tauren, Pandaren, Undead, Void Elf, Vulpera, and more.
