# Project Status Checkpoint

- **Date:** `2026-12-24`
- **Version:** `0.0.0-design` (no code written yet)
- **Phase:** Phase 0 — Complete Design (NO coding until `[PENDING]` and `[OPEN]` topics are closed)
- **Repository:** `https://github.com/EntityEXEp/Entity-s-worldgen` (**public**, ARR)
- **Roadmap:** [`docs/PLAN_PRAC.md`](PLAN_PRAC.md) (step IDs `0.0`–`0.10`, then Phases `1`–`9`)

## Active Micro-Task (1 Step Only)
- **Task (`0.2`):** Receive author's archived AI conversation, extract missing cave/design math & definitions (`5` SDF cross-section formulas matching names in `PLAN_PRAC.md` `6.3`, `4` eco zones, `13+` micro-environments, `LocalFluidSolver`), verify physical vs. heuristic labels, and finalize **`ADR-019`**.
- **Audit Note:** Author has **not yet individually re-audited** legacy `ADR-001`–`ADR-023` entries; do not assume unreviewed details are permanently frozen until checked alongside the archived chat.
- **Active Files (read only these):** `docs/PROJECT_SPEC.md` (Section 11), `docs/DECISIONS.md` (`ADR-019`), `docs/PLAN_PRAC.md` (Step `0.2`).

## Locked Summary
- Identity, ARR license (`LICENSE` clarified for optional clients on servers), `CONTRIBUTING.md`, `CHANGELOG.md`, `<100`-line `AGENTS.md` (`Always / Ask First / Never`, complete files only, no rushing, online verification, 1-line check every 3–5 messages, Windows 11 / 16 GB RAM guardrails — `ADR-030`), public repo safety & CI artifact retention (`ADR-020`).
- Multi-loader (`core`/`common`/`neoforge`/`fabric`), server-side core with optional client features (`ADR-027`), zero mandatory third-party runtime deps, `1.21.1 NeoForge -> 1.21.1 Fabric -> 1.21.11 -> 26.x -> optional 1.20.1`.
- Height `-256..1023` (parameterized), 4 presets (`Continents`, `Archipelago`, **`Lone Island` 9,000–11,000 dia. with one climate half-cycle & survival/biome test guarantees** — `ADR-025`, `Highland`), `configSchemaVersion` + `MapCodec` snapshot + **optional (never forced)** world migration (`ADR-028`).
- 3-level tile hierarchy (`Level 0` 128m, `Level 1` 16m inheriting upstream `A` from `Level 0`, `Level 2` voxel + sub-16 overlay), `double` world-space coords for noise/warp, **weight-based LRU cache in MB** (default **`~256 MB` RAM**: `64 MB` L0 + `192 MB` L1, configurable `128–512+ MB`) with compact `short`/`byte` packing for bounded tile channels (`ADR-026`).
- Climate physics, static groundwater/hydrology in `v1.0.0`, rich read-only 2D/regional Mod #3 flood/hydrology/climate API baseline (no heavy unused 3D arrays or dead loops), bed sealing, no live water physics / water-physics Mixins (`ADR-009`).
- Lava restricted to volcanic magma chambers, rare deep fault/dyke pockets (`Y = -40..-208`), selected lowest cavities/fissures at **`Y = -208..-255`** (over solid bedrock `-256`; NOT flooding all deep caves), and `ruined_portal`; random surface lava lakes replaced by fissure vents, cinder cones, and rock/mineral fumaroles with `soul_sand` pools (**no hidden `campfire` block entities** — `ADR-029`); vanilla noise caves/carvers/aquifers/lava-lakes explicitly disabled across the proper biome/generator configs (`ADR-017`).
- Ocean Monument Plateau Strategy (`ADR-022`: plateaus `Y = 24..38`, floor `Y = 39`, spawn volume `Y = 39–61`, top solid block `Y = 60`; keep `deep_ocean` on abyssal plains), *Vertigo* excluded (`ADR-024`), early Phase 4 compatibility & `spark` (dev-only) profiling test (`ADR-023` incl. temperature mods & vanilla-client join check), all agreed geological landmarks + 9-Overworld-wood procedural trees in `v1.0.0`, all **53 naturally generating** vanilla 1.21.1 Overworld biomes, `Beardifier`, JUnit 5 + PNG CLI + public GitHub Actions CI, `/ewg info`.
- Short-session micro-task workflow (`ADR-021`).

## Open Queue (After `0.2` / `ADR-019`)
1. Audit legacy `ADR-001`–`023` entries alongside archived chat notes.
2. `0.3`–`0.4` **Topic A:** Trees & Vegetation
3. `0.5` **Topic B:** Oceans, Islands & Coasts
4. `0.6` **Topic C:** Rivers, Lakes & Waterfalls
5. `0.7` **Topic D:** Surface Soils, Talus, Glaciers & Rock Stratification
6. `0.8`–`0.9` **Topic E:** Preset Tables (incl. `clamped` vs. `periodic` climate beyond `Lone Island` edge & peak height ASL vs. absolute Y), `config/entitys_worldgen.json` schema, Public API signatures, and exact optional-migration multi-version retention policy
7. `0.10` Final doc consistency review before locking Phase 0
8. **Phase 1 Setup:** JDK 21 + VS Code + MultiLoader Gradle scaffold + `.github/workflows/ci.yml`