# RGX-Framework Wiki — Remaining Work

**Date:** July 4, 2026

## Done (19 pages)

Home, _Sidebar, Architecture, Quick-Start, API-Reference, Fonts, Dropdowns, Colors, ColorPicker (**rewritten July 2026** — the previous version documented a wrong `Show(r,g,b,a,cb)` signature; real API is `Show({r,g,b}, cb)`), UI-Controls (**slider/toggle/label sections corrected July 2026** — previous versions documented invented `value`/`format`/`font` opts), Textures, Theming, Minimap, Sound, **Declarative-API**, **Tooltip**, **Auras**, **RGX-MCP**, **Testing** (new July 2026).

## Remaining pages

### 1. DataBroker.md

Needs:
- `NewDataObject(name, attrs)` — full attrs table (type, icon, label, OnClick, OnEnter, OnLeave, tooltipName, tooltipText)
- Live proxy metatable behavior (reads/writes go through `__index`/`__newindex` to the real data object)
- `OnNewDataObject(callback)` / `OnAttributeChanged(callback)`
- LDB bridge — how it registers with LibDataBroker-1.1 if present

### 2. Troubleshooting.md

Needs: debug mode, timer budget warnings (`slowSeconds=0.050`, rate-limited diagnostics), `ADDON_ACTION_BLOCKED` monitoring, font fallbacks, dropdown combat taint, cache invalidation, SavedVars migration failures, common integration errors.

### 3. Migration.md

Needs:
- **From Ace3**: `RGXAddon` replaces the AceAddon+AceDB+AceConfig assembly; AceEvent→`RGX:RegisterEvent`, AceTimer→`RGX:After/Every`, AceHook→`RGX:Hook`. Source the parity map from [`docs/ACE3-ANALYSIS.md`](https://github.com/DonnieDice/RGX-Framework/blob/main/docs/ACE3-ANALYSIS.md)
- **From LibSharedMedia**: `Textures:ImportLSM()` auto-import, font LSM compat
- **From manual font management**: `SetFont()`→`RGX:Font()`
- **From PB2/BLU context menus**: dual-schema item normalization

### Dropped

- **Dormant-Modules.md — obsolete, do not write.** All modules are active since v2.0.0–v2.1.0; the sidebar link was removed July 2026.

## Verification debt

API-Reference.md (776 lines) and the remainder of UI-Controls.md predate the source-verification discipline. Both ColorPicker.md and UI-Controls.md were found documenting **invented signatures** — assume other pages from that era may too, and verify every signature against current source before trusting or extending them.

## Standing rule

Wiki pages update in the same cycle as the code they document (same rule as repo docs). When a module ships or changes, its wiki page changes with it.
