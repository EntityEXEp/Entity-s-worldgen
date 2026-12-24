# Entity's Worldgen — Architecture Blueprint

> Status: **Design Phase** (`0.0.0-design`). Module boundaries and invariants are locked unless superseded by an ADR in `docs/DECISIONS.md`.  
> Legacy `ADR-001`–`ADR-023` checked by AI against the archived transcript; author explicitly verified mountain heights ASL, fungal cave variants (`ADR-018`), and full `v1.0.0` scope (`2026-12-24`).  
> Roadmap step IDs refer to [`docs/PLAN_PRAC.md`](PLAN_PRAC.md). Full cave equations, SDF profiles, fluid solver rules, and micro-environments live in [`docs/CAVES_SPEC.md`](CAVES_SPEC.md).

## 1. Multi-Loader Repository Structure
Planned layout (based on `MultiLoader-Template` + `ModDevGradle` Vanilla-mode for `common`, `ModDevGradle` for `neoforge`, `Fabric Loom` for `fabric`; `Stonecutter` evaluated later for `1.21.11` / `26.x`):

```text
Entity-s-worldgen/
├── core/         # Pure Java 21 — ZERO Minecraft/loader dependencies (+ PNG CLI & JUnit 5)
├── common/       # Thin MC adapter: ChunkGenerator, BiomeSource, MapCodec, Beardifier, ID wrapper
├── neoforge/     # NeoForge 1.21.1 bootstrap, registries, commands
├── fabric/       # Fabric 1.21.1 bootstrap, registries, commands (uses fabric-api)
└── docs/         # Spec, caves spec, architecture, ADRs, status, handoff, Polish work plan
```

### Hard Dependency, Precision & Concurrency Rules
1. `core` MUST compile and run tests with **zero Minecraft/loader imports** (no `BlockPos`, `Vec3`, etc.; JDK 21 only; `JUnit 5` strictly `testImplementation`; `spark` strictly dev/test-only profiler — `ADR-003`).
2. `com.entityexep.entitys_worldgen.api` exposes **lightweight read-only 2D/regional physical-unit interfaces** so addons, Mod #2, Mod #3, and Distant Horizons integrations never depend on internal engine classes. Do **not** allocate heavy unused 3D voxel arrays or dead simulation loops (`ADR-009`).
3. **Server-side core (`ADR-027`):** core generation lives in `core` + `common` server code; optional client features must stay strictly isolated so they are never required to join a Mod #1 server.
4. Isolate `ResourceLocation` (`1.21.1`) / `Identifier` (`1.21.11+`) behind a single small wrapper in `common` (`ADR-015`).
5. **Coordinate precision (`ADR-007`):** Always evaluate world-space `(X, Z)` coordinates for noise and warping in **`double`** before converting local offsets, preventing far-from-origin `float` rounding artifacts. *(Note: this does NOT conflict with storing bounded output values like slope `0–90°`, temperature, or elevation `-256..2031` in `float`/`short`/`byte` tile arrays.)*
6. All randomness MUST be pure/deterministic from `(seed, x, y, z, salt)` — never global `Random`, never mutable shared state across threads (C2ME safe).
7. **Dual-seed domain warping rule (`ADR-016`):** Always use two independent noise seeds/channels for X and Z warp axes to prevent diagonal `<1,1>` stretching.

## 2. Three-Level Hierarchical Generation Pipeline

### Cache Memory Architecture (`ADR-026`)
- Use a **weight-based LRU tile cache budgeted in MB** (never a fixed tile count assuming only 10 float layers), with **compact `short` (`2 B`) / `byte` (`1 B`) packing** for bounded channels where precision permits.
- Default budget: **`~256 MB` RAM** (`64 MB` Level 0 + `192 MB` Level 1; configurable e.g. `128 MB` low-RAM / `512 MB` pregen/DH — roughly `2.5–3.1%` of an `8–10 GB` modpack heap).
- Memory sanity note: `128×128` floats = `64 KB` **per single float layer** (NOT per whole multi-channel tile). Uncompressed multi-channel tiles cost ~`1.06–1.08 MB`/tile (see verified per-level breakdowns below). Benchmark exact byte footprint, GC pauses, and effective tile counts in Phase 4 via `spark` (dev-only).

### Level 0 — Continental, Climate & Macro Registry Tile
- Coarse resolution (~`128` blocks/cell; `64×64` core = `8192×8192` blocks + `32`-cell halo each side ≈ `4096` blocks -> `128×128` array).
- Default LRU budget: **`~64 MB` RAM** (`~21` channels: `16×4 B + 5×1 B` = **`1,104 KB` / `1.08 MB` per tile** uncompressed; `64` tiles would take `69.0 MB` raw, so inside `~64 MB` with ~`14 MB` overhead expect **`~46` uncompressed tiles**, covering `>3,000 km²`, or more with compact packing).
- Computes:
  - Tectonic plates (Warped Voronoi, crust type, thickness, velocity vector, convergent/divergent/shear boundary type & stress), mantle hotspots, plus **long-wavelength vs. short-wavelength terrain smoothness tuning parameter** (Titan/Earth comparative planetology insight for long-river continuity vs. rugged ranges `[OPEN - Topic E]`).
  - Oceanic bathymetry (`ADR-022`: shelf `Y = 42..62`, slope, abyssal plain `Y = -20..20`, broad **`Y = 24..38`** monument plateaus/ridges/seamounts capped below `Y = 39` monument floor, trenches `Y = -60..-120`, island arcs).
  - **`Lone Island` (`ADR-025`):** explicit radial falloff around `(0, 0)` for diameter **`9,000–11,000`** blocks (radius `4,500–5,500`) + outer islet ring (incl. isolated `mushroom_fields` & atolls), so no second continent spawns outside.
  - Warped latitude bands (`double` coords; `~16–20k` full cycle on global presets, **one pole-to-equator half-cycle `8,000–10,000`** on `Lone Island`; `clamped` vs. `periodic` behavior beyond island edge `[OPEN - Topic E]`), 3-cell zonal winds, moisture advection with ocean/land evaporation, `evapotranspirationMm`, Clausius-Clapeyron-inspired orographic lift/rainout & rain shadows.
  - Primary watersheds (`watershedId`), Priority-Flood drainage, D8 routing, and **upstream `drainageArea` boundary conditions passed down to Level 1**.
  - Macro site registration in `GeologicalFeatureRegistry` (complex craters `D = 250–900`, major volcanoes, hydrothermal belts, island arcs).

### Level 1 — Regional Geomorphology & Cave Graph Tile
- Medium resolution (~`16` blocks/cell; `64×64` core = `1024×1024` blocks + `32`-cell halo each side ≈ `512` blocks -> `128×128` array).
- Default LRU budget: **`~192 MB` RAM** (leaving `~32 MB` headroom for cave graph spatial-hash buckets & overhead -> `~160 MB` for tile arrays).
  - Uncompressed (`~20` channels: `16×4 B + 4×1 B` = **`1,088 KB` / `1.06 MB` per tile**): **`~150` tiles (`~157 km²`)**.
  - Realistically packed (`4×4 B` for `elevation`, `waterTableY`, `drainageArea`, `watershedId` + `12×2 B` + `4×1 B` = **`704 KB` per tile**): **`~232` tiles (`~243 km²`)**. Verify real counts in Phase 4 with `spark`.
- Thread-safe per-tile cache (`ConcurrentHashMap` / fine-grained per-tile compute lock — **never** a global lock).
- Computes:
  - **Upstream drainage inheritance (`ADR-007`):** inherits upstream `drainageArea` / boundary flux from **`Level 0`** because a `~512`-block halo alone cannot capture continental trunk catchments.
  - **Grid-based parallel erosion (NEVER sequential particle/droplet erosion across tile seams):** Stream Power incision + mandatory Hillslope Diffusion:
    `dz/dt = U - K * A^m * S^n + D * laplacian(z)` (`m/n ≈ 0.40–0.45`, diffusion active to avoid singular ridge spikes).
  - Thermal/talus slippage (angle of repose).
  - Simple craters (`D = 40–150`), volcanic cones, fissure vents, cinder cones, fjords, secondary tributaries, Hack's Law (`A ∝ l^1.67`), hydraulic geometry width/depth, Manning-inspired flow vector `(flowX, flowZ, speed)`, lowland meandering splines.
  - Static `waterTable`, static `soilMoisture`, and lightweight **Mod #3 2D/regional fields**: `channelBedY`, `bankfullY` (floodplain), `riverWidth`, `floodRisk`, `soilPermeability`, `waterBodyType`, `watershedId`, `drainageArea`.
  - **3D Cave Graph (`ADR-019`, [`docs/CAVES_SPEC.md`](CAVES_SPEC.md)):** deterministic regional cave graph (Dreybrodt kinetics, Palmer 5 topologies, multi-level water zones, karst springs) indexed into chunk spatial-hash buckets (checks ~`5–20` nearby segments per chunk).

### Level 2 — Chunk `16×16` Voxel Synthesis (+ Analytical Sub-16 Details)
- Fast `getBaseHeight()` / `getBaseColumn()` queries **Level 0/1 directly** (zero 3D voxel generation).
- **Explicit vanilla overrides (`ADR-017`):** verify and disable vanilla noise caves, carvers (`cave`, `canyon`), aquifers, `lake_water`, `lake_lava_surface`, and `lake_lava_underground` across the proper biome JSON / generator configs (do not assume all reside solely in `ChunkGenerator`).
- Voxel density/SDF evaluated on a coarse 3D grid (e.g., `4×4×4` or `4×8×4`) with trilinear interpolation; skips empty air sections above chunk max terrain height.
- Analytical sub-16 overlay sharpens narrow river beds (`4–8` blocks), waterfalls, crater rims, sea stacks, cenote openings, and lava tube arches.
- Applies:
  - 3D rock provinces & folded strata (uplifted in mountains).
  - **Cave carving (`ADR-019`, [`docs/CAVES_SPEC.md`](CAVES_SPEC.md)):** 5 bounded block-unit SDF cross-sections (singularity-free Quilez `k0*(k0-1)/k1` ellipse approx.) blended via polynomial `smin` + anisotropic wall noise + `LocalFluidSolver` + sand/gravel roof arch protection.
  - Vanilla `Beardifier` (`terrain_adaptation`) integration.
  - Surface stratification by slope, altitude, latitude, `soilMoisture`, and rock province (`powder_snow` alpine/glacial & rare glacial-cave niches only).
  - Bed sealing (`4–5` blocks solid rock/clay under riverbeds/lakes/oceans).
  - **Lava & bedrock (`ADR-017`, `ADR-029`):** lava **only** in selected lowest deep cavities/fissures at **`Y = -208..-255`** (over solid bedrock `-256`, mingling around tapered `-255..-251`; regular tectonic/karst cathedrals keep floors `>= -207`, while rare *Magmatic Abyss* cathedrals extending into `-208..-220` may cradle a bottom lava lake), active volcanic magma chambers/craters, rare deep fault/dyke pockets (`Y = -40..-208`) for survival Nether-portal access, and vanilla `ruined_portal`; rock/mineral fumaroles use `magma_block` + mineral deposits + `soul_sand` in hot water pools (**zero hidden `campfire` block entities**). Bedrock at `-256..-251` (6 layers inclusive, tapered; `-256` solid).
  - All **53 naturally generating** vanilla `1.21.1` Overworld biomes mapped cleanly via `BiomeMapper` (`ADR-008`), underground biomes (`deep_dark`, `lush_caves`, `dripstone_caves`), plus **`4×4×4` biome isolation (`ADR-018`)**: `Deep Mycelial Sanctuary` (`minecraft:mushroom_fields`) MUST stay strictly inland at `Y <= surface - 20` and sealed from open surface canyons, sinkholes, and sea caves/oceans (preventing `4×4×4` biome bleed onto surface grass/meadows and ocean `drowned` intrusion), with **sparse `shroomlight` accents inside giant mushroom caps plus a few lower clusters near sanctuary pools reaching light `>= 9` on adjacent `mycelium` so mooshrooms spawn naturally**; `Saprotrophic Dark-Rot Cavern` inherits surrounding non-peaceful biome; `Bioluminescent Spore & Root Grotto` maps to `lush_caves` with rare sparse `shroomlight` points.
  - Survival-balanced elongated ore veins & province motherlodes (with mixed cave-wall exposure per `ADR-019`), procedural trees (all **9 vanilla Overworld `1.21.1` wood types**, strictly within `3×3` chunk safe boundary; no `pale_oak`, no Nether `crimson`/`warped`), vanilla features & structures.

## 3. Critical Phase 4 Verification Items (Inspect Decompiled MC `1.21.1` Source & Live Tests)
Do NOT guess these from memory — verify directly when building `common`:
1. **`ChunkGenerator` vs `NoiseBasedChunkGenerator`:** check compatibility with companion mods doing `instanceof NoiseBasedChunkGenerator` or `RandomState` checks.
2. **Worker-thread delegation in `fillFromNoise`:** custom `ChunkGenerator` is NOT automatically parallelized; mirror vanilla `NoiseBasedChunkGenerator`'s pattern safely.
3. **`MapCodec` & `Beardifier` signatures** on MC `1.21.1` NeoForge/Fabric.
4. **Ocean Monument Plateau Strategy (`ADR-022`):** vanilla `OceanMonumentStructure` checks `deep_ocean` (16-block square) + aquatic (29-block square), NOT seafloor depth — verify `#minecraft:has_structure/ocean_monument` and keep `deep_ocean` on abyssal plains (`Y = -20..20`). Determine whether enforcing `Y = 24..38` plateaus (monument floor `Y = 39`, spawn volume `Y = 39–61`, top solid block `Y = 60`) can be done cleanly via custom structure check / placement hook without stripping `deep_ocean` (or, if needed, a tiny surgical structure-only Mixin — `ADR-009` restricts *water-physics* Mixins), preserving *YUNG's Better Ocean Monuments* and Explorer Maps.
5. **Server-side / vanilla-client join test (`ADR-027`):** verify exact `neoforge.mods.toml` / `fabric.mod.json` flags (note: `fabric` module implementation itself is Phase 9) against official loader docs and confirm whether a vanilla client joins a dedicated NeoForge `1.21.1` server running our custom `ChunkGenerator` codec cleanly.
6. **Vanilla feature/carver disabling (`ADR-017`):** verify the exact split between `noise_settings` / `ChunkGenerator` and biome JSONs for disabling noise caves, aquifers, carvers (`cave`/`canyon`), `lake_water`, and `lake_lava_*`.
7. **Distant Horizons (`3.3.x–3.4.x`) checks:** full-chunks LOD generation on tall heights + `getBlockState()` Y-position validation (`±1M` bounds) + optional Java 21 `-XX:+UseZGC -XX:+ZGenerational` GC pause benchmark. ***Vertigo* is excluded (`ADR-024`).**
8. **Temperature mods (*Cold Sweat, Tough As Nails, Serene Seasons*):** verify altitude-cooling curves on `Y = 400–900+` peaks.
9. **Nether portal scan latency** across `logical_height = 1280` + early smoke test with *C2ME*, *Distant Horizons*, *Create*, *Lithium*, and *FerriteCore* + **`spark` (dev-only) CPU/RAM/GC profiling** (`ADR-023`).

## 4. Public API Contract (Draft — Signatures `[OPEN - Topic E]`)
Package: `com.entityexep.entitys_worldgen.api`  
Lightweight read-only 2D/regional physical fields planned (zero heavy unused 3D arrays — `ADR-009`):
- Terrain & tectonics: `elevationBlocks`, `slopeDegrees`, `continentality`, `rockProvince`, `plateType`
- Climate & atmosphere: `temperatureCelsius`, `precipitationMm`, `evapotranspirationMm`, `windX`, `windZ`, `orographicLift`
- Soil & groundwater (static in `v1.0.0`): `soilMoisture`, `soilPermeability`, `waterTableY`, `waterBodyType`
- Rivers & Mod #3 flood baseline: `watershedId`, `drainageAreaM2`, `riverFlowX`, `riverFlowZ`, `riverSpeedMs`, `riverOrder`, `riverWidth`, `channelBedY`, `bankfullY`, `floodRisk`
- Ecology & geology: `ecosystemId`, `caveBiomeId`, `geologicalFeatureSites` (e.g., `GEOTHERMAL_VENT`, `HYDROTHERMAL_VENT`, `IMPACT_CRATER`, `VOLCANO`, `FISSURE_VENT`, `FUMAROLE`, `CINDER_CONE`, `ATOLL`, `CENOTE`, `KARST_SPRING` — full enum `[OPEN - Topic E]`)

## 5. Persistence, Config, Commands & Public CI
- Global config: `config/entitys_worldgen.json` (shared across NeoForge & Fabric) with `configSchemaVersion`, non-destructive migration (fill missing defaults without wiping user edits), and configurable cache RAM budget (default `~256 MB`, `ADR-026`).
- Per-world lock (`ADR-010`, `ADR-028`): immutable snapshot + `generatorVersion` + `schemaVersion` stored in `ChunkGenerator` `MapCodec` inside `level.dat`. Existing worlds stay pinned to their saved `generatorVersion` by default; **optional, never forced** migration warns and recommends a backup. *(Multi-version retention policy `[OPEN - Topic E]`.)*
- In-game commands: `/ewg info` (player/admin terrain/climate/hydrology readout) + `/ewg debug`.
- CI (`.github/workflows/ci.yml`, added with Gradle scaffold): runs build + full `JUnit 5` suite on free, unmetered standard public GitHub-hosted Linux runners (`10 GB` cache/repo; `500 MB` artifact storage on Free accounts shared with private Packages — set **`retention-days: 7`** on uploaded PNG artifacts per `ADR-020`). Heavy soak tests remain manual / scheduled.