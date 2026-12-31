# WWOO Biome Filter Fix (1.20.1)

A compatibility datapack for **Wythers' Overhauled Overworld (WWOO)** on **Minecraft 1.20.1** (`pack_format: 15`).

It patches 66 WWOO `worldgen/placed_feature` definitions that omit `{"type": "minecraft:biome"}` in their placement modifiers—preventing features from spilling into unrelated biomes or lowlands when used alongside custom terrain/biome mods such as **ReTerraForged** and **Solid Biome Replacer**.

---

## Why This Pack Exists

During chunk decoration, Minecraft scans all vertical sections of a chunk (and its 3×3 chunk neighborhood) and executes the `PlacedFeature`s of every biome found in that column.

In WWOO, several features—primarily under `terrain/extended/` and a few under `terrain/local/`—do not include a `{"type": "minecraft:biome"}` filter. When high-altitude biomes (such as `frozen_peaks`, `snowy_slopes`, or `stony_peaks`) are stacked vertically or border lower biomes, those unfiltered features leak onto surrounding terrain:

- **Unexpected snow band (Y=118–250)** on warm/temperate biomes like savannas, plains, and forests (caused by `base_frozen_peaks_snow` and `volcano_snow_blocks`).
- **Misplaced gravel patches** on grassy/warm terrain (caused by `scree`).
- **Misplaced basalt, mud, and volcanic blocks** spilling outside `stony_peaks` (caused by `volcanic_flows`, `volcanic_fallout`, `volcanic_extinction`, `volcanic_pools`, and `replace_stone_to_basalt`).

---

## What It Changes

66 placed-feature overrides under `data/wythers/worldgen/placed_feature/terrain/`:

- **`terrain/extended/` (59 files):**
  - **57 files** have `{"type": "minecraft:biome"}` appended to their `"placement"` list (including `base_frozen_peaks`, `scree`, `volcanic_flows`, `volcanic_flows_ore`, `volcanic_fallout`, `volcanic_fallout_ore`, and `volcanic_extinction`).
  - **2 files** (`base_frozen_peaks_snow.json` and `volcano_snow_blocks.json`) are disabled so WWOO's hardcoded Y=125–250 snow disks do not override custom altitude-based snowlines (e.g., Y=400+).
- **`terrain/local/` (7 files):**
  - Added `{"type": "minecraft:biome"}` to `base_mangrove_swamp_bayou_hills.json`, `oasis_clay.json`, `oasis_grass.json`, `oasis_water.json`, `replace_stone_to_basalt.json`, `volcanic_pools.json`, and `yellowstone_orange.json`.

All `"feature"` definitions remain identical to the original WWOO files.

---

## Installation

> **Important:** Because this modifies worldgen, it only affects **newly generated chunks** (or a newly created world). Make sure this pack loads **above** `Mod Resources` / WWOO.

### Singleplayer
1. Download the repository (or `.zip` release) and ensure `pack.mcmeta` and `data/` are directly inside the pack folder/zip (not nested inside an extra folder).
2. In Minecraft: **Create New World → More → Data Packs → Open Pack Folder**.
3. Copy the datapack folder or `.zip` into that directory.
4. Move it from **Available** to **Selected** (above `Mod Resources`), click **Done**, and generate your world.

### Multiplayer Server
1. Place the datapack folder or `.zip` inside `<server>/world/datapacks/`.
2. Restart the server (or run `/reload` if the world was not yet generated—note that spawn chunks already generated without the pack will keep old terrain).

### All Worlds Automatically (Global Packs Mod)
1. Copy the datapack folder or `.zip` into `<instance>/config/global_packs/required_data/`.

### Verify In-Game
Run `/datapack list` and confirm `[file/wwoo_biome_filter_fix]` (or your folder/zip name) appears under enabled packs.

---

## Credits
Original feature definitions belong to **Wythers' Overhauled Overworld (WWOO)**. This datapack only adjusts `"placement"` filters for cross-mod compatibility.
