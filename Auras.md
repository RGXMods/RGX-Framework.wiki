# Auras - `RGXAuras`


`RGXAuras` is the framework's accessible-only aura boundary. It checks
Blizzard's aura-specific and generic access predicates before querying,
indexing, iterating, comparing, caching, formatting, or forwarding aura data.
Restricted or unverifiable values fail closed and never reach consumer
callbacks. `pcall` still isolates ordinary API/callback errors; it does not
prevent taint and is not used as authorization.

The accessible-only boundary was introduced in `v2.7.0`. Previous release `v2.6.2` had best-effort arbitrary-unit behavior.

```lua
local Auras = RGX:GetAuras()
```

## Queries

```lua
-- RequiresNonSecretAura player lookup. A restricted match returns no result.
if Auras:HasPlayerAura(33264) then ... end
local data = Auras:GetPlayerAura(160599)

-- Any-unit lookup returns only predicate-approved AuraData.
if Auras:HasAura(spellId, "target") then ... end
local data = Auras:GetAura(spellId, "target")

-- Return false to stop early. A restricted entry stops before the callback.
local delivered = Auras:IterateAuras("target", "HARMFUL", function(aura)
    print(aura.name, aura.spellId)
end)
```

`Get*` returns `nil`, `Has*` returns `false`, and `IterateAuras` returns the
number of accessible snapshots delivered before the first denied or
unverifiable entry. A zero count can mean no aura or a fail-closed restriction;
the API intentionally does not reveal which.

## Readiness Queries

The framework owns the readiness boundary shared by dependent addons:

```lua
local state = Auras:CastReadiness(shieldSpellId, weakenedSoulSpellId)
if state == "ready" then
    -- The cooldown is idle and the blocking aura is provably absent.
end
```

`CooldownState` returns `"idle"`, `"active"`, or `"unknown"`. It prefers the
modern cooldown table, supports legacy tuples, checks the cooldown secrecy
predicate before querying, and guards the returned fields before comparison.
On-hold cooldowns remain active. Modified-rate cooldowns remain active until
Blizzard reports zero duration rather than assuming an expiry conversion.
Missing APIs, failed predicates, denied fields, and invalid records are unknown.

`AuraState(unit, spellId, filter)` returns `"present"`, `"absent"`, or
`"unknown"`. It scans the requested filter, or both `HELPFUL` and `HARMFUL`
when omitted. A matching accessible spell ID proves presence. Only reaching
the accessible end of every requested filter proves absence. A restricted
entry, inaccessible spell ID, missing API, or failed query returns unknown.
It does not infer absence from `GetAura` returning nil: a
`RequiresNonSecretAura` lookup can hide a restricted match.

`CastReadiness` returns `"unknown"` if either query is unknown, `"blocked"`
for an active cooldown or present blocking aura, and `"ready"` only when both
conditions are proven. Omit the blocking aura argument for cooldown-only rules.
This is not a complete castability check: range, resources, charges, and other
spell requirements are outside this query; a reported cooldown includes any
global cooldown reported by Blizzard.

## Watching

```lua
Auras:WatchUnit("target")            -- idempotent; player is watched by default
Auras:UnwatchUnit("target")

local stop = Auras:OnApplied(function(unit, aura) ... end)
Auras:OnRemoved(function(unit, auraInstanceID) ... end)
Auras:OnUpdated(function(unit, aura) ... end)
stop()

local aura = Auras:GetAuraByInstanceID("player", instanceID)
```

The watcher validates a complete incremental delta, commits the whole cache
transaction, and only then dispatches callbacks. Callback batches are
non-reentrant: if a callback causes a newer accessible or restricted event, the
cache generation advances and stale callbacks from the older batch stop. If the
event, a child container, an instance ID, or AuraData is denied, the watched
cache is emptied and marked invalid. No callback fires and no synthetic removal
is emitted. The next accessible event rebuilds a snapshot silently; transitions
missed while restricted are not replayed.

Callback `unit`, `auraData`, and instance-ID arguments are predicate-approved
and may be used normally. Callback failures remain isolated from one another.

## Raw Events

`RGX:RegisterEvent("UNIT_AURA", ...)` transports Blizzard's raw UNIT_AURA
payload, which remains unsanitized by design. Do not inspect or forward it from
normal consumer code.
Use `RGXAuras` queries/watchers. `RGX:RegisterUnitEvent` checks access before its
unit-token comparison, but it does not sanitize the remaining event payload.

Current Retail, Classic Era, TBC, Wrath/Titan, and Mists clients expose the
required access/secrecy predicates. The supported Cataclysm 4.4.2 contract has
no secret-value system and preserves unrestricted behavior. An unknown or
partially supported secret-capable environment fails closed.

## Current Client Sources

Synced from `Gethe/wow-ui-source` and rechecked against the aura API records on
2026-10-19.

| Flavor | Client | Upstream ref | Commit |
|---|---|---|---|
| Retail | `12.1.7.71319` | `live` | `440c243e015489ff216f2f57a92530ee10643c2d` |
| Classic Era | `1.15.9.70003` | `classic_era` | `8165d4cd6e48d606369336cc3a7977902310e81e` |
| TBC | `2.5.6.70006` | `classic_anniversary` | `2cfec7c00f0f24762d5ca35a4beb1e93c0cde328` |
| Wrath/Titan | `3.80.2.70372` | `classic_titan` | `65729e5e6fee59b5ced83eb7f9120e1e412ea2a7` |
| Mists | `5.5.4.70449` | `classic` | `72cd28b019e536e9d2e82f036394ec10856d28a1` |
| Cataclysm baseline | `4.4.2.60895` | tag `4.4.2` | `a1ca983a43a7aa73b5764d3245925ba40869fce3` |

The earlier readiness-repair inspection used Retail `12.1.0.69404`
(`live`, `81d15e42f16f3473131880500e7a8c8eb88fa5e6`) and Mists
`5.5.4.69383` (`classic`, `31840c4374f114e6d42789f90d462f0f5dce41cc`).
Those are historical inspection baselines, not current source pins.

The client-state dump for Retail currently reports build `12.1.0.69587`; the
`wow-ui-source` mirror above is the confirmation layer and is current at
`12.1.7.71319`. Confirm dump-derived conclusions against that source.

Within `Interface/AddOns/Blizzard_APIDocumentationGenerated/`:

- Retail `SecretPredicateAPIDocumentation.lua:172-185,220-235` documents
  `ShouldSpellCooldownBeSecret` and `ShouldUnitAuraIndexBeSecret`. Era, TBC,
  Wrath/Titan, and Mists expose the same predicates at lines 148 and 193.
- Retail `SpellDocumentation.lua:268-283` and the four active Classic mirrors
  at lines 108 onward define the modern `GetSpellCooldown` table return.
- `SpellSharedDocumentation.lua:19-27` in those five mirrors defines start,
  duration, enabled/on-hold state, and modification rate.

Evidence comes from each mirror's generated `FrameScriptDocumentation.lua`,
`SecretPredicateAPIDocumentation.lua`, `UnitAuraDocumentation.lua`, and
`UnitConstantsDocumentation.lua`, confirmed against Blizzard SharedXML call
ordering. The mirrors are references, never runtime or release dependencies.

## Required Retail Check

Automation cannot emulate engine secret values or prove absence of taint. Validate on Retail `12.1.7.71319` and record the commit and ZIP SHA-256:

1. Install matching RGX-Framework and RGX-Hello.
2. Run `/console scriptErrors 1`, `/console taintLog 2`, then `/reload`.
3. Open `/rgxvisual`, select Auras, scan player/target once, and start the live
   log outside restrictions. It must report that both player and target watches
   registered; a failed watch invalidates the test.
4. Apply, refresh, and remove accessible player or target effects until the
   applied/updated/removed counters are all nonzero, including at least one chat
   callback whose unit is `target`. Record an initial snapshot.
5. Enter dungeon, raid, or PvP combat and repeat the target scan until its status
   reads `Aura restriction: ACTIVE`.
6. Immediately before a visible target aura change, click **Snapshot Aura
   Counters** and record the numeric applied/updated/removed values. Observe the
   icon change in Blizzard's UI, then click the snapshot button again. All three
   values must be identical; no raw aura data, Lua error, or blocked-action
   warning may appear.
7. Leave the restricted state and repeat the target scan. Cause one accessible
   aura change and take a snapshot. If the counters remain unchanged, that event
   performed the intentional silent cache rebuild; cause a second controlled
   change. By the second snapshot, at least one value must advance, proving
   callback recovery. An earlier increment means an intervening event already
   rebuilt the cache and also proves recovery.
8. Stop the live log, record its final totals, then cause another accessible aura
   change and take one final snapshot. The counters and chat log must remain
   unchanged, proving unsubscribe.
9. Exit the client and inspect `_retail_/Logs/taint.log` for RGX-Framework or
    RGX-Hello entries. Attach the result to GitLab #14.

For readiness, also check an idle spell with an absent blocker, an active
cooldown, and a present blocker. In a restricted state an unprovable blocker
must yield `"unknown"`, never trigger a `"ready"` alert. Repeat ordinary queries
on the supported Classic/Forever clients and record which clients were tested.

## API

| Method | Returns |
|---|---|
| `Auras:GetPlayerAura(spellId)` / `HasPlayerAura(spellId)` | accessible AuraData \| nil / boolean |
| `Auras:GetAura(spellId, unit)` / `HasAura(spellId, unit)` | accessible AuraData \| nil / boolean |
| `Auras:IterateAuras(unit, filter, callback)` | delivered accessible count |
| `Auras:WatchUnit(unit)` / `UnwatchUnit(unit)` | boolean |
| `Auras:OnApplied(fn)` / `OnRemoved(fn)` / `OnUpdated(fn)` | unsubscribe closure |
| `Auras:GetAuraByInstanceID(unit, id)` | accessible AuraData \| nil |
| `Auras:CooldownState(spellId)` | idle \| active \| unknown |
| `Auras:AuraState(unit, spellId[, filter])` | present \| absent \| unknown |
| `Auras:CastReadiness(spellId[, blockedAuraSpellId])` | ready \| blocked \| unknown |

Source: [`modules/auras/auras.lua`](https://github.com/RGXMods/RGX-Framework/blob/main/modules/auras/auras.lua). Test it in-game via [[RGX-Hello|Testing]]'s Auras tab.
