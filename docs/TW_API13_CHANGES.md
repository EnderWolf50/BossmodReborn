# BossModReborn Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/FFXIV-CombatReborn/BossmodReborn> (remote `upstream`, default branch `main`). The fork is remote `origin`. The local `main` branch tracks `upstream/main`.
- Base: `5f4602bc660770d206b8043f3e3101b2879f047b`, tag `7.3.5.0`, committed 2025-10-07. It pins submodule `FFXIVClientStructs` at `e279b05e9a6d3a0eff85e7bcaec0fe523358afba`.
- The base is deliberately earlier than upstream's last API 13 revision. That revision is tag `7.3.8.4` (`eac2da11f567fa3163747090ff4ff24dbd2d350b`, 2025-12-16). `git log 5f4602b..upstream/main -G'DalamudApiLevel' -- manifest.json` first finds `067b063ed` "Update manifest.json" (2025-12-18, tag `7.4.0.0`), which sets `DalamudApiLevel` to 14.
- Why the base is earlier: `7.3.8.4` loads a mandatory `InventoryAck` hook from `WorldStateGameSync`. On the Taiwan client, Dalamud could not find its hard-coded signature, which aborted `WorldStateGameSync` and then the plugin constructor. `7.3.5.0` predates the hook and still has `DalamudApiLevel` 13, `net9.0-windows`, and `DalamudPackager` 13.1.0.
- Compared against: no other remote in this checkout. cycleapple's Traditional Chinese fork, `cycleapple/BossmodReborn` branch `api13-tw` (tip `b838d4c`, "Release Bossmod Reborn 7.3.8.8", 2026-08-18), is on the `7.3.8` line. It contains upstream `75f9a96` ("track inventory", the `InventoryAck` hook) and adds its own Taiwan fixes for that hook, `8cd49a6` ("Fix InventoryAck hook for Taiwan 7.3") and `84af3eb` ("Poll inventory safely on Taiwan 7.3"). This branch takes neither and stays on `7.3.5.0`.

## Changes

Local commit `02852306f` adds `AGENTS.md` and this record.

- Traditional Chinese (Taiwan) interface, framework only (2026-12-01). `BossMod/Loc.cs` (the home repo's catalog template) loads the embedded `BossMod/Localization/zh-TW.json` (547 entries from `docs/zh-TW-inventory.tsv`) and shows it only while Dalamud's `UiLanguage` is `tw`; `Plugin` calls `Loc.Init` after `Service` is created and `Loc.Dispose` on dispose. Literals are wrapped in `Loc.T`/`Loc.F`; `[PropertyDisplay]`, `[ConfigDisplay]` and `[PropertyCombo]` attribute texts stay English in source and are translated where they are drawn (`ConfigUI.DrawNode`/`DrawNodes` and the settings search, `UICombo.EnumString`/`UICombo.Int`, `UIMisc.Button`, `UIMisc.HelpMarker`, `UITabs.Draw`, `AboutTab.DrawSection`), so config keys and the `/bmr cfg` field names are unchanged. Hard-coded: the manifest `Punchline` and `Description` in `BossMod/BossModReborn.json`. Translated: chat output, command help, `/bmr cfg` output, window titles, the settings tree, the AI window, the autorotation window and preset editor, the cooldown planner's top level, the replay manager and About tab. Left English for a later round (inventory `P2`, empty `zh`): the encounter modules under `BossMod/Modules/` and `BossMod/QuestBattle/`, the per-job autorotation strategy tables under `BossMod/Autorotation/`, the debug windows and replay analysis views.
- Traditional Chinese gap round (2026-12-01). The autorotation strategy tables are translated at their draw sites: `Loc.T` wraps each module's `DisplayName` and `Description`, each track's and option's `UIName` (`BossMod/Autorotation/UIPresetEditor.cs`, `UIStrategyValue.cs`, `UIRotationModule.cs`, `BossMod/Timeline/ColumnPlannerTrackStrategy.cs`, `CooldownPlannerColumns.cs`, whose checkbox and menu labels go through `Loc.Label`, so their English IDs stay unchanged), and the module category before it is split on `|`; the option names the Akechi and utility helpers build from the action name (`AkechiTools.cs`, `GenericUtility.cs`) are `Loc.F` templates. Strategy internal names that a display name replaces are `internal-id`; module author names are `preserve`. Enum labels the first round missed now have literals: the strategy target and enemy-selection combos (`UIStrategyValue.TargetName`, `EnemySelectionName`), the party-filter preview, and the expansion and category tooltips the game data does not name (`BossMod/Config/ModuleViewer.cs`). The catalog has 1855 entries. Encounter modules under `BossMod/Modules/` stay out of this round.

The base lacks the `InventoryAck` world-state tracking that upstream `75f9a969f` added later. No signature bytes are replaced or wildcarded, and no scanner exception is suppressed.
- Cross-vendor review fixes (2026-12-01). The planner's strategy columns store the English `UIName` again (`BossMod/Timeline/ColumnPlannerTrackStrategy.cs`), translated in the column header and through `Loc.Label` in the columns menu checkbox (`CooldownPlannerColumns.cs`); `Loc.FDeferred` keeps the AkechiTools option texts (`Automatically use {0} when optimal`, the weave-slot and `Do NOT use {0}` templates, and the others in `DefineGCD`/`DefineOGCD`/`DefineAllow`) and GenericUtility's `Use {0}` in English, as upstream built them, and `Loc.T`/`Loc.Label` translate them where drawn, so a language switch reaches them; the expansion and category names in `BossMod/Config/ModuleViewer.cs` likewise stay English and are translated at draw. Selectables and menus that drew `Loc.T` text now keep an English ID: `Loc.Label` for module, track, option and baseline names (`UIPresetEditor.cs`, `UIStrategyValue.cs`), `Loc.WithId` (ID = enum member) for `UICombo.Enum` items and the target combo, and the add-module menu is built from the English category, its levels translated at draw. Review fixes: 火靈階段 to 火階段, Detonator 起爆, Chain Saw 迴轉飛鋸, Salt and Darkness 腐穢黑暗, Lion Heart 終結之心, The Wanderer's Minuet 放浪神的小步舞曲, Rend 蠻荒崩裂, Wisdom of the Platebearer 重騎兵的記憶, Ifrit 伊弗利特, Thunderclap 輕身步法, Hide 隱遁, Dance Partner 舞伴, the Phantom job prefixes 獵人/時魔道士/預言士 and Occult Comet 魔彗星, `Macro` and `Mission` kept English as the authors' short names, `Dash` 突進 (Sprint is 衝刺). `UICombo.Int` items go through `Loc.Label`.
- Traditional Chinese encounter modules: framework and pilot (2026-12-01). Module text is translated where it is drawn, so state names, hints and config values stay English in source, in saved replays and in plans: `Loc.T` wraps the player and global hints (`BossModule.DrawPlayerHints`/`DrawGlobalHints`, `ZoneModule.DrawGlobalHints`, the replay details hint column), the state names in the mechanic timers (`StateMachine.BuildComplexStateNameAndDuration`; `Cur:`, `Then:`, `Inactive` and the ` in {0:f1}s` suffix are translated too), the timeline node labels (`ColumnStateMachine`), the phase sliders (`CooldownPlannerColumns`, `ColumnPlayerDetails`) and the group-assignment column headers (`ConfigUI`; its preset menu items go through `Loc.Label`). Hints that components compose are templates: `CastHint` (`{0} {1:f1}s left`, interrupt/stun), `CleansableDebuff` and `Dispel` in `BossMod/Components/`. Interpolated module literals go through `Loc.F` (hints) or `Loc.FDeferred` (state names) in the module file. Translated in this pilot: `BossMod/Components/` and `BossMod/Modules/RealmReborn/` (P1); raid jargon follows the home repo's `docs/zh-tw-bossmod-jargon.tsv`. The catalog is keyed by the English text, so an English state name two encounters share has one translation (`Plumes`: Garuda's Razor Plume adds 剛羽, also shown for Ifrit's Radiant Plume).
- Traditional Chinese encounter modules: shared text and the module framework (2026-12-01). The 319 English texts that occur in two or more encounter chunks (3114 rows under `BossMod/Modules/` and `BossMod/QuestBattle/`) are translated, so every expansion shows the same rendering for them; 60 module files gain `Loc.F`/`Loc.FDeferred`/`Loc.T` where a hint or state name is interpolated or built from a list. `BossMod/BossModule/`: the module maturity combo and the timeline window's settings (`StateMachineWindow`: the `Settings` header through `Loc.Label`, three checkboxes) are translated; shape `ToString`, AI-hint debug trees and timeline node developer comments stay English. New raid jargon in the home repo's `docs/zh-tw-bossmod-jargon.tsv`: taunt 挑釁, bait away 帶開誘導, criss-cross 交叉, pizza 披薩, cells 格子, prio 優先, wild charge 狂野衝鋒.
- Traditional Chinese encounter modules: every expansion (2026-12-01). The five remaining chunks (Endwalker savage and the rest, Dawntrail savage and the rest, Shadowbringers and Stormblood, plus Heavensward, the deep dungeons, Masked Carnivale and the quest battles) are translated, 4107 rows, so every encounter module under `BossMod/Modules/` and `BossMod/QuestBattle/` shows Chinese hints, state names and module settings. Interpolated hints and state names go through `Loc.F`/`Loc.FDeferred` in the module file; literal words inside a hole (`Out`, `In`, directions, element names) through `Loc.T`. Still English: hint holes filled from C# enum names (P1S, P4S, P11S and a few others), `Fetch {0} more coin{1}!` (English plural), and timeline developer comments. More raid jargon in the home repo's `docs/zh-tw-bossmod-jargon.tsv` (playstation PS 標記, defamation 大圈).
- Enum values inside module hints (2026-12-01): 15 module files no longer print an enum name inside a translated hint. Each hole is a `switch` mapping the value to `Loc.T` at the hint, with `ToString()` for any unmapped value (so English and every value outside `tw` print exactly as before): M04S `WideningNarrowingWitchHunt` (Near/Far) and `AetherialConversion` (AOE/Knockback), FRU `P1UtopianSky`, Ch01 `ThirdArtOfDarkness` (the order list), C023 `ShadowTwin`, Ex6 `EventideFallTriad` (Parties 四人小隊/Roles), P11S `DarkAndLight`, P1S `Intemperance` (order and pattern), P4S1 `ElementalBelone` (Fire/Lightning/Acid/Water), DSW2 `P4Hatebound`, TOP `P3HelloWorld` (next role, defamation color; RemoteTether/LocalTether as Status 3530/3529 迴歸方程：遠/近), D01 Sastasha switch color, TEA `P4FateCalibrationBeta` (was `Loc.T(_mechanic.ToString())`, no catalog row). TOP `P2PartySynergy` and `P5Sigma` map the whole hint: `Glitch: Mid`/`Glitch: Remote` are 故障：中/故障：遠 (Status 3427/3428). The enum values stay what modules compare and log. 44 inventory rows, 18 new catalog keys.

## Build and package

Target: `net9.0-windows`, `DalamudPackager` 13.1.0, .NET 9, assemblies from `$DALAMUD_HOME`.

Build command, run from the repository root:

```bash
dotnet restore BossMod/BossModReborn.csproj --locked-mode "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build BossMod/BossModReborn.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo -p:Version=7.3.5.0 -p:AssemblyVersion=7.3.5.0 -p:FileVersion=7.3.5.0
```

Last verified build: 2026-11-29, commit `a60438b46`, through `scripts/build_plugins.py` in the home repo:

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 7.3.5.0 in the DLL, upstream's release tag `7.3.5.0`, which points at the base; upstream's CI passes the tag as `AssemblyVersion`. The published manifest says 7.3.5.1 (Taiwan patch 1; see the home repo's `AGENTS.md`, Registry).
- Package: `.local/packages/BossModReborn/latest.zip` in the home repo, the build's `BossMod/bin/Release/BossModReborn/latest.zip` with that manifest version.
- `latest.zip` SHA-256: `b202c5858a646ac01fe07ca690e123ce2e2deb09d901c0f576e4e5ff0339f502`.

This build supersedes the earlier package record (`AssemblyVersion` 7.3.5.0, built 2026-08-06 by package timestamp).

Earlier mechanical checks, not repeated for this build:

- The mandatory `InventoryAck` signature added after 7.3.5 is absent.
- `FFXIVClientStructs` is checked out at the pinned commit.
- Restore, build, and package use `$DALAMUD_HOME`.
- A Release deploy must be hash-verified.

## Runtime verification

Confirmed in game: `7.3.8.4` failed in the plugin constructor on the missing `InventoryAck` signature (date not recorded). No in-game check of `7.3.5.0` is recorded.

Pending for the Traditional Chinese interface: with Dalamud's language set to `tw` (`LanguageOverride`), open `/bmr` and check that the settings tree, tabs, tooltips, the AI window (`/bmrai ui`), the autorotation window and preset editor, the replay manager and chat messages show Chinese; switch Dalamud to English and check the same windows return to English without a reload.

Pending for the gap round: with Dalamud's language `tw`, open the `Autorotation presets` tab and check that the module list, its category menus, the module tooltip, the strategy list, the option combo and the target combo show Chinese; in the cooldown planner, check the module checkboxes and track headers; in `Supported bosses`, hover the Global, Extreme, Savage, Unreal, Alliance and Uncategorized filter icons. Switch Dalamud to English and check the same places show the original English, and that existing presets still load their settings.

Pending after each build:

1. Reload BossModReborn in the Taiwan client.
2. Confirm the plugin constructor completes without a signature exception.
3. Enter a duty and check world state, encounter modules, movement hints, and autorotation.
4. Record each later failing mandatory signature on its own. A passing build does not show that all signatures work on the Taiwan client.

Pending for the review fixes: with Dalamud's language `tw`, open the autorotation preset editor (add-module menu and its categories, track and option combos, target combo, priority baseline), a cooldown plan's columns menu and column headers, and the module viewer's expansion and category filters; check Chinese, then switch Dalamud to English without restarting and check the same places show the English upstream text, Akechi option texts included.

Pending for the encounter-module pilot: with Dalamud's language `tw`, enter an A Realm Reborn duty (for example Sastasha or the Navel (Extreme)) or replay one, and check that the mechanic timers (`目前：`, `接著：`, state names, ` 秒後`), the player and global hints and the timeline node labels show Chinese; open a module's config window and check the party-roles group columns. Switch Dalamud to English without restarting and check the same places show the upstream English, and that a saved cooldown plan and a recorded replay still load with their English state names.

Pending for the shared encounter text: with `tw`, enter an Endwalker or Dawntrail duty with a BossMod module (or replay one) and check hints such as 全體攻擊, 死刑, 分攤 and the mechanic timer names show Chinese; open a replay's timeline window and check its 設定 header and three checkboxes; check the same places in English.

Pending for every expansion: with `tw`, run or replay one duty per expansion (for example a Shadowbringers alliance raid, an Endwalker savage, a Dawntrail savage, a deep dungeon floor with the BMR DD minimap) and check the hints and timers; check the same places in English.

Pending for enum hints: with `tw`, replay TOP P2 and P3 (故障：中, 下一個職責：大圈, 大圈顏色：紅色), P1S Intemperance (順序：由上到下，模式：對稱。) and Sastasha's first boss (正確的開關：藍色), and check no English enum name remains in those hints; in English check the same hints read `Glitch: Mid`, `Next role: Defamation`, `Order: TopToBottom, pattern: Symmetrical.` and `Correct switch: Blue` as before.

## Rebase policy

To evaluate a newer API 13 upstream tag, compare its game-version line and every mandatory `HookFromSignature` and `ScanText` addition against `7.3.5.0`. A manifest that still declares API 13 is not evidence of Taiwan binary compatibility. Keep `main` for upstream tracking, and carry regional decisions only on `api13`.
