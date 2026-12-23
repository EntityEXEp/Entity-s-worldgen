# Entity's Worldgen — Project Specification

> Checkpoint Date: `2026-12-24`  
> Status markers: **`[LOCKED]`** = confirmed by author | **`[PENDING]`** = proposed, awaiting explicit sign-off | **`[OPEN]`** = not yet discussed in full detail.

---

## 1. Identity & Governance `[LOCKED]`
- **Display Name:** `Entity's Worldgen`
- **Mod ID:** `entitys_worldgen` (NeoForge & Fabric compatible; lowercase `a-z`, `0-9`, `_`)
- **Author:** `EntityEXEp`
- **Repository:** `https://github.com/EntityEXEp/Entity-s-worldgen` (**public**)
- **Root Java Package:** `com.entityexep.entitys_worldgen`
- **Public API Package:** `com.entityexep.entitys_worldgen.api`
- **License:** All Rights Reserved (`LICENSE` + `CONTRIBUTING.md`; adapted from `Entity's Dash & Dodge`, `Prior Releases` section removed)
- **Note on Public ARR:** Code is publicly viewable and forkable under GitHub Terms of Service; ARR forbids redistribution, unauthorized builds/ports, and reuse in other projects.
- **Versioning:** SemVer — `0.1.0-alpha` (pure-Java `core` prototype) -> `0.x.0` working milestones -> `1.0.0`. Maintain `CHANGELOG.md` (Keep a Changelog 1.1.0).
- **Language Policy:** Code, comments, config keys, `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `LICENSE`, and technical `docs/*.md` in **English**; `docs/PLAN_PRAC.md` in **Polish**.

## 2. Core Ideology & Ecosystem Boundaries `[LOCKED]`
- **Ideology:** Maximum achievable geological and physical realism grounded in real equations — always **playable in survival**.
- **Mod Split (separate projects developed sequentially):**
  - **Mod #1 (`Entity's Worldgen`):** Terrain, geology, caves, hydrology/rivers, static soil moisture & water table, procedural trees, presets, settings, public API.
  - **Mod #2 (Future):** Custom blocks and custom biomes.
  - **Mod #3 (Future):** Dynamic clouds, weather, real-time irrigation/evaporation, live erupting geysers, optional live flowing water physics.
- **v1.0.0 Hard Constraints:**
  - **100% vanilla MC 1.21.1 blocks only** (no 1.21.4+ features such as `pale_oak`, `pale_garden`, `pale_moss`, or `eyeblossom`).
  - **Overworld only** (`WorldPreset` overriding `minecraft:overworld`; Nether & End untouched until distant future).
  - **ALL vanilla Overworld biomes enabled** — none disabled (e.g., `mushroom_fields` kept as an ultra-rare isolated island).
  - **No live fluid-tick physics / water Mixins in v1.0.0** (compatible with *Streams Reflowing* / *Dynamic Waters* / *Create*; own live current deferred to `v1.2+` or Mod #3).
  - **Pack formats (MC 1.21.1):** data pack = `48`, resource pack = `34`.
  - **Runtime Dependencies:** Zero mandatory third-party libraries (standard `fabric-api` on Fabric subproject only; `JUnit 5` strictly `testImplementation`; integrations like Distant Horizons API or Lithostitched optional only).

## 3. Target Versions & Loaders `[LOCKED]`
1. `1.21.1` **NeoForge** (Java 21)
2. `1.21.1` **Fabric** (Java 21)
3. `1.21.11` **NeoForge + Fabric** (last obfuscated version; `ResourceLocation` -> `Identifier`; Yarn dropped after 1.21.11)
4. `26.x` **NeoForge + Fabric** (unobfuscated, Java 25)
5. `1.20.1` (optional, evaluated later on effort vs. value)

## 4. Target Companion Mods & Compatibility `[LOCKED]`
- **Distant Horizons** (3.3.x / API 7.2.x on 1.21.1; note full-chunks LOD generation caveat for shifted/tall heights to prevent horizon water walls)
- **Shaders** (compatibility prioritized; vanilla clouds sit at `Y = 192` in 1.21.1, tall peaks pierce clouds until Mod #3)
- **Structure Mods & Vanilla Structures:**
  - **Strongholds (Ring 1):** `1,280–2,816` blocks from `(0, 0)` (rooms can extend up to `112` blocks further).
  - **Ocean Monuments (Option C):** vanilla monuments stay at fixed `Y = 39–61` (no Mixin shifting, preserves *YUNG's Better Ocean Monuments* & guardian farms); placed over broad `Y = 24..42` deep plateaus/ridges/seamounts to avoid absurdly long prismarine legs. Ensure enough plateaus so Cartographer Explorer Maps / `/locate` do not stall. *(Exact placement enforcement verified from decompiled MC 1.21.1 code in Phase 4, since vanilla checks `deep_ocean` 16-block square + aquatic 29-block square, not seafloor depth.)*
  - **Trial Chambers:** typically `Y = -40..-20`.
  - **Ancient Cities:** `Y = -51` in `deep_dark` beneath mountain massifs.
- **Temperature Mods** (rely on standard vanilla biomes & tags)
- **Create (1.21.1 NeoForge)** (gentle valleys for bases, trains & farms; standard tags for zinc & stone layers; static water preserved)
- **Optimization Mods:** *Sodium, Lithium, FerriteCore, ScalableLux, C2ME* (thread safety mandatory), *Structure Layout Optimizer*, *Vertigo* (multiplayer bandwidth)
- **Early Compatibility Gate (ADR-023):** Smoke test *C2ME*, *Distant Horizons*, *Create*, *Lithium*, *FerriteCore*, and Nether portal scan latency across `logical_height = 1280` immediately in **Phase 4 (`0.4.0`)**, not only in Phase 9.

## 5. Development Environment & Workflow `[LOCKED]`
- **OS:** Windows 11 Home (10.0.26300)
- **Hardware:** Intel Core i7-13620H, NVIDIA RTX 4060 Laptop GPU (8 GB VRAM), **16 GB RAM**, 1 TB SSD, 2560x1440 @ 60 Hz
- **Tools:** **VS Code** (+ Java extensions), **GitHub**, **GitHub Desktop**
- **RAM Guardrails:** Limit Gradle (max `3 GB`) and dev MC client (max `4 GB`); run DH + shaders only at milestone checks.
- **AI & Git Workflow:** **Short focused AI sessions, 1 micro-step at a time** (granular steps in `docs/PLAN_PRAC.md`), batching **max 4 files/message** (large files alone). Push to GitHub when each unit of work is complete. Rely heavily on automated JUnit tests and standalone PNG/slice CLI.

## 6. World Height, Presets & Settings `[LOCKED]`
- **Height Parameterization:** Never hardcode `min_y`, `max_y`, or `sea_level` in `core`.
- **Default Dimension Range (v1.0.0):** `min_y = -256`, `max_y = 1023`, `height = 1280` (80 vertical sections), `logical_height = 1280`, `sea_level = 63`.
  - Typical mountains: up to ~`400–512` blocks.
  - Rare high massifs: up to ~`900+` blocks.
- **Future Optional Preset:** `Extreme` (`-256 .. 2031`, `height = 2288`, 143 sections) with rare Everest-scale massifs (~`1500–1968` above sea level).
- **Presets (`WorldPreset` overriding `minecraft:overworld`):**
  1. `Continents` *(default)*: ~`45%` land / `55%` ocean (more island chains & atolls than typical mods; Earth real ratio is ~29% land / 71% ocean).
  2. `Archipelago`: ~`22–28%` land — island chains, channels, reefs, atolls.
  3. `Lone Island`: one large central landmass **`6,000–7,200` blocks diameter** (radius `3,000–3,600` to fit Stronghold Ring 1) + small outer islets/atolls (~`15–25%` land total). Level 0 applies an explicit radial falloff so no second continent spawns outside.
  4. `Highland / Alpine`: ~`55–65%` land — fjords, rugged mountain chains, playable alpine valleys.
- **Configuration & Persistence:**
  - Global defaults/settings: unified `config/entitys_worldgen.json` (shared schema across NeoForge & Fabric) with **`configSchemaVersion`** and non-destructive migration (fill missing defaults without wiping user edits).
  - Per-world snapshot: immutable preset/settings snapshot + `generatorVersion` + `schemaVersion` saved in `ChunkGenerator` `MapCodec` inside `level.dat` so changing global config never creates chunk cliffs in existing worlds.
  - In-game vanilla-widget settings GUI deferred to `v1.2+` (no external GUI dependency).
- **Safe Spawn:** Deterministic search near `(0, 0)` for non-ocean, non-cliff, habitable land.

## 7. Climate & Hydrology `[LOCKED]`
- **Physical Hybrid Climate:**
  - Dual-seed domain-warped latitude bands (full cycle ~`16,000–20,000` blocks along warped Z axis).
  - 3-cell zonal winds (Trade winds, Westerlies, Polar easterlies).
  - Lapse rate temperature drop with elevation (`°C`).
  - Ocean buffering (coastal moderation & evaporation) + land evaporation recovery.
  - Clausius-Clapeyron-inspired orographic precipitation & rain shadows.
  - Physical units exposed in `core` & `api` (`°C`, `mm/yr`, `blocks`, `degrees`, `m/s`).
- **Hydrology (`v1.0.0`):**
  - Priority-Flood basin routing + D8 flow direction + gentle lowland meandering splines.
  - Hack's Law (`A ∝ l^1.67`) & precipitation-weighted discharge `Q` (dry deserts yield wadis, not giant rivers).
  - Hydraulic geometry width/depth + Manning-inspired speed vector stored in API (`flowX`, `flowZ`, `speed`).
  - Static groundwater surface (`waterTable`) + static `soilMoisture` driving vegetation, springs, wetlands, oases, and dry wadis.
  - Endorheic dry basins -> salt flats / playas instead of fake overflowing lakes.
  - **Bed Sealing Rule:** Minimum `4–5` blocks solid rock/clay below riverbeds/lakes/ocean floors (caves cannot puncture them except explicit sea caves, blue holes, and cenotes).
  - Dynamic irrigation, rainfall filling, evaporation, clouds, and weather belong to **Mod #3**.

## 8. Geology & Landforms — ALL Targeted for `v1.0.0` `[LOCKED]`
Implemented incrementally as modular plugins inside `GeologicalFeatureRegistry` across `0.x.0` milestones:
- **Ocean Bathymetry (Option C):** Continental shelf (`Y = 42..62`), continental slope, **true abyssal plain (`Y = -20..20`)**, broad mid-ocean plateaus/ridges/seamounts (`Y = 24..42` for Ocean Monuments; some ridges break surface as volcanic islands), subduction trenches (`Y = -60..-120`), island arcs.
- **Tectonics & Uplift:** Plate boundaries (convergent fold mountains, divergent rifts/ridges, strike-slip escarpments), mantle hotspots.
- **Volcanism:** Shield volcanoes (broad, caldera), stratovolcanoes (conical, crater, radial gullies), flood basalt plateaus, basalt column cliffs, lava tubes *(exact SDF/cooling physics `[PENDING ADR-019]`)*.
- **Hydrothermal & Geothermal:**
  - Deep-sea hydrothermal vents ("black smokers") along mid-ocean ridges & trench edges (`Y = -40..15`): basalt/blackstone/tuff chimneys + mineral nodules + **`soul_sand` upward bubble columns** (campfires do not light underwater; magma pulls downward).
  - Terrestrial geothermal basins, hot springs & geysers inside volcanic/rift provinces: mineral terraces, `soul_sand` bubbling pools, `GEOTHERMAL_VENT` API marker for future Mod #3 eruptions. *(Note: biome water tint limitation applies until Mod #2 custom biomes.)*
- **Impact Craters (Macro Feature Registry):**
  - Simple craters (`D = 40–150`, placed on Level 1): bowl, raised rim, ejecta blanket, fractured floor.
  - Complex craters (`D = 250–900`, registered on Level 0): terraced walls, central uplift peak / ring, melt/breccia sheet, optional annular crater lake.
  - Erosion `age = 0..1` parameter (fresh rocky vs. ancient forested/lake-filled) + balanced impact mineralization (no free netherite).
- **Karst, Glacial, Coastal, Fluvial & Arid:**
  - Karst towers, sinkholes/cenotes, travertine terraces, underground rivers *(cave graph `[PENDING ADR-019]`)*.
  - Fjords (U-shaped flooded valleys), cirques, arêtes, pyramidal horns, glacial erratics.
  - Alluvial fans, meanders, oxbow lakes, deltas, estuaries, sea cliffs, sea stacks, natural arches, coral atolls, barrier islands/lagoons.
  - Wind-aligned dunes (ergs), salt flats/playas, wadis, rift/incised canyons.
- **Underground Stratigraphy & Ores:**
  - 3D folded rock provinces (continental, oceanic, sedimentary, karst/carbonate, volcanic/basalt) — mountains uplift deeper rock strata onto cliffs.
  - Global lava floor **only at `Y = -208 .. -256`** (+ active volcanic magma chambers); bedrock at `-256 .. -251`.
  - Playability-balanced elongated ore veins (`Option A`): survival baseline deposits + rarer geological motherlodes in `-64 .. -256` tied to rock provinces, tuned against vanilla ore rates to prevent economic inflation.
  - Dykes/sills, coal seams, fossil bone deposits, province-linked amethyst geodes.
- **Survival Hazards `[LOCKED]`:**
  - No random surface lava lakes in normal forests/plains (only active volcanic craters/calderas & deep zones).
  - `powder_snow` restricted strictly to high alpine / glacial zones.
  - Natural cave entrances rarer on flat plains/meadows (to protect building terrain), more dramatic on cliffs/valleys/sinkholes.
  - Natural forest clearings/glades mixed with denser woodland.

## 9. Biomes & Structures `[LOCKED]`
- **Biome Strategy (Option A):** v1.0.0 computes rich internal ecological IDs (`ALPINE_TUNDRA`, `FJORD`, `KARST_HIGHLAND`, `TEMPERATE_RAINFOREST`, `STEPPE`, `SALT_FLAT`, `VOLCANIC_CALDERA`, `WADI`, `GLACIER`, etc.) mapped via `BiomeMapper` onto **all vanilla 1.21.1 Overworld biomes**. Underground biomes explicitly allocated (`deep_dark` under mountain massifs, `lush_caves` in humid zones, `dripstone_caves` in karst provinces). Custom JSON biomes with `#minecraft:*` and `#c:*` tags deferred to `v1.2+` / Mod #2.
- **3-Tier Structure Policy:**
  1. Natural gently-sloped valleys, plateaus, and basins carved by presets.
  2. Mandatory vanilla **`Beardifier`** integration (`terrain_adaptation`).
  3. Category-based slope policy (underground structures ignore slope; mountain/point structures allowed with `Beardifier`; large flat settlements filter extreme cliffs via configurable tags; Ocean Monuments follow Option C).

## 10. Trees & Vegetation `[LOCKED baseline | OPEN details]`
- `[LOCKED]` Custom procedural trees **are included in `v1.0.0`**, built after core terrain milestones.
- `[LOCKED]` Must cover **all 9 vanilla 1.21.1 wood types** (`oak`, `birch`, `spruce`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, plus `bamboo`). No `pale_oak`.
- `[LOCKED]` Safe `3x3` chunk decoration radius (C2ME & Distant Horizons safe), roots extending into slopes, latitude-aware treeline/snowline, bee hives near flowers.
- `[OPEN - Topic A]` Exact species list, crown growth algorithms, undergrowth, fallen logs, boulders, glade density ratios.

## 11. Caves & Speleogenesis `[PARTIALLY LOCKED | PENDING math/taxonomy sign-off]`
- `[LOCKED]` Rare **colossal cathedrals** (`40–80` high, `100+` wide) in deep `-64 .. -256` zones with pillars, shelves, and ledges.
- `[LOCKED]` Rarity mix: ~`55–65%` neutral rock caves (background), ~`25–35%` common ecosystems (*lush*, *karst/dripstone*, *deep_dark*, *magmatic abyss*), ~`5–10%` rare wonders.
- `[LOCKED]` Lighting: subtle natural accents (`glow_lichen`, `glow_berries`, deep lava, skylights, amethyst) — atmospheric, not flooded with light.
- `[LOCKED]` Fungal/Mycelial caves remain **normal dangerous caves** (no artificial mob-free caves; `mushroom_fields` stays surface-only).
- `[PENDING ADR-019]` Dreybrodt (1990/1996) & Gabrovšek (2002) karst kinetics (~5x warm-climate speedup, multi-modal lognormal widths); Palmer (1991) & Audra & Palmer (2013) 5 topologies (`branchwork`, `network maze`, `anastomotic maze`, `spongework`, `ramiform`); 4 ecological cave zones & 3 water zones (`vadose`, `epiphreatic`, `phreatic`); 5 SDF cross-sections + `smin` + anisotropic noise; VFT lava tubes (20x submarine cooling); regional spatial-hash 3D cave graph + `LocalFluidSolver` + sandstone/stone arch under sand; minimum playability radius (`~1.8–2.5` main / `1.0–1.5` cracks); karst springs; 13+ cave micro-environments + Talus/Boulder caves + Paleokarst Breccia Pipes; void ratio budget (`~8–16%`).

## 12. Automated Testing & Diagnostics `[LOCKED]`
Mandatory automated checks:
- `JUnit 5` suite (determinism, 16-thread stress, tile seams, river downhill monotonicity, safe spawn `20 seeds x 4 presets`, river/lake bed sealing, tree `3x3` chunk bounds, ore rate balance vs. vanilla, dry caves not flooded, void ratio, config migration & `MapCodec` snapshot).
- GitHub Actions CI (`.github/workflows/ci.yml`, added with Gradle scaffold). Because the repository is **public**, standard GitHub-hosted Linux runners are **free and unmetered** (`500 MB` artifact storage, `10 GB` cache).
- Standalone `core` CLI outputting PNG diagnostics (`height`, `shaded_relief`, `plates_provinces`, `rivers_watersheds`, `climate`, `moisture_biomes`, horizontal cave slices at `Y = 32, -32, -120, -210`, vertical `slice.png`).
- In-game `/ewg debug` command + occasional `runServer` smoke test.

## 13. Open Topics (Before Coding)
- **`[PENDING]`** Caves final confirmation (`ADR-019`).
- **`[OPEN - Topic A]`** Trees & Vegetation.
- **`[OPEN - Topic B]`** Oceans, Islands & Coasts.
- **`[OPEN - Topic C]`** Rivers, Lakes & Waterfalls.
- **`[OPEN - Topic D]`** Surface Soils, Talus, Glaciers & Rock Stratification.
- **`[OPEN - Topic E]`** Exact Preset Parameter Tables, `config/entitys_worldgen.json` schema, and `com.entityexep.entitys_worldgen.api` Java contracts.