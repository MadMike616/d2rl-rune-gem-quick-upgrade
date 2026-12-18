# Rune Gem Quick Upgrade

Current release: **1.1.80**. Windows x64; **D2RLoader 1.4.1-beta / Plugin ABI 5**. Built with PluginSDK 0.5.0, pinned to `8d6bf3633554800f0f870d9ae84fc1935ce223a3`. Existing native byte/layout validation remains enabled.

Rune Gem Quick Upgrade adds upgrade and downgrade shortcuts for supported materials in Diablo II: Resurrected Advanced Stash material slots.

- Hold **Shift** and right-click a recipe's primary input slot to upgrade it.
- Hold **Alt** and right-click a recipe's output slot to reverse that recipe.
- If **Ctrl** is also held, the plugin leaves the input to the game's Ctrl+Shift item-move binding.

The plugin handles materials in dedicated Advanced Stash slots. It does not act on items in the Personal or Shared tabs.

## Supported recipes

The plugin reads the active mod's `cubemain.txt` and accepts enabled recipes that match these forms:

- Three identical gems into one gem of the next rank.
- Two or three identical runes into one rune of the next rank, following the active mod's `cubemain.txt` recipe unless changed by the TOML settings below.
- A next-rank rune recipe that also requires one specified gem, unless gem requirements are disabled in the TOML settings.
- Three Rejuvenation Potions (`rvs`) into one Full Rejuvenation Potion (`rvl`).
- Additional mod recipes listed in `included-recipes` in the plugin's TOML config.

For an upgrade, click the recipe's primary input slot. Secondary ingredients, such as a gem required for a rune recipe, are withdrawn automatically. For a downgrade, click the recipe's output slot. By default, the plugin recreates the recipe inputs at their effective quantities, including a gem cost when present. If `downgrade_returns_one_less_rune` is enabled, it returns one fewer rune (minimum one) while keeping any other inputs at their effective quantities. If more than one enabled one-output recipe produces that item, it refuses to choose between them.

Custom recipes must be enabled in `cubemain.txt`, use simple item-code inputs, and produce exactly one item. Every input and output must exist in `misc.txt`, `armor.txt`, or `weapons.txt` with `AdvancedStashStackable` set to `1`; each item's type must exist in `itemtypes.txt`. See [Optional base files](#optional-base-files) for table lookup and setup. Recipes with unsupported conditions are ignored. The potion recipe is included only when the active tables define it.

When the local player is ready, the plugin marks Normal-quality stackable materials in the Advanced Stash as identified. This keeps their tooltips correct on the first hover after entering a game.

## Requirements and compatibility

- Windows, Diablo II: Resurrected, and D2RLoader with PluginSDK ABI 5 support.
- An Advanced Stash mod with dedicated material slots and the required inventory, item, and thread services.
- The plugin does not check or restrict the D2R game version. Its native hooks verify expected function bytes and UI vtables, and skip those paths when the structures do not match.
- When available, `bankexpansionlayouthd.json` supplies the item codes for dedicated material slots. If it is missing, the plugin uses its built-in item-code list. Slot recognition does not depend on screen coordinates.
- Works in a local game or as the authoritative TCP/IP host. Controller input and remote TCP/IP clients are not supported.

## Install

1. Copy `d2rl-rune-gem-quick-upgrade.dll` from the release into the active mod's `d2rloader/plugins/` directory.
2. Launch the game through D2RLoader. The plugin creates `d2rloader/config/rune-gem-quick-upgrade.toml` on first run.
3. Open an Advanced Stash material tab and use **Shift + right-click** on a recipe input to upgrade or **Alt + right-click** on its output to downgrade.

By default, the plugin requires and uses the Horadric Cube. Set `allow_without_cube = true` to allow Inventory staging when the character has no Cube. If the character has a Cube, it remains the preferred staging container.

The rune recipe settings below affect only the plugin's in-memory recipe data. They never edit `cubemain.txt`:

- Set `remove_gem_requirements = true` to omit gem ingredients from supported rune upgrades. Downgrading does not recreate gems omitted from the effective recipe.
- Set `use_two_runes_for_all_upgrades = true` to make every supported rune upgrade consume two lower-rank runes. By default, the corresponding downgrade returns two.
- Set `use_three_runes_for_all_upgrades = true` to make every supported rune upgrade consume three lower-rank runes. By default, the corresponding downgrade returns three.
- Set `downgrade_returns_one_less_rune = true` to make each rune downgrade return one fewer lower-rank rune than its effective upgrade cost, with a minimum of one. For example, three-rune upgrades downgrade into two runes; two-rune upgrades downgrade into one. This also applies when the two- or three-rune override is enabled.

The two upgrade rune-count settings are mutually exclusive. If both are `true`, the plugin logs a warning and uses the active mod's original rune counts. All four recipe settings default to `false`.

The TOML config has separate switches for each action. Set `enable_upgrading = false` to turn off **Shift + right-click** upgrades, or `enable_downgrading = false` to turn off **Alt + right-click** downgrades. Both default to `true`; either action can remain enabled while the other is disabled.

To enable a mod-specific recipe, add its exact `description` text from `cubemain.txt` to the `included-recipes` array. Matching ignores letter case and surrounding spaces. For example:

```toml
included-recipes = ["2 Corrupted Orb -> Exalted Orb", "2 Exalted Orbs -> Divine Orb"]
```

Every ingredient and output must be marked `AdvancedStashStackable = 1` in the active item tables. These strings only select recipes already defined by the mod; they do not create or alter CubeMain recipes.

### Optional base files

The plugin needs five game tables: `cubemain.txt`, `misc.txt`, `itemtypes.txt`, `armor.txt`, and `weapons.txt`. It reads each table from the mod's loose `data/global/excel/` folder first. Starting with v1.1.76, when a loose table is missing, the plugin can copy it from `mods/<ModName>/d2rloader/plugins/basefiles-and-backups/basefiles/global/excel/` into the writable, unpacked mod. Use Ladik's Casc Viewer to extract originals from the same game data your mod uses. For example, save `data/global/excel/cubemain.txt` as `basefiles/global/excel/cubemain.txt`.

Copies use the shared mod-install lock so they wait for other installers using the same lock. Setup only creates missing files, so it does not create backups. If the plugin reports that it added loose tables, exit and restart D2RLoader with the same mod to load them. If any required table is still missing, upgrades and downgrades stay disabled until you supply it.

For the gem upgrade sound, the mod's loose `data/global/excel/sounds.txt` must contain a valid `shrine_gemupgrade` entry. This file is optional and is not copied by setup.

## Build from source

Use CMake 3.29 or newer and a Visual Studio C++ toolchain:

```powershell
cmake -S . -B build
cmake --build build --config Release
```

Use the `Release` configuration for distributable plugin builds.

CMake fetches the pinned D2RLoader PluginSDK revision. To build without fetching it, set `RUNE_GEM_QUICK_UPGRADE_LOCAL_SDK_DIR` to a local PluginSDK checkout. The DLL is written to the build directory.

## License

MIT. See [LICENSE](LICENSE).


## Installation completion

After successful first-run setup, the plugin records a completion token in its TOML configuration. Later launches skip that completed setup and preserve existing files and settings. Failed setup remains retryable.

Later launches still read the installed tables for recipe selection. If a required table is removed, restore it or reset the token to copy it again.

To rerun setup intentionally, close the game and set `complete = false` in the relevant token section (`[installation]` by default).


## Testing update 1.1.78

Skips native inventory-slot reads when temporary material hiding is inactive. Built with the documented SDK 0.5.0 / Plugin ABI 5 interface. Native hook targets and expected-byte witnesses are unchanged. In-game verification is pending.

## Optional redistribution credit

If you redistribute this plugin or a modified version, credit to **MadMike** in your README or release description is appreciated. This credit is optional under the MIT License and is not an additional license condition. MIT's copyright and license notice requirements still apply.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.
