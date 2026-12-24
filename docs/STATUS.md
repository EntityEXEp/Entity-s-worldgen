# Project Status Checkpoint

- **Date:** `2026-12-24`
- **Version:** `0.0.0-design` (no code written yet)
- **Phase:** Phase 0 — Complete Design (NO coding until `[OPEN]` topics `A–E` are closed)
- **Repository:** `https://github.com/EntityEXEp/Entity-s-worldgen` (**public**, ARR)
- **Roadmap:** [`docs/PLAN_PRAC.md`](PLAN_PRAC.md) (step IDs `0.0`–`0.10`, then Phases `1`–`9`)

## Active Micro-Task (1 Step Only)
- **Task (`0.3` — Topic A.1: Trees & Vegetation):** Define species taxonomy, crown growth algorithms, biome mapping, and climate/altitude thresholds (treeline/snowline) for all **9 vanilla Overworld `1.21.1` wood types** (`oak`, `birch`, `spruce`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, plus `bamboo`; NO `pale_oak` or Nether woods), respecting `3x3` chunk safety and `Lone Island` 9-wood guarantees.
- **Active Files (read only these):** `docs/PROJECT_SPEC.md` (Sections 6, 7, 10), `docs/ARCHITECTURE.md` (Section 2 Level 2 — `3x3` chunk bounds), `docs/PLAN_PRAC.md` (Step `0.3`).

## Locked Summary
- Identity, ARR license (`LICENSE` clarified for optional clients on servers), `CONTRIBUTING.md`, `CHANGELOG.md`, `<100`-line `AGENTS.md` (`ADR-030`), public repo safety & CI artifact `retention-days: 7` (`ADR-020`).
- Multi-loader (`core`/`common`/`neoforge`/`fabric`), server-side core with optional client features (`ADR-027`), zero mandatory third-party runtime deps, `1.21.1 NeoForge -> 1.21.1 Fabric -> 1.21.11 (Environment Attributes + Identifier) -> 26.x -> optional 1.20.1`.
- Height `-256..1023` (parameterized; typical peaks ~`400–512` blocks ASL, rare giants ~`900+` ASL), 4 presets (`Continents`, `Archipelago`, **`Lone Island` 9,000–11,000 dia. with one climate half-cycle & survival/biome test guarantees** — `ADR-025`, `Highland`), `configSchemaVersion` + `MapCodec` snapshot + **optional (never forced)** world migration (`ADR-028`).
- 3-level tile hierarchy (`Level 0` 128m, `Level 1` 16m with **grid-based parallel erosion** & upstream `A` inherited from `Level 0`, `Level 2` voxel + sub-16 overlay), `double` world-space coords for noise/warp, **weight-based LRU cache in MB** (default **`~256 MB` RAM**: `64 MB` L0 + `192 MB` L1) with compact `short`/`byte` packing (`ADR-026`).
- Climate physics, static groundwater/hydrology in `v1.0.0`, rich read-only 2D/regional Mod #3 flood/hydrology/climate API baseline (no heavy unused 3D arrays or dead loops), bed sealing, no live water physics / water-physics Mixins (`ADR-009`).
- **Caves & Speleogenesis (`ADR-018`, `ADR-019`, [`docs/CAVES_SPEC.md`](CAVES_SPEC.md)):** 8 speleological types, Palmer 5 topologies (`>= 0.05 °C/m` rising-water / geothermal cooling gradient vs. `~0.03 °C/m` background, or H2S), Dreybrodt & Gabrovšek (2002), 5 bounded block-unit SDF profiles (Quilez `k0*(k0-1)/k1` ellipse approx.) + `smin` + anisotropic wall noise, Carter (1992, 2014) Scaled Span skylights, `LocalFluidSolver`, 15 categorized micro-environments / 17 variants (Background/Common/Rare) incl. 3 fungal variants (`Deep Mycelial Sanctuary` mob-free via `mushroom_fields` strictly inland at `Y <= surface - 20` & sealed from open canyons/sinkholes/sea caves, with sparse `shroomlight` in caps + a few lower pool clusters reaching light `>= 9` for mooshrooms; plus 2 dangerous variants, incl. rare sparse `shroomlight` points in `Spore & Root Grotto`), subsurface void ratio (`5–8%` crust, `10–14%` warm karst, `7–10%` cold karst, `4–7%` basalt, `8–12%` deep `-64..-250`; **`<= 16%` JUnit cap per `Level 1` `1024x1024` tile**, NOT per single chunk), cathedrals `1 per 1,500x1,500 to 2,200x2,200` blocks (`Y = -64..-220` full cavity; *Sơn Đoòng* `1 per 2,500x2,500 to 4,000x4,000` under land/low-plateau karst only), single uninterrupted vertical drop `<= 60` blocks (terraced ledges; cenotes lake-cushioned), mixed wall ore exposure.
- Lava restricted to volcanic magma chambers, rare deep fault/dyke pockets (`Y = -40..-208`), selected lowest cavities/fissures at `Y = -208..-255` (over solid bedrock `-256`), and `ruined_portal`; random surface lava lakes replaced by fissure vents, cinder cones, and rock/mineral fumaroles with `soul_sand` pools (**no hidden `campfire` block entities** — `ADR-029`); vanilla noise caves/carvers/aquifers/lava-lakes explicitly disabled (`ADR-017`).
- Ocean Monument Plateau Strategy (`ADR-022`, `Y = 24..38`), *Vertigo* excluded (`ADR-024`), early Phase 4 compatibility & `spark` (dev-only) profiling test (`ADR-023` + Java 21 `-XX:+UseZGC -XX:+ZGenerational` note for DH milestone tests), all agreed geological landmarks + 9-Overworld-wood procedural trees in `v1.0.0`, all **53 naturally generating** vanilla 1.21.1 Overworld biomes (incl. biome mob-spawn checks), `Beardifier`, JUnit 5 + PNG CLI + public GitHub Actions CI, `/ewg info`.
- Legacy `ADR-001`–`023` checked against archived transcript (author verified mountain heights ASL, `ADR-018`, and full `v1.0.0` scope); short-session micro-task workflow (`ADR-021`).

## Open Queue (Remaining Phase 0 Design Steps)
1. **`0.3`–`0.4` Topic A:** Trees & Vegetation *(Active next: `0.3`)*
2. **`0.5` Topic B:** Oceans, Islands & Coasts
3. **`0.6` Topic C:** Rivers, Lakes & Waterfalls
4. **`0.7` Topic D:** Surface Soils, Talus, Glaciers & Rock Stratification
5. **`0.8`–`0.9` Topic E:** Preset Tables (incl. `clamped` vs. `periodic` climate beyond `Lone Island` edge & Titan-inspired long-wavelength terrain smoothness slider), `config/entitys_worldgen.json` schema, Public API signatures, and exact optional-migration multi-version retention policy
6. **`0.10` Final doc consistency review** before locking Phase 0
7. **Phase 1 Setup:** JDK 21 + VS Code + MultiLoader Gradle scaffold + `.github/workflows/ci.yml`
