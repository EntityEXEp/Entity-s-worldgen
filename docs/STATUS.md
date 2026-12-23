# Project Status Checkpoint

- **Date:** `2026-12-24`
- **Version:** `0.0.0-design` (no code written yet)
- **Phase:** Phase 0 — Complete Design (NO coding until `[PENDING]` and `[OPEN]` topics are closed)
- **Repository:** `https://github.com/EntityEXEp/Entity-s-worldgen` (**public**, ARR)

## Active Micro-Task (1 Step Only)
- **Task:** Review and finalize **`ADR-019` (Cave Math & Speleogenesis Model)** — decide on cathedral rarity, vertical shaft depths, wall ore visibility, and void ratio budget.
- **Active Files (read only these):** `docs/PROJECT_SPEC.md` (Section 11), `docs/DECISIONS.md` (`ADR-019`).

## Locked Summary
- Identity, ARR license, `CONTRIBUTING.md`, `CHANGELOG.md`, `AGENTS.md`, public repo safety rules (`ADR-020`).
- Multi-loader (`core`/`common`/`neoforge`/`fabric`), zero mandatory third-party runtime deps, `1.21.1 NeoForge -> 1.21.1 Fabric -> 1.21.11 -> 26.x -> optional 1.20.1`.
- Height `-256..1023` (parameterized), 4 presets (`Continents`, `Archipelago`, `Lone Island` 6,000–7,200 dia., `Highland`), `configSchemaVersion` + `MapCodec` snapshot.
- 3-level tile hierarchy (`Level 0` 128m, `Level 1` 16m, `Level 2` voxel + sub-16 overlay), climate physics, hydrology, bed sealing, Option A no live water physics.
- Option C Ocean Monuments (`ADR-022`), early Phase 4 compatibility test (`ADR-023`), all agreed geological landmarks + 9-wood procedural trees in `v1.0.0`, all vanilla 1.21.1 biomes, `Beardifier`, JUnit 5 + PNG CLI + public GitHub Actions CI.
- Short-session micro-task workflow (`ADR-021`).

## Open Queue (After `ADR-019`)
1. **Topic A:** Trees & Vegetation
2. **Topic B:** Oceans, Islands & Coasts
3. **Topic C:** Rivers, Lakes & Waterfalls
4. **Topic D:** Surface Soils, Talus, Glaciers & Rock Stratification
5. **Topic E:** Preset Tables, `config/entitys_worldgen.json` schema, and Public API signatures
6. **Phase 1 Setup:** JDK 21 + VS Code + MultiLoader Gradle scaffold + `.github/workflows/ci.yml`