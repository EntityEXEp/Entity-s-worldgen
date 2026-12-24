# Entity's Worldgen — Project Specification

> Checkpoint Date: `2026-12-24`  
> Status markers: **`[LOCKED]`** = confirmed by author | **`[PENDING]`** = proposed, awaiting explicit sign-off | **`[OPEN]`** = not yet discussed in full detail.  
> Legacy `ADR-001`–`ADR-023` checked by AI against the archived transcript; author explicitly verified mountain heights ASL, fungal cave variants (`ADR-018`), and full `v1.0.0` scope (`2026-12-24`).  
> Roadmap step IDs refer to [`docs/PLAN_PRAC.md`](PLAN_PRAC.md). Full cave equations, SDF profiles, fluid solver rules, and micro-environments live in [`docs/CAVES_SPEC.md`](CAVES_SPEC.md).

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
- **Ideology:** Maximum achievable geological and physical realism grounded in real equations — always **playable and well-optimized for survival**.
- **Scientific Honesty Rule:** Always distinguish real-world physics/geology from gameplay or performance heuristics (never label tuned constants as laws of nature).
- **Mod Split (separate projects developed sequentially):**
  - **Mod #1 (`Entity's Worldgen`):** Terrain, geology, caves, static hydrology/rivers/lakes/groundwater, static soil moisture & water table, procedural trees, presets, settings, lightweight read-only 2D/regional public API.
  - **Mod #2 (Future):** Custom blocks and custom biomes.
  - **Mod #3 (Future):** Dynamic clouds, weather, floods/overflows, real-time irrigation/evaporation, dynamic groundwater, live erupting geysers, optional live flowing water physics.
- **v1.0.0 Hard Constraints:**
  - **100% vanilla MC `1.21.1` blocks only** (no `1.21.4+` features such as `pale_oak`, `pale_garden`, `pale_moss`, or `eyeblossom`).
  - **Overworld only** (`WorldPreset` overriding `minecraft:overworld`; Nether & End untouched until distant future).
  - **All 53 naturally generating vanilla Overworld biomes enabled** — none disabled (e.g., `mushroom_fields` kept as ultra-rare isolated surface islands plus deeply isolated `Deep Mycelial Sanctuary` caverns; avoids ambiguity over non-generating `deep_warm_ocean`).
  - **Server-side core (`ADR-027`):** core functionality runs server-side with optional client features only (no required client features for joining a server of Mod #1). Verify NeoForge `1.21.1` custom `ChunkGenerator` codec sync with a vanilla client in Phase 4 (singleplayer and world creation naturally require the mod on the creating instance).
  - **No live fluid-tick physics / dynamic groundwater / water-physics Mixins in `v1.0.0` (`ADR-009`):** compatible with *Streams Reflowing* / *Dynamic Waters* / *Create*. Expose rich **lightweight read-only 2D/regional data** in the API for Mod #3 and companion mods — do **not** allocate heavy unused 3D voxel arrays or dead simulation loops.
  - **Pack formats (MC `1.21.1`):** data pack = `48`, resource pack = `34`.
  - **Runtime Dependencies:** Zero mandatory third-party libraries (standard `fabric-api` on Fabric subproject only; `JUnit 5` strictly `testImplementation`; `spark` strictly dev/test-only profiler; integrations like Distant Horizons API or Lithostitched optional only).

## 3. Target Versions & Loaders `[LOCKED]`
1. `1.21.1` **NeoForge** (Java 21)
2. `1.21.1` **Fabric** (Java 21)
3. `1.21.11` **NeoForge + Fabric** (last obfuscated version; `ResourceLocation` -> `Identifier`; **`Environment Attributes`** introduced; Yarn dropped after `1.21.11`)
4. `26.x` **NeoForge + Fabric** (unobfuscated, Java 25)
5. `1.20.1` (optional, evaluated later on effort vs. value)

## 4. Target Companion Mods & Compatibility `[LOCKED]`
- **Distant Horizons** (`3.3.x–3.4.x` / API `7.2.x` on `1.21.1`; `3.4.1-1.21.1` verified Dec 2026). Note full-chunks LOD generation caveat for shifted/tall heights to prevent horizon water walls, and verify `getBlockState()` Y-position validation (`±1M` bounds) in Phase 4.
- **Shaders** (compatibility prioritized; vanilla clouds sit at `Y = 192` in `1.21.1`, tall peaks pierce clouds until Mod #3).
- **Structure Mods & Vanilla Structures:**
  - **Strongholds (Ring 1):** `1,280–2,816` blocks from `(0, 0)`, plus up to `~112` blocks biome-nudge and rooms extending up to `112` blocks from the starting staircase (theoretical outer reach `~3,040` blocks).
  - **Ocean Monuments (`ADR-022`, Option C — Plateau Strategy):** vanilla monuments stay at fixed height (floor `Y = 39`, spawn volume `Y = 39–61`, top solid block `Y = 60`, four corner/support legs extending down to the seabed — preserves *YUNG's Better Ocean Monuments* & guardian farms). Placed over broad **`Y = 24..38`** plateaus/ridges/seamounts (capping at `Y = 38` avoids cutting sunken rectangular pits into seafloor above `Y = 39`). Keep `deep_ocean` on abyssal plains (`Y = -20..20`); verify in Phase 4 whether seafloor depth checks use a custom structure condition or a tiny surgical placement hook (`ADR-009` restricts *water-physics* Mixins) plus `#minecraft:has_structure/ocean_monument`, ensuring Cartographer Explorer Maps / `/locate` do not stall.
  - **Trial Chambers:** `start_height` uniform `Y = -40..-20` (full structure extends higher/lower vertically); never starts inside `deep_dark` (may overlap it).
  - **Ancient Cities:** `Y = -51` in `deep_dark` beneath mountain massifs (protected from colossal cathedral overlap).
- **Temperature Mods (*Cold Sweat, Tough As Nails, Serene Seasons*):** rely on standard vanilla biome `base_temperature` and tags. Verify altitude-cooling behavior on `Y = 400–900+` peaks in Phase 4/8 (note vanilla MC limitation: only `river` and `frozen_river` exist — no distinct "hot desert river" biome).
- **Create (`1.21.1` NeoForge):** gentle valleys for bases, trains & farms; standard tags for zinc & stone layers; static water preserved.
- **Optimization Mods:** *Sodium, Lithium, FerriteCore, ScalableLux, C2ME* (thread safety mandatory), *Structure Layout Optimizer*.
- **Explicitly Excluded (`ADR-024`):** ***Vertigo*** is excluded from supported/target mods — *Distant Horizons* (`3.1.0-b+`) officially marks *Vertigo* as incompatible because partial chunk loading causes holes in LODs.
- **Early Compatibility Gate (`ADR-023`):** Smoke test *C2ME*, *Distant Horizons*, *Create*, *Lithium*, *FerriteCore*, temperature-mod altitude cooling, vanilla-client server join (`ADR-027`), Nether portal scan latency across `logical_height = 1280`, and **`spark` (dev-only) profiling** in **Phase 4 (`0.4.0`)**, not only in Phase 9.

## 5. Development Environment, Memory Budget & Workflow `[LOCKED]`
- **OS:** Windows 11 Home (`10.0.26300`)
- **Hardware:** Intel Core i7-13620H, NVIDIA RTX 4060 Laptop GPU (8 GB VRAM), **16 GB RAM**, 1 TB SSD, 2560x1440 @ 60 Hz
- **Tools:** **VS Code** (+ Java extensions), **GitHub**, **GitHub Desktop**
- **Dev RAM Guardrails:** Limit Gradle (`<= 3 GB`) and dev MC client (`<= 4 GB`); run DH + shaders only at milestone checks. *(Optional Java 21 milestone-test tip for Distant Horizons: `-XX:+UseZGC -XX:+ZGenerational` can reduce GC stutters at `~10–15%` extra heap/RAM overhead — benchmark in Phase 4).*
- **Runtime Cache Budget (`ADR-026`):** Target modded packs typically use `6–10 GB` Java heap. Use a **weight-based LRU tile cache budgeted in MB** (never a fixed tile count assuming only 10 float layers), default **`~256 MB` RAM** (`64 MB` Level 0 + `192 MB` Level 1; configurable e.g. `128 MB` low-RAM / `512 MB` pregen/DH — roughly `2.5–3.1%` of an `8–10 GB` heap). Pack bounded tile channels into compact `short` (`2 B`) / `byte` (`1 B`) arrays where precision allows (see verified byte math in `docs/ARCHITECTURE.md`). *(Note: larger cache avoids recomputation; it does NOT improve terrain quality. Verify real byte footprint and tile counts with `spark` in Phase 4.)*
- **AI & Git Workflow (`ADR-021`, `ADR-030`):** Short focused AI sessions, 1 micro-step/session (from `docs/PLAN_PRAC.md`), **always complete files (never diffs)**, max 4 files/message (large files alone), 4-backtick outer fence for inner code blocks, `<100`-line `AGENTS.md` (`Always / Ask First / Never`), online verification, no rushing (explain before outputting files), 1-line rules check every 3–5 messages.

## 6. World Height, Presets & Settings `[LOCKED]`
- **Height Parameterization:** Never hardcode `min_y`, `max_y`, or `sea_level` in `core`.
- **Default Dimension Range (`v1.0.0`):** `min_y = -256`, `max_y = 1023`, `height = 1280` (80 vertical sections), `logical_height = 1280`, `sea_level = 63` (top water block `Y = 62`, first air block `Y = 63`).
  - Typical mountains: ~`400–512` blocks **above sea level** (`Y ≈ 463–575`).
  - Rare high massifs: ~`900+` blocks **above sea level** (up to `max_y = 1023`, i.e., `960` blocks ASL).
- **Future Optional Preset:** `Extreme` (`-256 .. 2031`, `height = 2288`, 143 sections) with rare Everest-scale massifs (~`1500–1968` above sea level).
- **Presets (`WorldPreset` overriding `minecraft:overworld`):**
  1. `Continents` *(default)*: ~`45%` land / `55%` ocean (more island chains & atolls than typical mods; Earth real ratio is ~`29.2%` land / `70.8%` ocean — deliberate playability choice).
  2. `Archipelago`: ~`22–28%` land — island chains, channels, reefs, atolls.
  3. **`Lone Island` (`ADR-025`):** one large central landmass **`9,000–11,000` blocks diameter** (radius `4,500–5,500`, fitting Stronghold Ring 1 outer reach `~3,040` with generous margin) + outer islets/atolls (incl. isolated `mushroom_fields`). Level 0 applies an explicit radial falloff so no second continent spawns outside, plus **one pole-to-equator climate half-cycle (`8,000–10,000` blocks)** so all **53 naturally generating** Overworld biomes fit cleanly without artificial band squishing (`clamped` vs. `periodic` climate beyond island edge `[OPEN - Topic E]`). **Automated test guarantees per seed:** all 9 Overworld wood types, >=1 Ocean Monument, Ancient City, Stronghold, coral reefs, and isolated `mushroom_fields` outer islet.
  4. `Highland / Alpine`: ~`55–65%` land — fjords, rugged mountain chains, playable alpine valleys.
- **Configuration, Persistence & Migration (`ADR-010`, `ADR-028`):**
  - Global defaults/settings: unified `config/entitys_worldgen.json` (shared schema across NeoForge & Fabric) with **`configSchemaVersion`** and non-destructive migration (fill missing defaults without wiping user edits).
  - Per-world snapshot: immutable preset/settings snapshot + `generatorVersion` + `schemaVersion` saved in `ChunkGenerator` `MapCodec` inside `level.dat` so changing global config never creates chunk cliffs in existing worlds.
  - **Optional, never forced world migration:** existing worlds stay pinned to their saved `generatorVersion` by default; opting in to migration displays a warning and recommends a backup. *(Exact multi-version algorithm retention policy remains `[OPEN - Topic E]`.)*
  - In-game vanilla-widget settings GUI deferred to `v1.2+` (no external GUI dependency).
- **Safe Spawn:** Deterministic search near `(0, 0)` for non-ocean, non-cliff, habitable land.

## 7. Climate & Hydrology `[LOCKED]`
- **Precision:** Use **`double`** world-space `(X, Z)` coordinates for noise and warping (`ADR-007`) to avoid far-from-origin `float` rounding artifacts *(cached tile outputs still safely use `float`/`short`/`byte` for bounded ranges)*.
- **Physical Hybrid Climate:**
  - Dual-seed domain-warped latitude bands (`ADR-016`; full periodic cycle ~`16,000–20,000` blocks along warped Z axis; `Lone Island` uses one pole-to-equator half-cycle `8,000–10,000` blocks, edge behavior `[OPEN - Topic E]`).
  - 3-cell zonal winds (Trade winds, Westerlies, Polar easterlies).
  - Lapse rate temperature drop with elevation (`°C`).
  - Ocean buffering (coastal moderation & evaporation) + land evaporation recovery.
  - Clausius-Clapeyron-inspired orographic precipitation & rain shadows.
  - Physical units exposed in `core` & `api` (`°C`, `mm/yr`, `blocks`, `degrees`, `m/s`).
- **Hydrology (`v1.0.0` — Static Groundwater & Mod #3 API Readiness):**
  - Priority-Flood basin routing + D8 flow direction + gentle lowland meandering splines.
  - `Level 1` inherits upstream drainage area `A` from `Level 0` (`ADR-007`) so trunk rivers do not jump in width/discharge at tile boundaries.
  - Hack's Law (`A ∝ l^1.67`) & precipitation-weighted discharge `Q` (dry deserts yield wadis, not giant rivers).
  - Hydraulic geometry width/depth + Manning-inspired speed vector (`flowX`, `flowZ`, `speed`).
  - **Static** groundwater surface (`waterTable`) + **static** `soilMoisture` driving vegetation, springs, wetlands, oases, dry wadis, and dry vs. flooded caves *(honest scope: live draining aquifers, rainfall filling, floods/overflows, evaporation, clouds, and weather belong to **Mod #3**)*.
  - Lightweight **read-only 2D/regional Mod #3 baseline fields** planned in API (`watershedId`, `drainageAreaM2`, `channelBedY`, `bankfullY` / floodplain, `riverWidth`, `floodRisk`, `soilPermeability`, `evapotranspirationMm`, `orographicLift`, `waterBodyType`).
  - Endorheic dry basins -> salt flats / playas instead of fake overflowing lakes.
  - **Bed Sealing Rule:** Minimum `4–5` blocks solid rock/clay below riverbeds/lakes/ocean floors (caves cannot puncture them except explicit sea caves, blue holes, and cenotes).
  - **Vanilla Override Rule (`ADR-017`):** Explicitly verify and disable vanilla noise caves, carvers (`cave`, `canyon`), aquifers, `lake_water`, `lake_lava_surface`, and `lake_lava_underground` across the proper biome JSON / generator configs (do not assume all reside solely in `ChunkGenerator`), so vanilla generation cannot puncture riverbeds or spawn random lava in forests/plains.

## 8. Geology & Landforms — ALL Targeted for `v1.0.0` `[LOCKED]`
Implemented incrementally as modular plugins inside `GeologicalFeatureRegistry` across `0.x.0` milestones:
- **Ocean Bathymetry (`ADR-022`):** Continental shelf (`Y = 42..62`), continental slope, **true abyssal plain (`Y = -20..20`)**, broad mid-ocean plateaus/ridges/seamounts (**`Y = 24..38`** for Ocean Monuments, capped below `Y = 39` monument floor; some ridges break surface as volcanic islands), subduction trenches (`Y = -60..-120`), island arcs.
- **Tectonics & Uplift:** Plate boundaries (convergent fold mountains, divergent rifts/ridges, strike-slip escarpments), mantle hotspots. *(Include long-wavelength vs. short-wavelength terrain smoothness tuning parameter `[OPEN - Topic E]`.)*
- **Volcanism:** Shield volcanoes (broad, caldera), stratovolcanoes (conical, crater, radial gullies), flood basalt plateaus, basalt column cliffs, fissure vents, cinder cones, lava tubes (see [`docs/CAVES_SPEC.md`](CAVES_SPEC.md)).
- **Hydrothermal & Geothermal:**
  - Deep-sea hydrothermal vents ("black smokers") along mid-ocean ridges & trench edges (`Y = -40..15`): basalt/blackstone/tuff chimneys + mineral nodules + **`soul_sand` upward bubble columns** (`ADR-014`; campfires extinguish underwater, magma pulls downward).
  - Terrestrial geothermal basins, hot springs & **rock/mineral fumaroles (`ADR-029`)** inside volcanic/rift provinces: mineral deposits (`calcite`, `terracotta`, `coarse_dirt`, `magma_block`), `soul_sand` bubbling hot water pools, `GEOTHERMAL_VENT` API marker for future Mod #3 eruptions. **No hidden `campfire` block entities.** *(Note: biome water tint limitation applies until Mod #2 custom biomes.)*
- **Impact Craters (Macro Feature Registry):**
  - Simple craters (`D = 40–150`, placed on Level 1): bowl, raised rim, ejecta blanket, fractured floor.
  - Complex craters (`D = 250–900`, registered on Level 0): terraced walls, central uplift peak / ring, melt/breccia sheet, optional annular crater lake.
  - Erosion `age = 0..1` parameter (fresh rocky vs. ancient forested/lake-filled) + balanced impact mineralization (no free netherite).
- **Karst, Glacial, Coastal, Fluvial & Arid:**
  - Karst towers, sinkholes/cenotes, travertine terraces, underground rivers & karst springs (see [`docs/CAVES_SPEC.md`](CAVES_SPEC.md)).
  - Fjords (U-shaped flooded valleys), cirques, arêtes, pyramidal horns, glacial erratics.
  - Alluvial fans, meanders, oxbow lakes, deltas, estuaries, sea cliffs, sea stacks, natural arches, coral atolls, barrier islands/lagoons.
  - Wind-aligned dunes (ergs), salt flats/playas, wadis, rift/incised canyons.
- **Underground Stratigraphy, Lava & Ores:**
  - 3D folded rock provinces (continental, oceanic, sedimentary, karst/carbonate, volcanic/basalt) — mountains uplift deeper rock strata onto cliffs.
  - **Deep lava rule (`ADR-017`):** **NOT** flooding all caves below `-208`! Lava occupies only **selected lowest cavities/fissures at `Y = -208..-255`** (over solid bedrock `-256`, mingling around tapered `-255..-251`), active volcanic craters/magma chambers, **rare deep fault/dyke pockets (`Y = -40..-208`)** for fair survival Nether-portal access, and vanilla `ruined_portal` (regular tectonic/karst cathedrals keep floors `>= -207`; rare *Magmatic Abyss* cathedrals extending into `-208..-220` may cradle a bottom lava lake). Most deep caves remain explorable rock/mineral caves.
  - **Bedrock:** `-256..-251` (6 layers inclusive, tapered; `-256` solid — note vanilla `-64..-60` uses 5 layers).
  - Playability-balanced elongated ore veins: survival baseline deposits + rarer geological motherlodes in `-64..-255` tied to rock provinces, tuned against vanilla ore rates to prevent economic inflation (with mixed cave-wall exposure per `ADR-019`).
  - Dykes/sills, coal seams, fossil bone deposits, province-linked amethyst geodes.
- **Survival Hazards `[LOCKED]`:**
  - No random surface lava lakes in normal forests/plains (`lake_lava_surface` replaced by volcanic-province fissure vents, cinder cones, and rock/mineral fumaroles — `ADR-017`, `ADR-029`).
  - `powder_snow` restricted strictly to high alpine / glacial zones (and rare glacial cave niches).
  - Natural cave entrances rarer on flat plains/meadows (to protect building terrain), more dramatic on cliffs/valleys/sinkholes.
  - Natural forest clearings/glades mixed with denser woodland.

## 9. Biomes & Structures `[LOCKED]`
- **Biome Strategy (`ADR-008`):** `v1.0.0` computes rich internal ecological IDs (`ALPINE_TUNDRA`, `FJORD`, `KARST_HIGHLAND`, `TEMPERATE_RAINFOREST`, `STEPPE`, `SALT_FLAT`, `VOLCANIC_CALDERA`, `WADI`, `GLACIER`, etc.) mapped via `BiomeMapper` onto all **53 naturally generating vanilla `1.21.1` Overworld biomes**. Underground biomes explicitly allocated (`deep_dark` under mountain massifs, `lush_caves` in humid zones, `dripstone_caves` in karst provinces, and deeply isolated `mushroom_fields` for `Deep Mycelial Sanctuary` per `ADR-018`). Verify **biome-specific vanilla mob spawns** (axolotls, pandas, goats, frogs, turtles, slimes, mooshrooms). Custom JSON biomes with `#minecraft:*` and `#c:*` tags deferred to `v1.2+` / Mod #2.
- **3-Tier Structure Policy (`ADR-011`):**
  1. Natural gently-sloped valleys, plateaus, and basins carved by presets.
  2. Mandatory vanilla **`Beardifier`** integration (`terrain_adaptation`).
  3. Category-based slope policy (underground structures ignore slope; mountain/point structures allowed with `Beardifier`; large flat settlements filter extreme cliffs via configurable tags; Ocean Monuments follow `ADR-022` Plateau Strategy).

## 10. Trees & Vegetation `[LOCKED baseline | OPEN details]`
- `[LOCKED]` Custom procedural trees **are included in `v1.0.0`**, built after core terrain milestones.
- `[LOCKED]` Must cover all **9 vanilla Overworld `1.21.1` wood types** (`oak`, `birch`, `spruce`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, plus `bamboo`; excludes Nether `crimson`/`warped` and `1.21.4+` `pale_oak`).
- `[LOCKED]` Safe `3x3` chunk decoration radius (C2ME & Distant Horizons safe), roots extending into slopes, latitude-aware treeline/snowline, bee hives near flowers.
- `[OPEN - Topic A]` Exact species list, crown growth algorithms, undergrowth, fallen logs, boulders, glade density ratios.

## 11. Caves & Speleogenesis `[LOCKED — ADR-018, ADR-019]`
Full equations, SDF normalization, fluid solver rules, safety guards, budgets, and micro-environment taxonomy live in **[`docs/CAVES_SPEC.md`](CAVES_SPEC.md)**. Key locked highlights:
- **8 speleological types**, **Palmer (1991) / Audra & Palmer (2011, 2013) 5 topologies** (hypogene `ramiform` trigger: anomalous rising-water / geothermal cooling gradient `>= 0.05 °C/m` vs. `~0.03 °C/m` background, or `H2S`), and **Dreybrodt (1990, 1996) / Dreybrodt & Gabrovšek (2002)** dissolution kinetics (~`5×` shorter breakthrough in tropical/moderate vs. arctic/alpine climates; multi-modal lognormal conduit widths).
- **5 bounded block-unit SDF profiles** (`phreatic ellipse` using singularity-free Quilez `k0*(k0-1)/k1` approx., `vadose keyhole/canyon`, `lava tube` with VFT viscosity vs. heuristic `20×` submarine quenching & `Carter 1992, 2014` Scaled Span skylights, `tilted fault fissure`, `breakdown dome` with conical talus + pillars/ledges) + **polynomial `smin`** + **anisotropic wall noise**.
- **Regional 3D Cave Graph + `LocalFluidSolver`** + sand/gravel arch protection + bed sealing + karst springs closing the surface <-> underground water loop.
- **15 categorized cave categories / 17 variants:** ~`55–65%` `[Background]` neutral rock, ~`25–35%` `[Common Ecosystem]`, ~`5–10%` `[Rare Wonder]` (all 17 variants explicitly tagged in `docs/CAVES_SPEC.md`, incl. Talus/Boulder caves & Paleokarst Breccia Pipes).
- **Three fungal/mycelial cave variants (`ADR-018`):** rare mob-free `Deep Mycelial Sanctuary` (`mushroom_fields` strictly inland at `Y <= surface - 20` and sealed from open surface canyons, sinkholes, and sea caves/oceans, with sparse `shroomlight` in giant mushroom caps plus a few lower clusters near sanctuary pools reaching light `>= 9` so mooshrooms spawn naturally) + two normally dangerous variants (`Saprotrophic Dark-Rot Cavern` inheriting surrounding non-peaceful biome, `Bioluminescent Spore & Root Grotto` on `lush_caves` with rare sparse `shroomlight` points).
- **Numerical survival/playability budgets (`ADR-019`):** subsurface void ratio measured per **`Level 1` (`1024×1024`) tile** over carved air+fluid volume in `Y = -250..surface-12` (`5–8%` crust, `10–14%` warm karst / `7–10%` cold karst, `4–7%` basalt, `8–12%` deep `-64..-250`; **`<= 16%` JUnit tile cap** — NOT per individual chunk; contrasted with ~`0.5–2.5%` real karst open porosity); colossal cathedrals **`1 per 1,500×1,500..2,200×2,200` blocks** (full cavity inside `Y = -64..-220` with `>= 45–60` blocks roof; *Sơn Đoòng* **`1 per 2,500×2,500..4,000×4,000`** beneath dry land / low-plateau karst `surface <= Y ~90–110` only); single uninterrupted vertical drop **`<= 60` blocks** (terraced ledges; cenotes lake-cushioned); mixed wall ore exposure balanced against vanilla.

## 12. Automated Testing, Diagnostics & Performance Targets `[LOCKED]`
Mandatory automated checks:
- **`JUnit 5` suite:** determinism, 16-thread stress, `double` precision far from origin, tile seams (incl. trunk river continuity across `Level 1` boundaries), river downhill monotonicity, safe spawn (`20 seeds x 4 presets`), **`Lone Island` biome/structure guarantees (`ADR-025`)**, river/lake bed sealing, **vanilla carver/aquifer/lava-lake disabling (`ADR-017`)**, compact tile channel bounds, tree `3x3` chunk bounds, ore rate balance vs. vanilla (incl. mixed wall ore rules), dry caves not flooded, **tile-level subsurface void ratio (`<= 16%` per `Level 1` `1024×1024` tile in `Y = -250..surface-12`)**, **`Deep Mycelial Sanctuary` / `mushroom_fields` surface isolation (`Y <= surface - 20`, sealed from canyons/sinkholes/sea caves/oceans, and `>= 9` light at sanctuary pool clearings)**, **biome mob-spawn assignment checks**, config migration & `MapCodec` snapshot / optional migration flag.
- **GitHub Actions CI** (`.github/workflows/ci.yml`, added with Gradle scaffold): public repo standard GitHub-hosted Linux runners are free and unmetered (`10 GB` cache/repo; `500 MB` artifact storage on Free accounts shared with private Packages — set **`retention-days: 7`** on uploaded PNG artifacts per `ADR-020`).
- **Standalone `core` CLI** outputting PNG diagnostics (`height`, `shaded_relief`, `plates_provinces`, `rivers_watersheds`, `climate`, `moisture_biomes`, horizontal cave slices at `Y = 32, -32, -120, -210`, vertical `slice.png`).
- **In-game commands:** `/ewg info` (player/admin read-out of elevation, temp `°C`, precip `mm/yr`, river discharge, water table, watershed, rock province — substitutes for *Chunkbase*) + `/ewg debug`, plus occasional `runServer` smoke test.
- **Performance Targets `[DRAFT — benchmark in Phase 4]`:** No speculative ms/chunk promises before prototype code exists; benchmark chunk generation time, GC pauses, and heap usage via **`spark` (dev-only)** vs. vanilla + `C2ME` on target hardware (`16 GB` RAM). Hard structural targets: `getBaseHeight()` performs zero 3D voxel eval; zero global cache locks; weight-based LRU cache default **`~256 MB` RAM** (`ADR-026`).

## 13. Open Topics (Before Coding — Aligned with `docs/PLAN_PRAC.md`)
- **`[OPEN - Topic A]`** Steps `0.3`–`0.4` — Trees & Vegetation *(Active next: `0.3`)*.
- **`[OPEN - Topic B]`** Step `0.5` — Oceans, Islands & Coasts.
- **`[OPEN - Topic C]`** Step `0.6` — Rivers, Lakes & Waterfalls.
- **`[OPEN - Topic D]`** Step `0.7` — Surface Soils, Talus, Glaciers & Rock Stratification.
- **`[OPEN - Topic E]`** Steps `0.8`–`0.9` — Exact Preset Parameter Tables (incl. **`clamped` vs. `periodic` climate beyond `Lone Island` edge** and Titan-inspired long-wavelength terrain smoothness tuning slider), `config/entitys_worldgen.json` schema, `com.entityexep.entitys_worldgen.api` Java contracts (incl. Mod #3 2D/regional fields), and optional-migration multi-version retention policy.
- **`[OPEN - Step 0.10]`** Final consistency review across all `docs/*` before switching `[OPEN]` to `[LOCKED]`.