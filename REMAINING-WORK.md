# RGX-Framework Wiki — Remaining Work

**Date:** May 1, 2026

## Completed Pages (12/16)

| Page | Status |
|---|---|
| Home.md | Done |
| _Sidebar.md | Done |
| Architecture.md | Done |
| Quick-Start.md | Done |
| API-Reference.md | Done |
| Fonts.md | Done |
| Dropdowns.md | Done |
| Colors.md | Done |
| ColorPicker.md | Done |
| UI-Controls.md | Done |
| Textures.md | Done |
| Theming.md | Done |
| Minimap.md | Done |
| Sound.md | Done |

## Remaining Pages (4 + push)

### 1. DataBroker.md

Needs:
- `NewDataObject(name, attrs)` — full attrs table (type, icon, label, OnClick, OnEnter, OnLeave, tooltipName, tooltipText)
- Live proxy metatable behavior (reads/writes go through `__index`/`__newindex` to the real data object)
- `OnNewDataObject(callback)` — fired when any data object is created, receives `(name, dataObject)`
- `OnAttributeChanged(callback)` — fired on any attribute write, receives `(name, key, value, dataObject)`
- LDB bridge — how it registers with LibDataBroker-1.1 if present
- Attribute change detection mechanism

### 2. Dormant-Modules.md

Needs full API for all 4 dormant modules:
- **Combat**: `OnEnter/OnLeave/OnKill/OnPlayerDied/OnPlayerDamaged/OnPlayerHealed/OnCrit/OnComboPoints`, `IsInCombat()`, `GetDuration()`
- **Reputation**: `OnRankUp/OnGain/OnRenownUp`, `GetAll()/Get()/GetByName()/IsMaxed()`, `Ranks` table (1=Hated through 8=Exalted)
- **PetBattles**: `OnLevelUp/OnCapture/OnBattleStart/OnBattleEnd/OnPetChanged`, level-up cooldown (1.0s), self-initialization quirk
- **SharedMedia**: `Register/RegisterPack/RegisterSoundPack/Fetch/Find/List/ListPacks/Scan/QueueScan`, media types (sound/statusbar/font)
- **Re-enabling instructions**: add `<Script>` line to XML, `TryInit` auto-calls `Init()`

### 3. Troubleshooting.md

Needs:
- Debug mode (`/rgx debug`) — what it traces, when to toggle
- Timer budget warnings — `slowSeconds=0.050` threshold, rate-limited diagnostics (once per 2s)
- `ADDON_ACTION_BLOCKED` handler — events.lua monitors this, catches taint
- Font not found — `Apply()` falls back to default, prints warning
- Unavailable fonts still appearing in `List()` (expected — use `ListAvailable()`)
- Dropdown combat taint — use `Safe*` wrappers
- Module nil checks — dormant modules return nil from `Get*()`
- Cache invalidation — grouped/available caches invalidate on `Register()`
- SavedVars migration failures — version mismatch behavior
- Common integration errors (missing dependency, OnReady not used, etc.)

### 4. Migration.md

Needs:
- **From Ace3**: AceConfig→`UI:CreateOptionsPanel`, AceDB→`RGX:DB`, AceEvent→`RGX:RegisterEvent`, AceTimer→`RGX:After/Every`, AceHook→`RGX:Hook`
- **From LibSharedMedia**: `Textures:ImportLSM()` auto-import, font LSM compat
- **From manual font management**: `SetFont()`→`Fonts:Apply()`, hardcoded paths→`Fonts:Register()`
- **From PB2/BLU context menus**: dual-schema item normalization (`func→onClick`, `menuList→children`, `arg1→value`)

### 5. Git Push

- `git add . && git commit -m "Add 14 wiki pages" && git push` to wiki remote
