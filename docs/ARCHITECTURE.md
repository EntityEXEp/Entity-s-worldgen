# Entity's Worldgen — Architecture Blueprint

> Status: **Design Phase** (`0.0.0-design`). Module boundaries and invariants are locked unless superseded by an ADR in `docs/DECISIONS.md`.

## 1. Multi-Loader Repository Structure
Planned layout (based on `MultiLoader-Template` + `ModDevGradle` Vanilla-mode for `common`, with `Stonecutter` evaluated later for `1.21.11` / `26.x`):

```text
Entity-s-worldgen/
├── core/         # Pure Java 21 — ZERO Minecraft/loader dependencies (+ PNG CLI & JUnit 5)
├── common/       # Thin MC adapter: ChunkGenerator, BiomeSource, MapCodec, Beardifier, ID wrapper
├── neoforge/     # NeoForge 1.21.1 bootstrap, registries, commands
├── fabric/       # Fabric 1.21.1 bootstrap, registries, commands (uses fabric-api)
└── docs/         # Spec, architecture, ADRs, status, handoff, Polish work plan
```

### Hard Dependency & Concurrency Rules
1. `core` MUST compile and run tests with **zero Minecraft imports** (JDK 21 only; `JUnit 5` strictly in `testImplementation`).
2. `com.entityexep.entitys_worldgen.api` exposes **read-only physical-unit interfaces** so addons, Mod #2, Mod #3, and Distant Horizons integrations never depend on internal engine classes.
3. Isolate `ResourceLocation` (1.21.1) / `Identifier` (1.21.11+) behind a single small wrapper in `common`.
4. All randomness MUST be pure/deterministic from `(seed, x, y, z, salt)` — never global `Random`, never mutable shared state across threads (C2ME safe).
5. **Dual-seed domain warping rule:** Always use two independent noise seeds/channels for X and Z warp axes to prevent diagonal `<1,1>` stretching.

## 2. Three-Level Hierarchical Generation Pipeline

### Level 0 — Continental, Climate & Macro Registry Tile
- Coarse resolution (~`128` blocks/cell; e.g., `64x64` core = `8192x8192` blocks + large halo margin e.g. `~4096` blocks).
- Memory footprint: ~`64 KB` per `128x128` float array (`256` cached tiles ≈ `~16 MB` RAM).
- Computes:
  - Tectonic plates (Warped Voronoi, crust type, thickness, velocity vector, convergent/divergent/shear boundary type), mantle hotspots.
  - Oceanic bathymetry (shelf `Y = 42..62`, slope, abyssal plain `Y = -20..20`, broad `Y = 24..42` monument plateaus/ridges/seamounts, trenches `Y = -60..-120`, island arcs).
  - `Lone Island` explicit radial falloff around `(0, 0)` (diameter `6,000–7,200` blocks) so no extra continents appear beyond the island.
  - Warped latitude bands (`~16–20k` cycle), 3-cell zonal winds, moisture advection with ocean/land evaporation, Clausius-Clapeyron orographic rainout & rain shadows.
  - Primary watersheds, Priority-Flood drainage & D8 routing.
  - Macro site registration in `GeologicalFeatureRegistry` (complex craters `D = 250–900`, major volcanoes, hydrothermal belts, island arcs).

### Level 1 — Regional Geomorphology & Cave Graph Tile
- Medium resolution (~`16` blocks/cell; e.g., `64x64` core = `1024x1024` blocks + `~512` halo).
- Thread-safe per-tile cache (`ConcurrentHashMap` / fine-grained per-tile compute lock — **never** a global lock).
- Computes:
  - Stream Power incision + mandatory Hillslope Diffusion:
    `dz/dt = U - K * A^m * S^n + D * laplacian(z)` (`m/n ≈ 0.40–0.45`, diffusion active to avoid singular ridge spikes).
  - Thermal/talus slippage (angle of repose).
  - Simple craters (`D = 40–150`), volcanic cones, fjords, secondary tributaries, Hack's Law (`A ∝ l^1.67`), hydraulic geometry width/depth, Manning-inspired flow vector `(flowX, flowZ, speed)`, lowland meandering splines.
  - Static `waterTable` + `soilMoisture`.
  - `[PENDING ADR-019]` Deterministic 3D Cave Graph indexed into chunk spatial-hash buckets (checks ~`5–20` nearby segments per chunk).

### Level 2 — Chunk `16x16` Voxel Synthesis (+ Analytical Sub-16 Details)
- Fast `getBaseHeight()` / `getBaseColumn()` queries **Level 0/1 directly** (zero 3D voxel generation).
- Voxel density/SDF evaluated on a coarse 3D grid (e.g., `4x4x4` or `4x8x4`) with trilinear interpolation; skips empty air sections above chunk max terrain height.
- Analytical sub-16 overlay sharpens narrow river beds (`4–8` blocks), waterfalls, crater rims, sea stacks, cenote openings, and lava tube arches.
- Applies:
  - 3D rock provinces & folded strata (uplifted in mountains).
  - `[PENDING ADR-019]` Cave carving via `smin` + anisotropic wall noise + `LocalFluidSolver`.
  - Vanilla `Beardifier` (`terrain_adaptation`) integration.
  - Surface stratification by slope, altitude, latitude, `soilMoisture`, and rock province.
  - Bed sealing (`4–5` blocks solid rock/clay under riverbeds/lakes/oceans).
  - Deep lava floor strictly at `Y = -208..-256`; bedrock at `-256..-251`.
  - Underground biomes, survival-balanced elongated ore veins & province motherlodes, procedural trees (all 9 vanilla 1.21.1 wood types, strictly within `3x3` chunk safe boundary), vanilla features & structures.

## 3. Critical Phase 4 Verification Items (Inspect Decompiled MC 1.21.1 Source)
Do NOT guess these from memory — verify directly when building `common`:
1. **`ChunkGenerator` vs `NoiseBasedChunkGenerator`:** check compatibility with companion mods doing `instanceof NoiseBasedChunkGenerator` or `RandomState` checks.
2. **Worker-thread delegation in `fillFromNoise`:** custom `ChunkGenerator` is NOT automatically parallelized; mirror vanilla `NoiseChunkGenerator`'s pattern safely.
3. **`MapCodec` & `Beardifier` signatures** on MC 1.21.1 NeoForge/Fabric.
4. **Ocean Monument Option C enforcement:** vanilla `OceanMonumentStructure` checks `deep_ocean` (16-block square) + aquatic (29-block square), NOT seafloor depth — implement the cleanest low-impact check keeping monuments on `Y = 24..42` plateaus without breaking *YUNG's Better Ocean Monuments* or Explorer Maps.
5. **Nether portal scan latency** across `logical_height = 1280` + early smoke test with *C2ME*, *Distant Horizons*, *Create*, *Lithium*, and *FerriteCore* (`ADR-023`).

## 4. Public API Contract (Draft — Signatures `[OPEN - Topic E]`)
Package: `com.entityexep.entitys_worldgen.api`  
Read-only physical fields planned:
- `elevationBlocks`, `slopeDegrees`, `continentality`
- `temperatureCelsius`, `precipitationMm`, `windX`, `windZ`
- `soilMoisture`, `waterTableY`
- `riverFlowX`, `riverFlowZ`, `riverSpeedMs`, `riverOrder`
- `rockProvince`, `plateType`
- `ecosystemId`, `caveBiomeId`
- `geologicalFeatureSites` (`GEOTHERMAL_VENT`, `HYDROTHERMAL_VENT`, `IMPACT_CRATER`, `VOLCANO`, `ATOLL`, `CENOTE`)

## 5. Persistence, Config & Public CI
- Global config: `config/entitys_worldgen.json` (shared across NeoForge & Fabric) with `configSchemaVersion` and non-destructive migration (fill missing defaults without wiping user edits).
- Per-world lock: immutable snapshot + `generatorVersion` + `schemaVersion` stored in `ChunkGenerator` `MapCodec` inside `level.dat`. Zero custom sync packets needed.
- CI (`.github/workflows/ci.yml`, added with Gradle scaffold): runs build + full `JUnit 5` suite on free, unmetered public GitHub-hosted Linux runners (`500 MB` artifacts, `10 GB` cache). Heavy soak tests remain manual / scheduled.