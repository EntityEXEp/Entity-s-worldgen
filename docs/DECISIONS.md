# Architecture Decision Records (ADRs)

| ID | Date | Status | Decision | Rationale |
|---|---|---|---|---|
| ADR-001 | 2026-12-24 | Accepted | Separate Mod #1 (worldgen, vanilla 1.21.1 blocks), Mod #2 (blocks/biomes), Mod #3 (clouds/weather/live hydrology/geysers) | Controls complexity, preserves shader/Create compatibility, keeps v1.0.0 achievable |
| ADR-002 | 2026-12-24 | Accepted | Multi-loader layout: pure-Java `core` + thin `common` + `neoforge` + `fabric` (no Architectury) | Easy prototyping outside MC (PNG CLI + JUnit), minimal rewrite for 1.21.11 / 26.x / Fabric |
| ADR-003 | 2026-12-24 | Accepted | Zero mandatory third-party runtime dependencies (`fabric-api` on Fabric only; `JUnit 5` test-only) | Cleaner ARR licensing, fewer breakages across MC updates |
| ADR-004 | 2026-12-24 | Accepted | License: All Rights Reserved adapted from `Entity's Dash & Dodge`, `Prior Releases` removed | Matches author's existing brand and licensing model |
| ADR-005 | 2026-12-24 | Accepted | Default height `Y = -256..1023` (`1280`, 80 sections), parameterized; `Extreme (-256..2031)` deferred | Balances rare massive peaks & deep caves with 16 GB RAM, lighting, DH, and disk size |
| ADR-006 | 2026-12-24 | Accepted | Override `minecraft:overworld` via `WorldPreset` (never custom dimension ID) | Many mods hardcode `minecraft:overworld` |
| ADR-007 | 2026-12-24 | Accepted | 3-level hierarchical tile pipeline with halo margins (`Level 0` 128m -> `Level 1` 16m -> `Level 2` voxel + sub-16 overlay) | Eliminates continent/river/rain-shadow seams while preserving small landforms; fast `getBaseHeight()` |
| ADR-008 | 2026-12-24 | Accepted | Vanilla 1.21.1 Overworld biomes in v1.0.0 (none disabled) mapped from rich internal ecosystem IDs | Full mod compatibility & safe world removal; future upgrade path to custom JSON + `#c:` tags |
| ADR-009 | 2026-12-24 | Accepted | No live directional water physics / Mixins in v1.0.0; expose flow vector field in API | Prevents TPS/Create breakage & allows *Streams Reflowing*/*Dynamic Waters* compatibility |
| ADR-010 | 2026-12-24 | Accepted | Persist per-world preset/settings snapshot + `generatorVersion` in `ChunkGenerator` `MapCodec` (`level.dat`); `configSchemaVersion` in global JSON | Global config edits never corrupt existing worlds with chunk cliffs; non-destructive migrations |
| ADR-011 | 2026-12-24 | Accepted | 3-tier structure policy with mandatory vanilla `Beardifier` integration | Preserves Ancient Cities & mountain structures while preventing floating villages |
| ADR-012 | 2026-12-24 | Accepted | All agreed geological landmarks + 9-wood procedural trees included in `v1.0.0`, built incrementally as `0.x.0` plugins | Author prefers complete v1.0.0; phased milestones reduce risk |
| ADR-013 | 2026-12-24 | Accepted | Mandatory automated tests (JUnit 5 + PNG/slice CLI + GitHub Actions CI) | Author does not want to launch MC for every verification |
| ADR-014 | 2026-12-24 | Accepted | Use `soul_sand` for rising underwater hydrothermal/hot-spring bubbles (not campfires/magma) | Campfires extinguish underwater; magma pulls entities downward |
| ADR-015 | 2026-12-24 | Accepted | Isolate `ResourceLocation` / `Identifier` behind a helper wrapper in `common` | 1.21.11 renames `ResourceLocation` -> `Identifier` |
| ADR-016 | 2026-12-24 | Accepted | Dual-seed domain warping mandatory for all coordinate warps | Prevents `<1,1>` diagonal stretching artifact |
| ADR-017 | 2026-12-24 | Accepted | Deep lava floor restricted to `Y = -208..-256`; no random surface lava in forests/plains; `powder_snow` alpine/glacial only | Geological consistency + fair survival gameplay |
| ADR-018 | 2026-12-24 | Accepted | Fungal/mycelial caves remain normally dangerous (no artificial mob-free cave biome) | Aligns with realism ideology; surface `mushroom_fields` stays vanilla |
| ADR-019 | 2026-12-24 | Proposed | Hybrid cave engine: regional 3D cave graph + Dreybrodt/Palmer rules + SDF/`smin` + `LocalFluidSolver` + 13+ cave micro-environments | Pending final author confirmation before locking |
| ADR-020 | 2026-12-24 | Accepted | Repository visibility is **public** (`CONTRIBUTING.md`, ARR notice, secrets in `.gitignore`, unmetered Linux GitHub Actions runners) | Author switched repo to public; prevents accidental secret leaks & reflects free public CI |
| ADR-021 | 2026-12-24 | Accepted | Short-session AI workflow: max 4 files/message (large files alone), 4-backtick outer fence for inner code blocks, micro-tasks in `PLAN_PRAC.md`, 1 step/session | Prevents Markdown breakage, context bloat, and token waste |
| ADR-022 | 2026-12-24 | Accepted | Ocean Monument **Option C**: deep abyssal ocean (`Y = -20..20`) & trenches (`-60..-120`); vanilla monuments remain at `Y = 39–61` targeting broad `Y = 24..42` plateaus/ridges | Preserves ocean realism AND vanilla/YUNG compatibility without Mixins; exact placement hook verified in Phase 4 |
| ADR-023 | 2026-12-24 | Accepted | Run compatibility smoke test (*C2ME, DH, Create, Lithium, FerriteCore*, Nether portal latency) in **Phase 4 (`0.4.0`)** | Catches thread-safety, `NoiseBasedChunkGenerator`, and portal-lag issues months earlier |