# Changelog

## 1.2.3
- **Foundry v12 Icon Fix:** Gated the Foundry core bowl-stew fallback strictly to Foundry v13+ without `cyberpunk-red-dlc`, keeping Foundry v12 on the CPR Core Koff Popper icon (`systems/cyberpunk-red-core/icons/compendium/cargo-containers-and-cube-hotels/koff-popper.svg`).
- **Scrollable Editor Search Pickers:** Replaced native `<datalist>` dropdowns on both the **Quick Add Item** search and every category **RollTable** input in **Edit Diner** with Bodega/Vendit-style in-DOM scrollable search menus (showing match counts, icons, eb prices, and World/Compendium source badges), fixing Electron/Chromium editor lockups on large compendium lists.
- **2077 CitiNet Visual Polish:** Aligned the 2077 theme with Bodega and Vendit (`#0F1519` cyan-grid shell, clipped `#F8EC32` yellow banner with `#0D1113` title, `#151B1F` cards with yellow left accent bars, and cyan-edged clipped buttons) while preserving the validated 2045 RED palette untouched.

## 1.2.2
- **Main Manager Scene Grouping & Filters:** Grouped Diners into collapsible Scene folders (pinning the Current Scene first, followed by other scenes and Mobile / Unassigned), with live search, filter chips (`All`, `This Scene`, `Bound`, `Unbound`, `Mobile`), Expand/Collapse All, and Copy Script buttons.
- **Per-Diner & Per-Tile Unbinding:** Added a per-Diner **Unbind Tile(s)** button and a top-bar **Unbind Selected Tile(s)** button to the main Manager, plus a **Bound Tiles** modal (when no matching canvas Tile is selected) with individual per-Tile unlink, **Prune Missing**, and confirmed **Unbind All**. Added **Prune Missing**, `MISSING` badges, and an **Unbind All** confirmation prompt to the Diner Editor.
- **2045 RED Visual Polish:** Updated the 2045 RED theme across all Diner dialogs (Manager, Editor, Options, Create Menu Item, Player Menu, Item Preview, Lifestyle Override, and Bound Tiles) to match Bodega, Vendit, and Holophone with neutral dark slate (`#0F1519` / `#1B1F21`), `#E64539` crimson accents, and `#888888` / `#B4BABE` steel-grey highlights.
- **Foundry v12/v13 Compatibility:** Gated `DialogV2` to Foundry v13+ (`game.release.generation >= 13`) so Foundry v12 stays on native V1 `Dialog`, hardened RollTable cloning with fallback formulas for v13, and added a safe icon fallback when CPR DLC is inactive on CPR 0.93.0.
- **Marketplace Hygiene:** Stripped trademark symbols from all UI labels, macros (renaming legacy `Diner™ ...` macros and the `Diner™ Menu Items` folder cleanly in place), `extras/` macro JSONs, and `README.md`; added `"readme": "README.md"` to `module.json`.

## 1.2.1 
- Added Foundry VTT v13 (verified 13.351) and Cyberpunk RED Core 0.93.0 compatibility while preserving Foundry v12 support.
- Updated `getSceneControlButtons` to support Foundry v13's object-based scene controls (`tokens` / `onChange`) alongside v12's array format.
- Fixed Simple Calendar date lookup (`currentDateTime()` with `getCurrentDate()` fallback) so covered meal allowances reset on the active Simple Calendar / Simple Calendar Reborn date instead of falling back to raw world time.
- Migrated all Diner Manager dialogs and delete confirmations to `DialogV2` (with v12 fallback), guarded in-body buttons against form submission, pinned headers/footers with scrollable `.dialog-content` panes and viewport top clamping, and fixed v13 checkbox rendering.
- Added drag-and-drop support for Item Compendium Packs in **Diner™ Options** and for RollTables on category RollTable inputs in **Edit Diner**, using the v13 `TextEditor.implementation.getDragEventData` helper.
- Updated `FilePicker` resolution to prefer `foundry.applications.apps.FilePicker.implementation` (silencing v13 global deprecation warnings).
- Updated `TableResult` resolution for Foundry v13's `documentUuid` and `description` fields (plus `@UUID` / `@Compendium` text links) and cloned/reset RollTables before rolling so menu generation never exhausts GM source tables.
- Hardened CPR 0.93.0 item delivery and order rollback by stripping stale `cprInstallTree` flags, passing `{ createInstalled: false, CPRsplitStack: true }`, rolling back only newly created embedded Item IDs, and isolating non-critical receipt chat failures.
- Switched optional calendar recommendation to **Simple Calendar Reborn** (`foundryvtt-simple-calendar-reborn` v2.5.4), updated Monk's Active Tile Triggers compatibility (verified `13.06`), and removed `maximum` caps on optional recommendations.
- Added recommended Simple Calendar Reborn/Simple Best Practices to `README.md`

## 1.2.0
- Added clickable menu Item names/images and GM-mediated, read-only descriptions; stripped secrets, hidden blocks, scripts, controls, and executable document links.
- Matched Holophone 1.9.0 lifestyle detection for custom food packages, Datapool/custom housing, owned/missing-state Gear, positive quantities, and monthly amounts in names/descriptions.
- Preserved existing Diner food-tier overrides, highest-match selection, and separate food/housing coverage. Exposed `foodMonthly` in the lifestyle inspector API.
- Declared optional v12 Simple Calendar and Monk's Active Tile Triggers compatibility bounds.
- No database or meal-ledger migration required.

## 1.1.4
- Added the missing `relationships.systems` manifest requirement for Cyberpunk RED (`cyberpunk-red-core`, minimum 0.92.1, verified 0.92.4) so the module no longer offers itself for install on unrelated systems.
- No runtime behavior changes.

## 1.1.3
- Added a bound-Tile roster to each Diner showing Tile name, Scene name, and UUID.
- Added per-Tile unlink controls plus **Unbind All** for mobile vendors spanning multiple scenes.
- **Unbind Selected Tile(s)** now accepts multiple controlled Tiles on the current canvas.
- Added public API helpers `game.dinerManager.unbindSelectedTiles(id)` and `game.dinerManager.unbindAllTiles(id)`.
- Reworked Create Menu Item Active Effects to use exact source Item/effect templates instead of ambiguous effect-name-only selection.
- GMs can attach multiple copied CPR Active Effects to a newly created Drug and explicitly choose which attached effect becomes `system.consumed`.
- Copied Active Effects retain their mechanical changes, CPR flags, transfer settings, duration metadata, image, and other effect data while receiving fresh IDs and the new Item as their origin.
- Prevents attaching two different source effects with the same effect name to one generated Drug, avoiding ambiguous CPR consumed-effect resolution.
- Corrected the internal module runtime version string to match the release version.

## 1.1.2
- Fixed the Create Menu Item image Browse button on Foundry VTT 12 by resolving the core `FilePicker` lexical global and opening it with `render(true)`.
- Added compatibility fallbacks for namespaced FilePicker exposure.
- Hardened all custom Create Menu Item dropdown trigger/menu/option styling against Foundry/native button backgrounds so the controls stay in the Diner neon chrome.

## 1.1.1

- Replaced Create Menu Item native dropdowns with Diner-themed dark-neon dropdown controls.
- Added a Foundry FilePicker Browse control and image preview for menu Item images.
- Rejects external/browser image URLs and parent-directory traversal in newly created menu Items; uses Foundry-local asset paths.
- Removed the Usage field from Create Menu Item; generated CPR Gear and Drug Items use `system.usage: "toggled"` internally.
- Changed Consumed Effect to a dropdown populated from existing CPR Drug consumed/effect names in the world and current Diner menu, with `None` always available.
- Consumed Effect selection stores only the effect name and never copies mechanics from another Drug Item.

## 1.1.0

- Unified Diner UI with Bodega™ / Vendit™ / CHOOM TRADE dark-neon chrome.
- Changed the default Diner and generated macro icon to CPR Koff Popper.
- Added selected-Tile binding and unbinding.
- Added `game.dinerManager.openTile(context)` and generated `Diner™ Tile Launcher` helper macro.
- Added optional keyword-driven Auto Tile Binder with configurable template Diner.
- Added Tile-binding cleanup when Diner IDs change, Diners are deleted, or Tiles are deleted.
- Added GM Token-controls Diner Manager button.
- Added **Create Meal / Drink** to create real CPR `drug` or `gear` world Items and add them directly to a Diner menu.
- Added Item-type badges to menu editing rows when type metadata is available.
- Preserved CPR Drug data and Active Effects on delivery and refreshed copied Active Effect origins to the new embedded Actor Item.
- Migrates legacy bowl/stew Diner images to the CPR Koff Popper icon.

## 1.0.4

- Covered-serving lock treats CPR Drug amount `0` as consumed while allowing the spent Item and its Active Effects to remain on the Actor sheet.
