# AGENTS.md — Entity's Worldgen

> Status: `0.0.0-design` (no Gradle project or source code yet). Read `docs/STATUS.md` first.

## Workflow Rules
- **One micro-step per AI session:** execute only the single active step listed in `docs/STATUS.md`, verify it, update `docs/STATUS.md`, then stop so the author can commit & push to GitHub.
- Respond to the author in **Polish**; write code, comments, config keys, and technical docs in **English** (`docs/PLAN_PRAC.md` stays in Polish).
- Output limit: **max 4 files per message**; put any **large file in its own separate message**. Use 4 backticks around Markdown files containing inner code blocks.
- Do NOT write code or rush design closure while topics in `docs/STATUS.md` are `[OPEN]` or `[PENDING]`.

## Engineering Rules
- Ideology: **maximum achievable geological & physical realism, playable in survival**, **100% vanilla MC 1.21.1 blocks** (NO 1.21.4+ features: `pale_oak`, `pale_garden`, `pale_moss`, `eyeblossom`).
- Keep `core` pure Java 21 (zero Minecraft/loader imports). No mandatory third-party runtime dependencies (`fabric-api` on Fabric only; `JUnit 5` test-only).
- Never commit secrets, tokens, or API keys (this repository is **public**).
- Verify Minecraft 1.21.1 / loader APIs and math claims instead of guessing.
- Update `docs/STATUS.md` and `docs/DECISIONS.md` whenever a decision is locked.

## Key References
- Current micro-task & active files: `docs/STATUS.md`
- Spec: `docs/PROJECT_SPEC.md`
- Architecture: `docs/ARCHITECTURE.md`
- Decisions: `docs/DECISIONS.md`