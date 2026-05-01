# RGX-Framework

**A modern WoW addon framework — one dependency, everything included.**

RGX-Framework is a single `RequiredDeps` entry that provides events, timers, hooks, combat queueing, slash commands, fonts, colors, textures, dropdowns, UI controls, a theming system, minimap buttons, sound playback, DataBroker support, and more. No embedding. No version conflicts. No library chains.

> **Related:** [CurseForge](https://www.curseforge.com/wow/addons/rgx-framework) · [GitHub](https://github.com/DonnieDice/RGX-Framework) · [Issues](https://github.com/DonnieDice/RGX-Framework/issues)

---

## Why RGX?

| Problem | Ace3 / Legacy | RGX |
|---|---|---|
| Dependency model | Embed 8+ libraries per addon | One `RequiredDeps` entry |
| Version conflicts | LibStub arbitration at runtime | Single shared instance |
| Font management | LibSharedMedia + per-addon glue | Native registry, grouped dropdowns, style objects |
| Option controls | AceGUI widgets + AceConfig tables | Direct widget factories, options panel builder |
| Boilerplate | ~100 lines of setup per addon | `assert(_G.RGXFramework)` and go |

---

## Module Overview

| Module | Global | Getter | Status |
|---|---|---|---|
| Core | `RGXFramework` | — | Active |
| Events | (on Core) | — | Active |
| Timers | (on Core) | — | Active |
| Hooks | (on Core) | — | Active |
| Combat Queue | (on Core) | — | Active |
| Slash Commands | (on Core) | — | Active |
| Fonts | `RGXFonts` | `RGX:GetFonts()` | Active |
| Colors | `RGXColors` | `RGX:GetColors()` | Active |
| ColorPicker | `RGXColorPicker` | `RGX:GetColorPicker()` | Active |
| Textures | `RGXTextures` | `RGX:GetTextures()` | Active |
| Dropdowns | `RGXDropdowns` | `RGX:GetDropdowns()` | Active |
| Design | `RGXDesign` | `RGX:GetDesign()` | Active |
| UI | `RGXUI` | `RGX:GetUI()` | Active |
| Minimap | `RGXMinimap` | `RGX:GetMinimap()` | Active |
| Sound | `RGXSound` | `RGX:GetSound()` | Active |
| DataBroker | `RGXDataBroker` | `RGX:GetDataBroker()` | Active |
| PetBattles | `RGXPetBattles` | `RGX:GetPetBattles()` | Dormant † |
| SharedMedia | `RGXSharedMedia` | `RGX:GetSharedMedia()` | Dormant † |
| Combat | `RGXCombat` | `RGX:GetCombat()` | Dormant † |
| Reputation | `RGXReputation` | `RGX:GetReputation()` | Dormant † |

† Dormant modules are in-tree but not loaded by the XML loader since v1.5.18. Their `Get*()` accessors return `nil`. Re-enabling is a one-line XML change per module. See [[Dormant Modules]].

---

## Quick Start

```lua
-- MyAddon.toc
## Interface: 120005
## Title: MyAddon
## RequiredDeps: RGX-Framework
## SavedVariables: MyAddonDB

MyAddon.lua
```

```lua
-- MyAddon.lua
local RGX = assert(_G.RGXFramework, "MyAddon: RGX-Framework not loaded")

RGX:OnReady(function()
    local Fonts = RGX:GetFonts()
    local path = Fonts:GetPath("Inter-Regular")
    myText:SetFont(path, 14, "OUTLINE")
end)
```

See [[Quick Start]] for the complete guide.

---

## Wiki Pages

### Core Systems

- [[Architecture]] — Load order, module registration, `...` varargs pattern, lifecycle, initialization, module interdependency graph
- [[API Reference]] — Complete public API for every module with signatures, parameters, return values, and examples
- [[Quick Start]] — Absolute minimum integration code, TOC setup, complete example addon

### Module Deep-Dives

- [[Fonts]] — Registry, 44 fonts, blocklist, style objects, apply helpers, dropdown schemas, UI controls, flag helpers, selectors, preview, file layout
- [[Dropdowns]] — `CreateNestedDropdown`, item schema, `CopyItem`/`NormalizeItems`, auto-width, inline buttons, dual-schema design
- [[Colors]] — Full color API, class/quality/power colors, palette, math functions, color picker widget, color wrapping
- [[UI Controls]] — Every widget factory, options panel builder, tab system, scroll container, layout, reset controls
- [[Textures]] — Statusbar registry, dropdown integration, LibSharedMedia import, apply helpers
- [[Theming]] — Design palette, color usage, font conventions, backdrop templates, consistent UI patterns
- [[Minimap]] — `CreateMinimapButton`, angle-based positioning, visibility toggle, DataBroker integration
- [[Sound]] — Register, Play, variant playback, mute system, pack scanning, persistence, welcome sounds
- [[DataBroker]] — `NewDataObject`, live proxy tables, optional LDB bridge

### Dormant Modules

- [[Dormant Modules]] — Combat events, reputation/renown tracking, pet battle callbacks, SharedMedia scanning — full API, re-enabling instructions

### Guides

- [[Migration]] — From Ace3, LibSharedMedia, manual font management, PB2 media system, BLU
- [[Troubleshooting]] — Common issues and fixes, debug mode, diagnostic steps

---

## Font Coverage

| Category | Count | Selectable |
|---|---|---|
| Bundled (available) | 26 | Yes |
| Bundled (blocked — corrupted assets) | 10 | No |
| WoW default fonts | 8 | Yes |
| **Total** | **~44** | **~34** |

Blocked fonts: Audiowide, Cinzel, Merriweather (2), Montserrat (2), Orbitron, Oswald, Playfair Display (2). See [[Fonts#Blocklist]].

---

## Compatibility

- **Retail (11.x)** — Interface `120005`, primary target
- **Classic Era / Cataclysm** — Not tested; most APIs are standard but dropdown templates differ
- **WoW 11.0+** — Uses `MenuModifier`/`Menu`/`MenuUtility` for dropdowns where available

---

## Version

Current: **v1.6.0** · Interface: **120005** · See [Changelog](https://github.com/DonnieDice/RGX-Framework/blob/main/docs/CHANGES.md)
