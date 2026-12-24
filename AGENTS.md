# AGENTS.md — Entity's Worldgen

> Status: `0.0.0-design` (no Gradle project or source code yet). Read `docs/STATUS.md` first.

## Always
- Execute **only the single active step** in `docs/STATUS.md`, then stop so the author can commit & push.
- Respond to the author in **Polish**; write code, comments, config keys, and technical docs in **English** (`docs/PLAN_PRAC.md` stays in Polish).
- Always output **complete files** (never diffs or partial snippets), **max 4 files per message**; put any **large file in its own separate message**. Use 4 backticks around Markdown files containing inner code blocks.
- **Verify before deciding:** check MC `1.21.1` / loader APIs, mod incompatibilities, and scientific/math claims online (or in decompiled source) instead of guessing from memory.
- **Scientific honesty:** clearly distinguish real-world physics/geology from gameplay or performance heuristics.
- Start each task (and every **3–5 messages** in long chats) with a **1-line rules check** confirming `Ask First / Never` boundaries.
- Keep `core` pure Java 21 (zero MC/loader imports; `double` world-space coords for noise/warp). Zero mandatory third-party runtime deps (`fabric-api` on Fabric only; `JUnit 5` test-only).
- Respect dev environment: **Windows 11, VS Code, GitHub Desktop, 16 GB RAM** (Gradle ≤ `3 GB`, dev MC ≤ `4 GB`).
- Update `docs/STATUS.md` and `docs/DECISIONS.md` whenever a decision is locked.

## Ask First
- **No rushing:** before outputting rewritten/complete files, briefly explain in plain Polish *what* you plan to change and *why*, and wait for explicit author approval.
- Anything involving **taste, balance, vision, ideology, or ambiguity** — ask first instead of deciding for the author. Explain technical jargon simply.
- Any new dependency, config schema break, or change to public API / `v1.0.0` scope.

## Never
- Never write code or rush design closure while topics in `docs/STATUS.md` are `[OPEN]` or `[PENDING]`.
- Never invent missing lists, formulas, or author choices — mark them `[OPEN]` / `[PENDING]` and ask.
- Never use MC `1.21.4+` features (`pale_oak`, `pale_garden`, `pale_moss`, `eyeblossom`).
- Never commit secrets, tokens, or API keys (this repository is **public**).
- Never add or recommend *Vertigo* (excluded from supported/target mods; officially incompatible with `DH 3.1.0-b+`).

## Core Ideology
**Maximum achievable geological and physical realism, playable and well-optimized for survival**, **100% vanilla MC `1.21.1` blocks**, server-side core with optional client features, ready via lightweight read-only 2D/regional data for future Mod #3 (climate, weather, floods) and temperature mods.

## Key References
- Checkpoint & active task: `docs/STATUS.md`
- Spec: `docs/PROJECT_SPEC.md`
- Caves spec: `docs/CAVES_SPEC.md`
- Architecture: `docs/ARCHITECTURE.md`
- Decisions: `docs/DECISIONS.md`
- Polish micro-task roadmap: `docs/PLAN_PRAC.md`