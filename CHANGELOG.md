# Changelog

All notable changes to **Entity's Worldgen** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- `docs/CAVES_SPEC.md` and locked `ADR-019` (hybrid cave engine: 8 speleological types, Palmer 5 topologies, Dreybrodt kinetics, 5 bounded block-unit SDF profiles, polynomial `smin`, anisotropic wall noise, Carter `Scaled Span` skylights, `LocalFluidSolver`, 15 categorized micro-environments / 17 variants tagged Background/Common/Rare, tile-level subsurface void ratio `<= 16%` JUnit cap over `Y = -250..surface-12` including deep zone `8–12%`, colossal cathedrals per area grid, single-drop vertical shaft limits, and mixed wall ore exposure rules).
- Revised `ADR-018` to define 3 fungal/mycelial cave variants: rare mob-free `Deep Mycelial Sanctuary` (`minecraft:mushroom_fields` isolated inland at `Y <= surface - 20` and sealed from open canyons, sinkholes, and sea caves/oceans, with sparse `shroomlight` in caps plus lower pool clusters reaching light `>= 9` for mooshrooms) plus 2 normally dangerous fungal cave types (including rare sparse `shroomlight` points in `Bioluminescent Spore & Root Grotto`).
- Design decisions `ADR-024`–`ADR-030`: *Vertigo* excluded (`DH 3.1.0-b+` incompatibility); `Lone Island` expanded to `9,000–11,000` diameter with one climate half-cycle & automated biome/structure guarantees; MB-weighted LRU tile cache (`~256 MB` default: `64 MB` L0 + `192 MB` L1) with compact `short`/`byte` packing; server-side core architecture; optional (never forced) world migration; rock/mineral fumaroles (no hidden `campfire` block entities); strengthened `<100`-line `AGENTS.md` AI rules.
- Lightweight read-only 2D/regional Mod #3 flood/hydrology/climate API baseline fields and `/ewg info` command specification.
- Scientific-honesty rules separating real-world physics/geology from survival/performance heuristics, `double` world-space noise/warp precision, `Level 1` upstream drainage inheritance + grid-based parallel erosion (rejecting droplet across tile seams), and long-wavelength terrain smoothness tuning note.
- Archived-transcript audit recovery: clarified `400–512` / `900+` mountain peaks as blocks above sea level, added `1.21.11` `Environment Attributes`, Java 21 `-XX:+UseZGC -XX:+ZGenerational` DH testing tip, and biome-mob spawn verification.
- Planned: Complete design topics A–E before coding (next step: `0.3` Topic A.1 Trees & Vegetation).

### Changed
- Aligned `README.md` core ideology and `LICENSE` server wording with server-side optional-client architecture (`ADR-027`).
- Updated `Distant Horizons` target (`3.3.x–3.4.x`), `Trial Chambers` (`start_height -40..-20`, never starting inside `deep_dark`), `Stronghold Ring 1` theoretical outer reach (`~3,040`), `53 naturally generating` Overworld biomes, and `9 vanilla Overworld` wood types.

### Fixed
- Replaced singularity-prone ellipse SDF (`f / |grad f|`) with bounded Quilez gradient normalization (`k0 * (k0 - 1) / k1`, returning `-min(r_x, r_y)` near center) and normalized all cave SDF equations to block distance units for `smin` compatibility.
- Clarified cathedral vertical bounds (`Y = -64..-220` full cavity with `>= 45–60` blocks roof; *Sơn Đoòng* restricted to dry land / low-plateau karst, never under oceans/rivers/lakes), tile-level (`1024x1024`) vs. chunk-level void-ratio evaluation, and explicit rarity tags across all 15/17 cave micro-environments.
- Corrected hypogene thermal threshold (`>= 0.05 °C/m` rising-water / geothermal cooling gradient vs. `~0.03 °C/m` normal background per Palmer 1991, replacing `> 0.01 °C/m`), updated `Audra & Palmer (2011, 2013)` and `Carter (1992, 2014)` citations.
- Capped Ocean Monument plateaus at `Y = 24..38` (avoiding seafloor cutouts above `Y = 39` floor; top solid block `Y = 60`).
- Restricted deep lava cavities to `Y = -208..-255` (over solid bedrock `-256`, NOT flooding all deep caves) plus volcanic magma chambers and rare deep fault/dyke pockets (`-40..-208`); replaced random surface lava lakes with fissure vents, cinder cones, and rock/mineral fumaroles; explicitly noted disabling vanilla caves/carvers/aquifers/lava-lakes across proper biome/generator configs.
- Corrected `Dreybrodt & Gabrovšek (2002)` citation & wording, separated VFT melt viscosity from the heuristic submarine cooling multiplier, fixed `NoiseBasedChunkGenerator` typo, corrected `Level 0` / `Level 1` per-tile RAM math, and aligned `STATUS.md` / `PROJECT_SPEC.md` / `PLAN_PRAC.md`.

## [0.0.0-design] - 2026-12-24
### Added
- Initial project governance and documentation (`LICENSE`, `README.md`, `AGENTS.md`, `CONTRIBUTING.md`).
- Design checkpoint documents (`docs/PROJECT_SPEC.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, `docs/STATUS.md`, `docs/HANDOFF_PROMPT.md`, `docs/PLAN_PRAC.md`).
- Locked baseline decisions (`ADR-001` through `ADR-023`) for `1.21.1` (`NeoForge` -> `Fabric`), public repo rules, Option C Ocean Monuments, and short-session GitHub workflow.