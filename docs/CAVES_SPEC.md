# Entity's Worldgen — Caves & Speleogenesis Specification

> Status: **`[LOCKED]`** (`ADR-018`, `ADR-019`)  
> Last Updated: `2026-12-24`  
> Target: **100% vanilla MC `1.21.1` blocks** (NO `1.21.4+` features such as `pale_moss` or `eyeblossom`).  
> **Ideology & Honesty Rule:** Grounded in real speleological equations while explicitly separating natural physics from survival/performance heuristics (for example, `5–14%` playability void budget vs. `~0.5–2.5%` natural karst open conduit porosity, and VFT melt viscosity vs. the heuristic submarine cooling multiplier).

---

## 1. Eight Speleological Cave Types
1. **Karst Dissolution Caves:** Horizontal bedding-plane galleries, dome rooms, vertical shafts, speleothems, and cenotes in carbonate provinces (limestone/`calcite`).
2. **Lava Tubes:** Long gently sloping arched tubes inside fluid basaltic *pahoehoe* lava flows (NOT explosive ash cones). Geometry profile built in Phase 6 (`6.3`); volcano slopes and submarine quenching linked in Phase 7 (`7.2`).
3. **Tectonic Fault Fissures:** Tall, narrow, dipping planar fractures along plate boundaries and deep `Y = -64..-255` zones with protective stepped ledges.
4. **Underground Rivers & Phreatic Conduits:** Subsurface boat-navigable river tunnels with a consistent water surface below a dry ceiling, terminating at siphons, waterfalls, or surface karst springs.
5. **Sea Caves & Blue Holes:** Wave-cut coastal cliff caves around sea level (`Y ≈ 60..72`) and rare deep flooded vertical shafts inside reefs/atolls — strictly isolated so they never flood inland dry caves.
6. **Glacial Ice Caves:** Sub-glacial tunnels and halls carved inside `packed_ice` / `blue_ice` beneath thick polar glaciers and alpine ice caps.
7. **Desert Overhangs & Rock Alcoves:** Dry, wide cliff shelters in sandstone and badlands (zero random water).
8. **Deep Magmatic-Basalt Chambers (`Y = -160..-255`):** Dark basalt/blackstone/deepslate caverns with pillars, deep ore veins, and selected lowest lava cavities at `Y = -208..-255` over solid bedrock `-256` (NOT flooding all deep caves — `ADR-017`).

---

## 2. Karst Kinetics & Conduit Widths
*(Dreybrodt 1990, 1996; Dreybrodt & Gabrovšek 2002)*

- **Two-Stage Carbonate Dissolution:**
  - Far from saturation (1st-order): `R1 = k1 * (1 - c / c_eq)`
  - Near saturation (nonlinear 4th-order): `R4 = k4 * (1 - c / c_eq)^4`
- **Turbulent Breakthrough:** Once a fracture exceeds critical aperture and transitions to turbulent flow, enlargement accelerates by orders of magnitude.
- **Climate Factor:** Under otherwise identical geological conditions, breakthrough times in **tropical and moderate climates are ~`5×` shorter than in arctic/alpine climates** (`Dreybrodt & Gabrovšek 2002`), aided by higher soil biogenic `pCO₂`, runoff, and mixing corrosion. Warm humid karst provinces therefore generate wider, deeper, better-connected caves than cold or arid provinces.
- **Width Distribution:** Passage radii follow a **multi-modal lognormal distribution** (thin initial fractures, medium feeder passages, rare wide master trunks) rather than uniform Gaussian noise.

---

## 3. Five Network Topologies
*(Palmer 1991; Audra & Palmer 2011, 2013)*

Selected from rock province, fracturing, recharge mode, and flow-to-path-length ratio (`Q/L`):
1. **`Branchwork`:** Point recharge through surface sinkholes + moderate `Q/L` -> dendritic converging tributaries feeding master conduits that exit at **valley/riverbank karst springs** (closing the surface <-> subsurface hydrologic loop).
2. **`Network Maze`:** High `Q/L` (floodwater/mixing) in tectonically fractured rock -> angular grid-like intersecting corridors along joint sets.
3. **`Anastomotic Maze`:** High `Q/L` along gently dipping sedimentary bedding planes -> flat, braided looping passages.
4. **`Spongework`:** High `Q/L` in porous limestones and reefs -> irregular interconnected pocket clusters.
5. **`Ramiform` (Hypogenic):** Rising thermal mineral waters or `H2S` driven from below when **rising-water / geothermal cooling gradient `>= 0.05 °C/m` (significantly above normal `~0.03 °C/m` continental background, per Palmer 1991 p. 18)** or `H2S` is present -> multi-level domes and radiating side chambers (*Lechuguilla*-type).

---

## 4. Vertical & Ecological Zonation

### Four Ecological Zones (From Surface Entrance Inward)
1. **Entrance Zone:** Sunlight penetration, grass, talus, vines, moss, roots, fallen leaves.
2. **Twilight Zone:** Indirect dim light, ferns, moss, wet rock, first `glow_lichen`.
3. **Transition Zone:** Complete darkness, deep tree roots descending from above, wet clay, early speleothems.
4. **Deep Zone:** Constant temperature, high humidity, crystal chambers, colossal breakdown cathedrals, rare ecosystems.

### Three Water Zones (Relative to Level 1 Static `waterTable`)
1. **Vadose (above `waterTable`):** Vertical shafts, canyons, small floor streams carved by downward gravity flow.
2. **Epiphreatic (fluctuation band):** Looping water-table passages, wet gravel, clay, seasonal pools, cascades.
3. **Phreatic (below `waterTable`):** Smooth pressurized elliptical tubes and siphons — **flooded only where `LocalFluidSolver` and rock sealing allow**.
- **Multi-Tier Stacking:** Older dry phreatic/epiphreatic upper levels sit above active lower vadose/underground-river levels, linked by stepped vertical shafts.

---

## 5. Block-Unit SDF Cross-Sections, `smin` & Physics vs. Heuristics

### Block-Unit Normalization Invariant
All 5 SDF profiles MUST return **bounded signed distance in blocks** (`< 0` inside cavity, `> 0` in rock, `0` on wall) so junction blending via `smin` and `4×4×4` trilinear interpolation behave smoothly without center singularities or unit distortion.

1. **Phreatic Ellipse (bounded Quilez gradient normalization):**
   - Let `k0 = sqrt((u / r_x)^2 + (v / r_y)^2)` and `k1 = sqrt((u / r_x^2)^2 + (v / r_y^2)^2)`
   - `d_ellipse(u, v) = (k1 < eps) ? -min(r_x, r_y) : max(k0 * (k0 - 1.0) / k1, -min(r_x, r_y))`
   - Avoids dividing by zero near the passage center `(0, 0)`, clamps the tiny internal center ripple cleanly to `-min(r_x, r_y)`, and returns accurate block distances near walls. Supports gentle vertical phreatic loops (shallower in younger/lower tiers).
2. **Vadose Keyhole / Canyon:**
   - `d_keyhole(u, v) = smin(d_ellipse_top(u, v), d_slot_bottom(u, v), k_profile)` (smooth blend prevents voxel stair-stepping between upper phreatic tube and lower incised canyon slot).
3. **Lava Tube (general arched profile in Phase 6; volcano & cooling hooks in Phase 7):**
   - Flat solidified floor + arched roof + narrow high-lava wall benches (`d_tube` in blocks), strictly inside fluid basaltic *pahoehoe* provinces.
   - **Physics vs. heuristic separation:** Vogel–Fulcher–Tammann (`log10(mu) = A + B / (T - C)`) models silicate melt **viscosity** vs. temperature, *not* cooling rate. Submarine termination uses a **heuristic `~20×` submarine cooling multiplier** (representing rapid boiling/convective quenching into pillow lavas) so tubes halt at coastlines rather than running beneath deep oceans.
   - **Skylights:** Roof openings occur only where roof thickness falls below arch stability limits inspired by **Carter (1992, 2014) Scaled Span**.
4. **Tilted Fault Fissure:**
   - `d_fissure(p) = |(p - p0) . n_hat| - w(y, s)` where `n_hat` is a unit normal vector inclined at dip angle `alpha_dip`, and `w(y, s)` is half-width in blocks that **smoothly tapers `w(y, s) -> 0` toward segment ends** (preventing blunt razor-cut terminations; with stepped ledges along tall segments).
5. **Breakdown Dome / Colossal Cathedral:**
   - Compressive arched dome (`d_dome` in blocks) paired with a **conical breakdown talus mound** directly beneath the ceiling apex, plus mandatory rock pillars and side shelves/ledges for safe navigation.

### Junction Blending & Wall Anisotropy
- **Polynomial `smin`:**
  `smin(a, b, k) = min(a, b) - max(k - |a - b|, 0)^2 / (4 * k)`
- **Anisotropic Wall Noise:** Stretched horizontally along sedimentary bedding planes (limestone/sandstone), stretched vertically along fractures (fault zones).

---

## 6. Regional Graph, `LocalFluidSolver`, Safety Guards & Budgets

- **Regional 3D Cave Graph (`Level 1`):** Deterministic graph (Voronoi/Delaunay fracture networks for `network`/`branchwork`, routed from surface sinkholes to valley/riverbank karst springs), indexed into per-chunk spatial-hash buckets (~`5–20` segments checked per chunk on coarse `4×4×4` or `4×8×4` grid with trilinear interpolation; empty air above terrain skipped).
- **`LocalFluidSolver`:** Determines per-system water/lava level from `waterTable`, climate, and rock sealing — prevents vanilla's bug where every cavity below `Y = 63` floods globally.
- **Safety & Realism Guards:**
  - **Bed Sealing (`ADR-007`):** Minimum `4–5` blocks solid rock/clay below riverbeds, lakes, and ocean floors (breached only by explicit sea caves, blue holes, and cenotes).
  - **Sand/Gravel Roof Guard:** Solid sandstone/stone arch beneath deserts and beaches prevents 5,000-block sand collapses when mining.
  - **Dripstone Condition:** `pointed_dripstone` spawns ONLY where `(carbonate rock) AND (vadose air) AND (dripping water above roof)`. Zero stalactites in dry lava tubes.
  - **Minimum Playability Width:** Main traversable routes maintain radius `r >= 1.8–2.5` blocks (~`3.5–5` blocks wide); narrow blind cracks may drop to `r = 1.0–1.5`.
  - **Flat-Plain Preservation:** Surface openings are rarer on flat plains/meadows (protecting bases & *Create* rail corridors) and more dramatic on cliffs, canyons, and karst sinkholes.
  - **Vanilla Override (`ADR-017`):** Vanilla noise caves, carvers (`cave`, `canyon`), aquifers, `lake_water`, `lake_lava_surface`, and `lake_lava_underground` are explicitly disabled across the proper biome/generator configs.

### Locked Numerical Budgets (`ADR-019`)
1. **Subsurface Void Ratio Target (survival/performance compromise vs. `~0.5–2.5%` real karst open porosity):**
   Measured at the **`Level 1` tile level (`1024×1024` core)** — NOT per individual `16×16` chunk, because a single chunk inside a colossal cathedral locally exceeds `20%` — as carved cave volume (`air + underground cave fluids`) relative to subsurface rock between `Y = -250` and `surface - 12`:
   - Regular continental / granite / sedimentary crust: **`5–8%`**
   - Warm/humid karst: **`10–14%`** (cold/dry karst: **`7–10%`**)
   - Basalt/volcanic provinces: **`4–7%`**
   - Deep tectonic & magmatic zone (`Y = -64..-250`): **`8–12%`** (blended smoothly with province rules)
   - **Hard JUnit upper bound per `Level 1` (`1024×1024`) tile:** **`<= 16%`**
2. **Colossal Cathedrals (`40–80` blocks high × `100+` blocks wide):**
   - Deep tectonic/karst cathedrals: **`1` per `1,500×1,500` to `2,200×2,200` blocks**, with the **full cavity inside `Y = -64..-220`** (both floor and ceiling apex `<= -64`) and **`>= 45–60` blocks** solid rock above vault apex (protecting abyssal oceans and `Ancient City` `Y = -51`). Regular tectonic/karst cathedrals keep floors `>= -207`; rare *Magmatic Abyss* cathedrals extending into `-208..-220` may cradle a bottom lava lake.
   - *Sơn Đoòng* Vault (sunlit collapse skylight): **`1` per `2,500×2,500` to `4,000×4,000` blocks** at `Y = -20..50`, strictly beneath **warm or temperate humid continental karst valleys / basins / low plateaus (`surface <= Y ~90–110`; NEVER beneath oceans, rivers, lakes, towering peaks, polar glaciers/tundra, or hyper-arid deserts)**, with terraced jungle collapse ledges so access respects the single-drop `<= 60` block limit. *(Cold collapses form snowy sinkholes/cenotes instead.)*
3. **Vertical Shafts (*Pit Caves*):**
   - Surface-to-tier-1 entrance shafts: **`15–40` blocks**
   - Inter-tier shafts: **`18–45` blocks** with stepped ledges
   - **Single uninterrupted vertical drop:** **`<= 60` blocks** (deeper systems break via intermediate cascades/ledges; **cenotes** always have deep water cushions at bottom)
   - Clear surface rim indicators (exposed rock/talus/moss or inflowing stream; no hidden grass pit-traps).
4. **Wall Ore Exposure (Mixed Model):**
   - Common ores (`coal`, `copper`, `iron`): naturally visible on cave walls.
   - Precious baseline ores (`gold`, `redstone`, `lapis`, `diamond`): partial air-exposure discard similar to vanilla so colossal halls do not inflate survival progression.
   - Geological reward: **tectonic fault fissures & paleokarst breccia pipes** visibly expose rich ore veins along walls, while `JUnit` keeps total per-chunk ore averages balanced against vanilla.

---

## 7. Underground Micro-Environments (`15` Categories / `17` Variants)

- **Global Distribution:** ~`55–65%` **`[Background]`** neutral provincial rock, ~`25–35%` **`[Common Ecosystem]`**, ~`5–10%` **`[Rare Wonder]`**.
- **Lighting Philosophy:** Subtle atmospheric accents only (`glow_lichen` light `7`, sparse `glow_berries`, deep lava, skylights, amethyst, and rare `shroomlight` strictly per `ADR-018`) — never flooded with bright light.

1. **Neutral Provincial Rock Caves** **`[Background]`** (`55–65%`; inherits background biome; granite, andesite, diorite, sandstone, limestone, shale, deepslate).
2. ***Sơn Đoòng* Sunlit Jungle Vault** **`[Rare Wonder]`** (`lush_caves`; warm/temperate humid inland/low-plateau skylight collapse over underground river, jungle trees, moss, vines, azaleas — never under polar glaciers, tundra, hyper-arid deserts, or surface water).
3. **Lush Moss & Aquifer Grotto** **`[Common Ecosystem]`** (`lush_caves`; humid regions: moss, `spore_blossom`, `big_dripleaf`, `small_dripleaf`, `glow_berries`, clay terraces, shallow pools).
4. **Karst Speleothem Cathedral** **`[Common Ecosystem]`** (`dripstone_caves`; carbonate + vadose + dripping roof: `calcite`, `tuff`, `dripstone_block`, `pointed_dripstone` columns, calm pools).
5. **Giant Crystal Cavern (*Naica*-inspired)** **`[Rare Wonder]`** (strictly deep hot geothermal/limestone zones ONLY; diagonal beams of `calcite`, `diorite`, `amethyst_block`, `budding_amethyst`, `amethyst_cluster` — NO glass or `smooth_quartz`; warm shallow pools).
6. **Glowworm Grotto (*Waitomo*-inspired)** **`[Rare Wonder]`** (`lush_caves`; dark quiet river hall, ceiling speckled with `glow_lichen` + sparse short `cave_vines`).
7. **Fungal / Mycelial Variants (`ADR-018`):**
   - **7a. Deep Mycelial Sanctuary** **`[Rare Wonder]`** (**mob-free** via `minecraft:mushroom_fields`; strictly inland **`Y <= surface - 20`** AND sealed from open surface canyons, sinkholes, and sea caves/oceans so `4×4×4` biome cubes never bleed onto surface grass and ocean `drowned` cannot swim in; `mycelium`, giant mushrooms, **sparse `shroomlight` accents inside giant mushroom caps plus a few lower clusters near sanctuary pools reaching light `>= 9` on adjacent `mycelium` so mooshrooms can spawn naturally**, subtle `glow_lichen`, calm pools; note MC mechanic caveat: vanilla spawners inside structures still function, and if a sanctuary connects directly to an ordinary dark cavern, mobs from that neighbor may still wander in on foot near connecting tunnels).
   - **7b. Saprotrophic Dark-Rot Cavern** **`[Common Ecosystem]`** (**normally dangerous**; inherits surrounding non-peaceful Overworld/underground biome — never `mushroom_fields`; under humid forests/swamps/peat: `mud`, `coarse_dirt`, `rooted_dirt`, patches of `mycelium`, hanging ceiling roots, mushrooms).
   - **7c. Bioluminescent Spore & Root Grotto** **`[Common Ecosystem]`** (**normally dangerous**; `lush_caves`; moss, `spore_blossom`, dense ceiling roots, mushrooms, `glow_lichen`, **plus rare sparse `shroomlight` accents** near underground streams).
8. **Glacial Ice Cathedral** **`[Common Ecosystem]`** (under polar glaciers/ice caps; `packed_ice`, `blue_ice`, ice columns, snow drifts with `powder_snow` restricted to rare niches, frozen lakes).
9. **Sulfur / Thermal Hypogene Cave (*Lechuguilla*-inspired)** **`[Rare Wonder]`** (volcanic/fault hypogene zones; `tuff`, `calcite`, yellow/ochre terracotta, rare `magma_block`, bubbling `soul_sand` pools per `ADR-014`, `ramiform` domes).
10. **Basalt Column Sea Grotto (*Fingal's Cave*-inspired)** **`[Rare Wonder]`** (volcanic sea cliffs; vertical `basalt` columns, ocean entrance).
11. **Fossil & Ancient Shale Vault** **`[Rare Wonder]`** (deep sedimentary ancient seafloors; `deepslate`, `mud`, `tuff`, coal seams, rare `bone_block` wall formations).
12. **Deep Dark Tectonic Vault** **`[Common Ecosystem]`** (`deep_dark` under mountain massifs/cratons; `sculk`, pillars, shelves, `Ancient City` `Y = -51` compatible).
13. **Magmatic Abyss (`Y = -160..-255`)** **`[Common Ecosystem]`** (`blackstone`, `basalt`, `deepslate`, `obsidian`, rare `crying_obsidian` veins, pillars, deep ore veins, selected lowest lava cavities/fissures at `Y = -208..-255` over solid `-256` bedrock — NOT flooding all deep caves per `ADR-017`).
14. **Talus / Boulder Caves** **`[Common Ecosystem]`** (non-dissolutional cavities between huge fallen rock blocks at cliff bases and alpine talus slopes).
15. **Tectonic Paleokarst / Breccia Pipes** **`[Rare Wonder]`** (ancient collapsed chambers of angular breccia re-cemented with minerals and exposed metal ore veins).