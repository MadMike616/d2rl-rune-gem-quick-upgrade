# Hook Inventory — Rune Gem Quick Upgrade

## Plugin metadata

| Field | Value |
|---|---|
| Plugin name | Rune Gem Quick Upgrade |
| Plugin ID | rune-gem-quick-upgrade |
| Release version | 1.1.80 |
| Inventory updated | 2026-12-08 |
| Source revision | Release runtime/config SHA-256 f7f9fb4ff36a6b5c4b36ea3c4e888a4494ceb01b3d03c9db14fed5f81bde2380 |
| D2R build(s) audited | D2R 3.4.95032 / loader-Core 1.4.1 read-only code; in-game retest pending |
| D2RLoader SDK / Plugin ABI | SDK 0.5.0, ABI 5 |
| Audit status | Complete |

## Scope and method

Inspected `src/plugin.cpp`, `src/plugin.rc`, `CMakeLists.txt`, and `README.md` in the v1.1.76 release source. Searched for every `InstallInlineHook` call and reviewed its target, expected-byte guard, and related widget checks. The plugin installs six inline hooks. The inventory is source-level; no live game build was validated. No hook-site changes were made from v0.1.76.

## Hook sites

| Site ID | Type | Target | Address / identifier | Operation | Guard / validation | Source reference | Notes |
|---|---|---|---|---|---|---|---|
| H-01 | Inline | Advanced Stash slot input handler | RVA 0x2CF760 | Installs a handler for recipe gestures on material slots | Expected function bytes and Advanced Stash vtable entries are validated | `src/plugin.cpp` — `InstallAdvancedStashSlotInputHook` | Hook is installed only when the validated Advanced Stash path is available. |
| H-02 | Inline | Item widget input dispatcher | RVA 0x2A98B0 | Tracks modifier state and filters recipe input | Expected function bytes are checked before installation | `src/plugin.cpp` — `InstallItemWidgetInputBridge` | Ctrl suppresses crafting so Ctrl+Shift remains available to the game's move-to-Cube gesture. |
| H-03 | Inline | UI_ConsumeCurrentInput | RVA 0x843FC0 | Handles the selected stash-slot action after hit testing | Expected function bytes are checked before installation | `src/plugin.cpp` — `InstallConsumeCurrentInputHook` | Input dispatch path. |
| H-04 | Inline | Inventory item renderer | RVA 0x2A72D0 | Hides temporary ingredient and output sprites during crafting | Expected function bytes are checked before installation | `src/plugin.cpp` — `InstallTemporarySpriteRendererHook` | Temporary sprite suppression. |
| H-05 | Inline | Inventory item widget draw | RVA 0x2C3390 | Suppresses temporary item-cell flashes | Expected function bytes and the widget vtable entry are validated | `src/plugin.cpp` — `InstallTemporaryInventoryWidgetDrawHook` | Vtable entry is checked, not replaced. |
| H-06 | Inline | Inventory slot widget draw | RVA 0x2A7170 | Suppresses temporary slot-cell flashes | Expected function bytes and the widget vtable entry are validated | `src/plugin.cpp` — `InstallTemporaryInventorySlotWidgetDrawHook` | Vtable entry is checked, not replaced. |

## Known collision overlaps

None identified in the current inventory; this is not a compatibility guarantee.

| Other plugin | Shared target | Relationship | Evidence / notes |
|---|---|---|---|

## Audit notes

The plugin reads Advanced Stash and inventory vtable entries to confirm widget types but does not replace those entries. Modifier listeners use D2RLoader's input service with a keyboard-state fallback; no operating-system input hook is installed. No game build was validated. The first launch installer uses a named Windows mutex to serialize table copies. It does not install an input or message hook. The existing identified flag write updates a live item instance rather than game code or a shared slot.

Release 1.1.77 source review: TOML installation completion and configuration mirroring add no native hook, patch, vtable, or OS input-hook targets. Hook-site changes since the previous release: none. Startup completion was checked in the testing environment; the existing native validation limits above still apply.

2026-12-06 optimization refresh: Skips native inventory-slot reads when temporary material hiding is inactive. The interception-site table and native byte-contract sources were compared with the baseline and are unchanged. SDK 0.5.0 / ABI 5 retained by user decision. Live testing is pending.

ABI 5 migration (2026-12-06): source-owned hook sites and expected-byte witnesses are retained from this plugin's own baseline. Rebuilt for D2RLoader 1.4.0-beta. Existing audit limitations remain; in-game verification is pending.

2026-12-07 follow-up: Reads physical modifier state on the UI input message; accepts the native root-consumed flag transition when loader handling bypasses UI_ConsumeCurrentInput, retaining hit-test, widget identity, recipe, quantity, ownership and transaction checks. Prevents duplicate dispatch of a click. Normalizes only equivalent three-character NUL/space code padding and requalifies the optional slot draw witness through its whole final CALL. No interception sites changed. Historical runtime claims above apply only to their named older baseline.


Release preparation 2026-12-08: verified against the authoritative repaired source. Native profiles, assembly adapters, interception addresses and expected byte contracts are unchanged. Only the normal-probability Release build is distributed.
