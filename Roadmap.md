# RGX-Framework Roadmap


Current release: `v2.24.1`.

## Master Engineering Phase 0 — issue #133

The authoritative capability and ownership inputs now live in
`contract/capability-plan.json` and `contract/domain-research.json`; CI generates
and validates `contract/schemas/rgx-capability.registry.json` from those inputs
and the runtime API catalog. The current source has 12 recorded Core owners,
15 registered library modules and 17 registered game modules, 43 researched
native-domain gaps, 48 traditional-library mappings and no approved placeholder
modules. See [Architecture](Architecture#master-capability-inventory-issue-133)
for the source reconciliation and ownership split.

Dependency-aware sequence:

1. **Capability registry tooling (delivered here).** Validate ownership,
   evidence, replacement status and sequencing before expanding the runtime.
2. **Core event aggregation (#134).** Scoped opt-in latest-per-key bucketing is
   implemented with ordering, payload, failure, cancellation and 10,000-event burst
   evidence; transition streams remain unbucketed.
3. **RGXTriggers ownership migration (#135).** Generic trigger state belongs in
   `libraries/`, but the move is blocked on consumer audit and synchronized
   global/getter/catalog/XML/test/doc compatibility. Issue #117 retains the
   broader evaluation engine.
4. **UI virtualization when a real long-list consumer requires it (#136).** Extend the
   existing scroll/layout owner and benchmark frame/object reuse.
5. **Scope the existing Core table serializer (#137).** Preserve its tested
   `RGX:SerializeTable` / `RGX:DeserializeTable` contract and evaluate any future
   extraction as a migration, not a second owner.
6. **Communication only after serialization and a maintained consumer (#137).** No
   speculative transport, compression or synchronization API.

AddonLearner MR !31 merged the supplied ecosystem snapshot as **101
source-unresolved, deduplicated research targets** within **125 unique feed
entries**. These entries remain inactive until a repository, default branch,
source revision and license are verified; discovery is not implementation
approval. Source-level research continues in AddonLearner #10.

Manual client evidence remains required for protected/taint/secret behavior and
rendered UI. This registry and its automated checks do not claim those gates.

## Work Order — 2026-11-22

Built from the whole-project review (runtime core, `libraries/ui`, the agent docs), the AddonLearner proposals and
the open issues. Top to bottom is the order to work in.

### 1. Library hardening and release follow-through

- Framework 2.19.5 isolates DataBroker and Tooltip diagnostic failures (#132), with ten actual-module
  regression scenarios in the required runtime suite. Existing APIs, DSL, MCP and editor vocabulary are unchanged.
  Reference Hello 1.8.22 tracks the contract floor; real-client tooltip rendering remains unverified.

- Merged to main 2026-11-18: the review fixes, the six review decisions, waypoint validation (#124), custom options
  height (#128), reference sync after upstream history replacement (#125), `Bindings.xml` in the test-install
  packer (#127), options open timings (#61). Released as v2.19.1.
- Published and archive-verified: Framework 2.19.2/2.19.3, BLU 8.2.12 and BLU_Forever 1.1.17. Both sound addons
  now use the corrected packager and their public ZIPs contain `sounds\user` (#129). SQP 2.1.24 and
  BattlePetUtility 2.3.29 already shipped; the prior "waiting for release" entries were stale.
- Framework 2.19.3 removes the tracked workstation dependency link (#130) and makes `/rgxf debug` enable
  framework diagnostics, not only font reports (#49). Reference Hello 1.8.20 tracks that contract floor.
- Framework 2.19.4 hardens timer-bar lifecycle callbacks (#131): failure-isolated cleanup, no cancellation on
  natural expiry without a completion callback, and restarted bars remain visible. The timer harness has
  15 scenarios; no existing assertion was weakened. Reference Hello 1.8.21 tracks the new floor.
- Still awaiting release follow-through: RGXBlocks 1.1.0 and RGXWhisperInvite 1.2.0.
- Manual checks remain: SQP dungeon counts; secondary-colour, picker and card geometry in the running client;
  actual audio and new-file discovery after restart; update-manager preservation of custom files; cold/repeated
  Forever options-open timings (#49, #61). Automated or published-archive checks do not satisfy these gates.

### 2. Decisions from the review — done

Escape cancels a text edit; `RGX:Hook` deduplicates per callback; `ADDON_LOADED` is registered at framework load
(combat registration stays deferred: a client refusal shows a blocked-action error, and no pinned source shows
combat registration is always allowed); addon handler ids are per callback; `MergeTable` keeps saved non-table
values; tab buttons are reused per style.

### 3. Finish the review

- Review the rest of the runtime: `modules`, design/colors/dropdowns, fonts/minimap/display/locale/textures/timers/
  tooltip/databroker, and the tooling (CI checks, contract engine, MCP, release tools).
- Keep the operator's existing `feat/secondary-color-roles` work separate: its theme/prompt changes are not part
  of the published timer and packaging fixes.
- Gethe sources and available Ketho dumps were refreshed and the reference graph rebuilt. The freshness gate
  still reports upstream dump-build lag; a fresh fetch is not proof of matching-build capability coverage.

### 4. Framework features from AddonLearner (proposals in the AddonLearner repository)

- Shipped: declarative `compat` (#76), with schema, runtime and MCP conformance coverage.
- Demand-driven events: grow the declarative `on` into full lifecycle ownership (per-unit registration, unregister on
  disable, replay of the login state for late triggers, guarded registration of flavor-limited events).
- Shipped substrate: clone-keyed trigger states with engine-diffed `changed`; the broader evaluation engine
  remains tracked in #117.
- Later: spell-label normalization; a boss-module manifest.
- AddonLearner follow-through is owned by its own #1, #7 and #10; its service runtime was not reverified here.

### 5. Open issues by theme

- Native client look: #17, #21, #74 (card borders); #126 is closed.
- Suite audit and finish-up: #122, #123; the earlier MR sweep #120 is closed.
- Options open slowly on Forever: #49, #61.
- Hardening: #3 (database and profile persistence), #14 (aura restricted-value boundary).
- Localization: #19, #20.
- Features: #5 (packs/add-ins), #29 (knowledge book), #38 (inventory and materials), #57 (display stack).
- Distribution: #18 and #121 (store listings), #45 and #46 (published compatibility, opt-in UI beta).
- Completed reference/CI fixes: #125, #127, #119. Remaining client verification: #114; nameplate addon
  compatibility: #51.

### 6. Suite

- The level-up sound addons already release through the in-house packager with their WoWInterface listings; their
  old `chore/wowi-publish` branches were superseded and removed.
- BLU: why some sound packs do not show up (needs an example pack).
- SQP_Classic: decide whether the stale `main` branch (default is `classic-fork`) is deleted.
