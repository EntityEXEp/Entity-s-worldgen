# Changelog

All notable changes to **Entity's Worldgen** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- Design decisions `ADR-024`–`ADR-030`: *Vertigo* excluded (`DH 3.1.0-b+` incompatibility); `Lone Island` expanded to `9,000–11,000` diameter with one climate half-cycle & automated biome/structure guarantees; MB-weighted LRU tile cache (`~256 MB` default: `64 MB` L0 + `192 MB` L1) with compact `short`/`byte` packing; server-side core architecture; optional (never forced) world migration; rock/mineral fumaroles (no hidden `campfire` block entities); strengthened `<100`-line `AGENTS.md` AI rules.
- Lightweight read-only 2D/regional Mod #3 flood/hydrology/climate API baseline fields and `/ewg info` command specification.
- Scientific-honesty rules separating real-world physics/geology from survival/performance heuristics, `double` world-space noise/warp precision, and `Level 1` upstream drainage inheritance from `Level 0`.
- Planned: Transcribe archived AI chat definitions to finalize cave model (`ADR-019`), audit legacy `ADR-001`–`023`, and complete design topics A–E before coding.

### Changed
- Aligned `README.md` core ideology and `LICENSE` server wording with server-side optional-client architecture (`ADR-027`).
- Updated `Distant Horizons` target (`3.3.x–3.4.x`), `Trial Chambers` (`start_height -40..-20`, never starting inside `deep_dark`), `Stronghold Ring 1` theoretical outer reach (`~3,040`), `53 naturally generating` Overworld biomes, and `9 vanilla Overworld` wood types.

### Fixed
- Capped Ocean Monument plateaus at `Y = 24..38` (avoiding seafloor cutouts above `Y = 39` floor; top solid block `Y = 60`).
- Restricted deep lava cavities to `Y = -208..-255` (over solid bedrock `-256`, NOT flooding all deep caves) plus volcanic magma chambers and rare deep fault/dyke pockets (`-40..-208`); replaced random surface lava lakes with fissure vents, cinder cones, and rock/mineral fumaroles; explicitly noted disabling vanilla caves/carvers/aquifers/lava-lakes across proper biome/generator configs.
- Corrected `Dreybrodt & Gabrovšek (2002)` citation & wording, separated VFT melt viscosity from the heuristic submarine cooling multiplier, fixed `NoiseBasedChunkGenerator` typo, corrected `Level 0` / `Level 1` per-tile RAM math, and aligned `STATUS.md` / `PROJECT_SPEC.md` / `PLAN_PRAC.md`.

## [0.0.0-design] - 2026-12-24
### Added
- Initial project governance and documentation (`LICENSE`, `README.md`, `AGENTS.md`, `CONTRIBUTING.md`).
- Design checkpoint documents (`docs/PROJECT_SPEC.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, `docs/STATUS.md`, `docs/HANDOFF_PROMPT.md`, `docs/PLAN_PRAC.md`).
- Locked baseline decisions (`ADR-001` through `ADR-023`) for `1.21.1` (`NeoForge` -> `Fabric`), public repo rules, Option C Ocean Monuments, and short-session GitHub workflow.