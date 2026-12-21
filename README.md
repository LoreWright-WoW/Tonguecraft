# TongueCraft

> **Status: Active Development & Testing (v2.4.18)**  
> TongueCraft is actively being developed and expanded with regular updates—including new racial phrases, refined translations, and ongoing polish based on real in-game testing and community feedback. If you run into a bug or want to suggest a better phrase for a race, please drop a note on the [GitHub Issue Tracker](https://github.com/LoreWright-WoW/Tonguecraft/issues) or in the comments below!

**TongueCraft** is a modular, 100% in-game World of Warcraft roleplay (RP) dialect translator. It transforms your everyday English chat into lore-accurate racial speech natively as you press **Enter**—or lets you preview and send lines manually from a clean Arcane Gold window paired with a detachable RP Emotes drawer.

Built in pure Lua with zero external tools, zero lag, and zero API keys required.

[![TongueCraft Demo Video](https://img.youtube.com/vi/cwasK8fBG_I/maxresdefault.jpg)](https://www.youtube.com/watch?v=cwasK8fBG_I)

***

## Key Features

-   **Live Auto-Translate & Manual Preview:** Speak naturally in WoW's normal chat box and let TongueCraft convert your message automatically when you press Enter, or switch to **Manual Window Only** mode to preview, copy, or send lines one click at a time.
-   **Categorized RP Emotes Drawer:** Pop-out emote window (*Greetings*, *Social & Tavern*, *Combat & Action*, *Reactions*) that can stay open independently, move freely, resize with dynamically scaled buttons and fonts, and adjust background opacity (**30%–100%**) in Options.
-   **Movable, Lockable & Toggleable Chat Buttons:** Includes a compact chat-attached quick bar (`TC`, `Auto: ON/OFF`, and `Emotes`) near your chat frame that moves together, saves position per character, and can be locked or hidden anytime.
-   **Multi-Page Blizzard Options Tree:** Organized under **Esc > Options > AddOns > TongueCraft** with dedicated sub-pages for *Identity*, *Dialect & Suffix*, *Channels*, *Dictionary*, and *Profiles & UI*.
-   **Modular Core + 27 Race Packs:** A lightweight core engine (`Tonguecraft`) paired with 27 standalone race dialect packs (`Tonguecraft_<Race>`), regularly expanded with new racial wording and phrases. Enable only the races you play directly from WoW's AddOns menu.
-   **Auto-Detect Race & Class (with Manual Overrides):** Automatically matches your character's race and class on login via `UnitRace` / `UnitClass`, with manual `<` / `>` selectors in the **Identity** options page if you want to RP a different identity.
-   **Optional Class RP Flavor:** Blends subtle class-specific terminology for all 13 WoW classes (e.g., Paladin Light phrasing, Warlock Fel terms, Druid Nature terms, Shaman Elements) on top of your racial dialect.
-   **Adjustable Accent Intensity:**
  -   **LIGHT:** Multi-word phrases only for subtle, effortless readability.
  -   **MEDIUM (Default):** Balanced mix of phrases, everyday word swaps, and phonetic rules.
  -   **HEAVY:** Full race dictionary and phonetic patterns.
-   **Smart RP Flavor Endings & Custom Suffixes:** Optional race-specific sign-offs (e.g., _", mon"_, _"! For the Horde!"_, _", lad!"_) with configurable trigger frequency (**25% / 50% / 100%**) and **Auto / None / Custom** suffix modes. Automatically skips questions, short replies, and already-punctuated lines.
-   **Token-Locking Engine:** Locks translated phrases before single-word swaps run, preventing awkward double-translations or word mixing.
-   **Per-Channel Filters:** Independently toggle auto-translation for **Say**, **Yell**, **Party**, **Raid / Instance**, **Guild / Officer**, **Whispers**, **Emote (`/e`)**, and **Public Channels** (`/1` General, `/2` Trade — off by default). Battle.net DMs always stay plain English.
-   **Chat Safety Built In:**
  -   **Hyperlink Protection:** Item, spell, and quest links are safely preserved and never break.
  -   **OOC Bypass:** Messages starting with `((`, `[[`, or `(OOC)` pass through untouched in plain English.
-   **Scalable UI & Per-Character Profiles:** Features a draggable, smoothly scalable window (**70%–150%**), crisp edge-textured buttons, `Esc` key support, a draggable **Minimap button**, **Retail Addon Compartment** dropdown support, and independent per-character saved settings (plus alt-profile copying).

***

## Commands & Controls

| Command / Control                                                       | Action                                                                   |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| <code>/tc</code> or <code>/tonguecraft</code>                           | Open or close the TongueCraft translator window                          |
| <code>/tc options</code> or <code>/tc config</code>                     | Open the TongueCraft Options panel                                       |
| <code>/tc toggle</code>                                                 | Toggle Auto-Translate <strong>ON</strong> or <strong>OFF</strong>        |
| <code>/tc emote</code>                                                  | Toggle Auto-Translate for Emote (<code>/e</code>)                       |
| <code>/tc suffix &lt;auto\|none\|text&gt;</code>                          | Set RP ending mode to Auto, None, or a custom suffix                     |
| <code>/tc chatbar</code>                                                | Show or hide the chat-attached quick buttons                             |
| <code>/tc lockbar</code>                                                | Lock or unlock the chat-attached quick buttons in place                  |
| <code>/tc reset</code>                                                  | Reset window/drawer positions, emote opacity, and scale                  |
| <strong>Minimap Left-Click</strong>                                     | Open or close the TongueCraft window                                     |
| <strong>Minimap Right-Click</strong>                                    | Toggle Auto-Translate <strong>ON</strong> or <strong>OFF</strong>        |
| <code>(( text ))</code>, <code>[[ text ]]</code>, or <code>(OOC)</code> | Send an untranslated Out-Of-Character message while Auto-Translate is ON |

***

## Included Race Packs (27)

-   **Horde:** Troll (Darkspear), Orc, Undead (Forsaken), Tauren, Blood Elf, Goblin, Skyborne (Windshaper), Nightborne, Highmountain Tauren, Mag'har Orc, Zandalari Troll, Vulpera
-   **Alliance:** Human, Dwarf, Night Elf, Gnome, Draenei, Worgen, Skyborne (High Order), Void Elf, Lightforged Draenei, Dark Iron Dwarf, Kul Tiran, Mechagnome
-   **Neutral:** Pandaren, Dracthyr, Earthen

***

## Supported World of Warcraft Versions

-   **Retail** (_Midnight_ — 12.1.7 / 12.1.5)
-   **WoW: Forever**
-   **Mists of Pandaria Classic** (5.5.4)
-   **The Burning Crusade Classic Anniversary** (2.5.6)
-   **Classic Era / Hardcore / Season of Discovery** (1.15.9)

***

## Installation

1.  **CurseForge App (Recommended):** Click **Install** to download `Tonguecraft` and all 27 race packs automatically. Enable or disable individual races anytime in WoW's **AddOns** menu.
2.  **Manual Installation:** Extract `Tonguecraft` (Core — required) and any desired `Tonguecraft_<Race>` folders directly into your `World of Warcraft\_version_\Interface\AddOns\` directory and restart WoW.

***

## Feedback, Bugs & Dialect Suggestions

Have a phrase suggestion for a race or ran into a bug? Open a report on the [GitHub Issue Tracker](https://github.com/LoreWright-WoW/Tonguecraft/issues) with your WoW version, active race pack, English input, and suggested translation.

***

_Copyright © 2026 LoreWright. All Rights Reserved._
