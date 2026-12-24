# Plan Prac — Entity's Worldgen

> Data zapisu: `2026-12-24` | Stan: **Faza 0 — Projektowanie (`0.0.0-design`)**  
> **Zasada pracy:** **1 mały punkt `[ ]` = 1 krótka sesja AI** → sprawdzenie/test → aktualizacja `docs/STATUS.md` → commit i push na GitHub.  
> Po każdym etapie `0.x.0` aktualizujemy `CHANGELOG.md` i opcjonalnie dodajemy tag Git.  
> Starsze decyzje `ADR-001`–`ADR-023` zweryfikowane z archiwalną rozmową; autor potwierdził wysokość gór n.p.m., warianty jaskiń grzybowych (`ADR-018`) i pełny zakres `v1.0.0`. Pełna specyfikacja jaskiń: [`docs/CAVES_SPEC.md`](CAVES_SPEC.md).

---

## Faza 0 — Pełne domknięcie projektu (AKTUALNA)
- [x] `0.0` Tożsamość projektu, ARR, `CONTRIBUTING.md`, `AGENTS.md`, `CHANGELOG.md`, publiczne repo (`ADR-020`).
- [x] `0.1` Architektura 3 poziomów siatki, limity wysokości (`-256..1023`, góry zwykle `~400–512` i rzadko `~900+` n.p.m.), 4 presety (`Lone Island` **`9 000–11 000`**, `ADR-025`), `Ocean Monument` Opcja C (`Y = 24..38`, `ADR-022`), wykluczenie *Vertigo* (`ADR-024`), budżet cache’u `~256 MB` (`ADR-026`), rdzeń serwerowy (`ADR-027`), opcjonalna migracja światów (`ADR-028`), fumarole bez ukrytych ognisk (`ADR-029`), polityka pracy z AI (`ADR-021`, `ADR-030`).
- [x] `0.2` Zamknięto **`ADR-018`** i **`ADR-019`** oraz utworzono **[`docs/CAVES_SPEC.md`](CAVES_SPEC.md)**: 8 typów speleologicznych, 5 topologii Palmera (anomalny gradient chłodzenia wznoszącej wody / geotermalny `>= 0,05 °C/m` vs `~0,03 °C/m` tła, lub H₂S; `Audra & Palmer 2011, 2013`), kinetyka Dreybrodta i Gabrovška (2002), 5 znormalizowanych w blokach profili SDF (przybliżenie elipsy Quileza z wygładzonym środkiem `max(k0*(k0-1)/k1, -min(r_x, r_y))` i płynnie zwężanymi końcami szczelin `w(y, s) -> 0`) + wielomianowe `smin` + szum anizotropowy + `Carter (1992, 2014)` Scaled Span, VFT (lepkość) vs heurystyczne `20×` chłodzenie podwodne, `LocalFluidSolver`, 15 kategorii / 17 wariantów mikro-środowisk oznaczonych tagami rzadkości (`[Background]` / `[Common Ecosystem]` / `[Rare Wonder]`) z 3 typami grzybowymi (`Deep Mycelial Sanctuary` bezpieczne na `mushroom_fields` wyłącznie w głębi lądu przy `Y <= powierzchnia - 20` i odcięte od kanionów/lejków/jaskiń morskich + rzadki `shroomlight` w kapeluszach i niższych kępach przy kałużach ze światłem `>= 9` pod naturalny spawn mooshroomów; plus 2 warianty niebezpieczne i rzadkie punkty `shroomlight` w *Spore & Root Grotto*), cel pustki (`5–8%` zwykłe skały, `10–14%` ciepły kras, `7–10%` zimny kras, `4–7%` bazalt, `8–12%` głębokie `-64..-250`; limit JUnit **`<= 16%` na poziomie kafelka `Level 1` `1024×1024`** w `Y = -250..powierzchnia-12`), katedry `1` na `1 500×1 500–2 200×2 200` (cała komora w `Y = -64..-220` z `>= 45–60` bloków stropu; *Sơn Đoòng* `1` na `2 500×2 500–4 000×4 000` wyłącznie pod ciepłym/umiarkowanym wilgotnym lądem/niskim płaskowyżem krasowym `powierzchnia <= Y ~90–110`, z tarasowymi półkami zejścia `<= 60`), pojedynczy spadek `<= 60` bloków (cenoty z wodą na dnie), mieszana widoczność rud na ścianach.
- [ ] `0.3` **Temat A.1 — Drzewa:** gatunki i kształty koron dla wszystkich **9 typów drewna Overworld `1.21.1`** (`8` drzew + `bamboo`, bez `pale_oak` i netherowych `crimson`/`warped`), progi wysokościowe i klimatyczne (z zachowaniem limitu `3×3` chunków i gwarancji dla `Lone Island`).
- [ ] `0.4` **Temat A.2 — Las i detale:** korzenie na zboczach, promień `3×3` chunków, runo leśne, polany vs. puszcza, powalone pnie, głazy, ule/pszczoły.
- [ ] `0.5` **Temat B — Oceany, wyspy i wybrzeża:** profil szelfu/skłonu/abisalu/rowów/płaskowyżów (**`Y = 24..38`**, w tym zapewnienie takich płaskowyżów w pierścieniu głębokiego oceanu wokół `Lone Island` pod gwarancję monumentu), atole Darwina, rafy, fiordy, ostance i łuki morskie, wraki.
- [ ] `0.6` **Temat C — Rzeki, jeziora i wodospady:** przekroje koryt, wyspy rzeczne, kaskady/kotły, groty za wodospadami, meandry, starorzecza, delty, słoniska, *wadi* + lekkie pola zalewowe pod Moda #3.
- [ ] `0.7` **Temat D — Powierzchnia i stratyfikacja:** dokładne progi nachylenia (`0–25°`, `25–38°`, `38–90°`), grubość gleby, piargi, śnieg/lodowce (`powder_snow`), przejścia biomów.
- [ ] `0.8` **Temat E.1 — Presety i config:** konkretne tabele liczbowe dla `Continents`, `Archipelago`, `Lone Island`, `Highland` (w tym zachowanie klimatu **`clamped` vs. `periodic`** poza brzegiem `Lone Island` oraz **parametr długofalowej gładkości rzeźby** z porównania Ziemia/Tytan), schemat `config/entitys_worldgen.json` z `configSchemaVersion` i budżetem cache’u w MB (`ADR-026`) oraz polityka utrzymywania starych wersji przy opcjonalnej migracji (`ADR-028`).
- [ ] `0.9` **Temat E.2 — Publiczne API:** nazwy klas i sygnatury lekkich interfejsów read-only 2D/regionalnych w `com.entityexep.entitys_worldgen.api` (w tym pola pod Moda #3: `watershedId`, `drainageAreaM2`, `channelBedY`, `bankfullY`, `riverWidth`, `floodRisk`, `soilPermeability`, `evapotranspirationMm`, `orographicLift`, `waterBodyType` oraz pełny enum `geologicalFeatureSites`, m.in. `KARST_SPRING`).
- [ ] `0.10` Przegląd końcowy spójności `docs/*` przed napisaniem pierwszej linijki kodu (zamiana wszystkich `[OPEN]` na `[LOCKED]`).

---

## Faza 1 — Środowisko i szkielet projektu (`0.1.0-alpha`)
- [ ] `1.1` Zweryfikować instalację **JDK 21**, rozszerzeń Java/Gradle w **VS Code** oraz `git`.
- [ ] `1.2` Utworzyć szkielet MultiLoader (`core`, `common` na `ModDevGradle Vanilla-mode`, `neoforge` na `ModDevGradle`, `fabric` na `Fabric Loom`) z limitami RAM (Gradle `≤ 3 GB`, MC dev `≤ 4 GB`).
- [ ] `1.3` Skonfigurować **JUnit 5** w `core` (jedyny test-only dependency) i dodać pierwszy zielony test dymny.
- [ ] `1.4` Dodać **`.github/workflows/ci.yml`** (darmowy publiczny standardowy runner Linux: build + testy JUnit 5; ustawić `retention-days: 7` na artefakty PNG, aby chronić limit `500 MB` — `ADR-020`).
- [ ] `1.5` Zbudować w `core` szkielet **CLI do eksportu PNG** (zapis prostego testowego gradientu do `debug-output/`).
- [ ] `1.6` Zaktualizować `CHANGELOG.md` i otagować `v0.1.0-alpha`.

---

## Faza 2 — Poziom 0: makro-świat, klimat i presety (`0.2.0`)
- [ ] `2.1` Zaimplementować deterministyczny szum na współrzędnych **`double`** (`ADR-007`) + **dual-seed domain warping** (`ADR-016`) + test determinizmu.
- [ ] `2.2` Zaimplementować kafelki Poziomu 0 (`~128 bloków/komórka`, margines *halo*) z bezpiecznym wątkowo **wagowym cachem LRU w MB** (domyślnie `~64 MB`, pakowanie `short`/`byte` — `ADR-026`).
- [ ] `2.3` Dodać tektonikę płyt (Warped Voronoi, granice zbieżne/rozbieżne/przesuwcze, naprężenia, plamy gorąca oraz parametr długofalowej gładkości rzeźby).
- [ ] `2.4` Dodać batymetrię oceanów (szelf, skłon, abisal `-20..20`, płaskowyże **`24..38`** pod monumenty, grzbiety, rowy `-60..-120`, łuki wysp).
- [ ] `2.5` Zaimplementować **4 presety** (w tym jawny spadek radialny w `Lone Island` dla średnicy **`9 000–11 000` bloków**, promień `4 500–5 500`, oraz zewnętrzne wysepki w tym izolowane `mushroom_fields` — `ADR-025`).
- [ ] `2.6` Dodać klimat: pofalowane pasy szerokości geograficznej (`~16–20k` pełny cykl na presetach globalnych, **półcykl `8 000–10 000`** biegun–równik na `Lone Island`), 3 strefy wiatru, `evapotranspirationMm`, parowanie i cień opadowy (`orographicLift`).
- [ ] `2.7` Dodać deterministyczną wyszukiwarkę bezpiecznego spawnu wokół `(0, 0)`.
- [ ] `2.8` Testy JUnit (determinizm, precyzja `double` np. na `500 000` bloków od spawnu, 16 wątków, brak szwów na granicach, bezpieczny spawn `20 × 4`) + zrzuty PNG (`height`, `plates`, `climate`).

---

## Faza 3 — Poziom 1: erozja, rzeki i hydrologia (`0.3.0`)
- [ ] `3.1` Zaimplementować kafelki Poziomu 1 (`~16 bloków/komórka`, margines *halo*) próbkowane z Poziomu 0, **dziedziczące pole zlewni `A` / przepływ brzegowy z Poziomu 0 (`ADR-007`)**, z wagowym cachem LRU (domyślnie `~192 MB` razem z grafem jaskiń, pakowanie `short`/`byte` — `ADR-026`).
- [ ] `3.2` Dodać **równoległą erozję siatkową (*grid-based*, bez *particle/droplet*)**: *Stream Power* (`m/n ≈ 0.40–0.45`) + obowiązkową dyfuzję stoku.
- [ ] `3.3` Dodać erozję termiczną / zsuw piargu (kąt usypu).
- [ ] `3.4` Zaimplementować *Priority-Flood*, spływ D8, `watershedId`, `waterBodyType` oraz bezodpływowe kotliny (*playas* / słoniska).
- [ ] `3.5` Dodać prawo Hacka, szerokość/głębokość koryt, wektor prędkości nurtu (Manning), pola zalewowe pod Moda #3 (`channelBedY`, `bankfullY`, `riverWidth`, `floodRisk`), meandry nizinne i *wadi*.
- [ ] `3.6` Dodać **statyczne** `waterTable`, `soilMoisture` oraz `soilPermeability`.
- [ ] `3.7` Testy JUnit (spójność spadku rzek, **ciągłość szerokości/przepływu dużych rzek przez granice kafelków Poziomu 1**, brak szwów, brak nienaturalnych jezior) + PNG (`shaded_relief`, `rivers_watersheds`, `moisture`).

---

## Faza 4 — Podpięcie do Minecrafta `1.21.1` NeoForge + wczesny test (`0.4.0`)
- [ ] `4.1` Sprawdzić dekompilowany kod MC `1.21.1`: `ChunkGenerator` vs `NoiseBasedChunkGenerator`, delegacja wątków w `fillFromNoise`, `MapCodec`, `Beardifier`, mechanizm `Ocean Monument` (`#minecraft:has_structure/ocean_monument`, `Y = 24..38`, podłoga `Y = 39`, góra `Y = 60`, sprawdzenie głębokości **bez zabierania `deep_ocean` z abisalu** — `ADR-022`, `ADR-009`), dokładny podział wyłączania waniliowych `cave`/`canyon`/`lake_*`/aquiferów między JSON biomów a `noise_settings`/`ChunkGenerator` (`ADR-017`), flagi `neoforge.mods.toml` / `fabric.mod.json` pod architekturę serwerową (`ADR-027`; samo wdrożenie Fabric w Fazie 9 — `9.1`) oraz walidację Y w `DH getBlockState()`.
- [ ] `4.2` Dodać wrapper `ResourceLocation` / `Identifier` w `common` + `dimension_type` (`-256..1023`, `logical_height = 1280`, `pack_format = 48`).
- [ ] `4.3` Zaimplementować `ChunkGenerator` (kamień + woda + szybkie `getBaseHeight()` z Poziomu 0/1 + pomijanie pustych sekcji powietrza + **jawne wyłączenie waniliowych jaskiń szumowych, carverów `cave`/`canyon`, aquiferów, `lake_water`, `lake_lava_surface`, `lake_lava_underground` we właściwych plikach biomów/generatora — `ADR-017`**).
- [ ] `4.4` Dodać snapshot ustawień w `MapCodec` (`level.dat`) z **opcjonalną, nigdy przymusową migracją światów (`ADR-028`)** oraz `config/entitys_worldgen.json` z `configSchemaVersion`, bezpieczną migracją i limitem cache’u w MB (`ADR-026`).
- [ ] `4.5` Zaimplementować `WorldPreset` nadpisujące `minecraft:overworld` (4 presety) i rejestrację w `neoforge`.
- [ ] `4.6` Dodać komendy **`/ewg info`** (odczyt terenu/klimatu/hydrologii/skały dla graczy i adminów) oraz `/ewg debug` + automatyczny smoke test `runServer`.
- [ ] `4.7` **Wczesny test kompatybilności (`ADR-023`):** *C2ME*, *Lithium*, *FerriteCore*, *Distant Horizons* (`3.3.x–3.4.x`, tryb full chunks + ewentualny benchmark `-XX:+UseZGC -XX:+ZGenerational` na Javie 21; ***Vertigo* wykluczone — `ADR-024`**), *Create*, **mody temperaturowe (chłodzenie z wysokością na `Y = 400–900+`)**, **test wejścia czystym waniliowym klientem na serwer NeoForge (`ADR-027`)**, pomiar czasu szukania portalu Nether → Overworld przy `logical_height = 1280` + **profilowanie RAM/CPU/GC narzędziem `spark` (dev-only)**.

---

## Faza 5 — Geologia 3D, powierzchnia i rudy (`0.5.0`)
- [ ] `5.1` Zaimplementować 3D prowincje skalne z fałdowaniami tektonicznymi (odsłanianie głębszych skał w górach).
- [ ] `5.2` Dodać reguły pokrycia powierzchni zależne od nachylenia, wysokości, szerokości, `soilMoisture` i prowincji (plaże, klify, piargi, śnieg; `powder_snow` tylko wysokie góry/lodowce).
- [ ] `5.3` Ustawić lawę wyłącznie w **wybranych najniższych zagłębieniach/szczelinach w `-208..-255` (nad litym bedrockiem `-256`, NIE zalanie wszystkich głębokich jaskiń!)**, komorach magmowych wulkanów i rzadkich kieszeniach w uskokach/dajkach (`-40..-208`) pod uczciwy dostęp do portalu Netheru + waniliowe `ruined_portal`; bedrock na `-256..-251` (`6` warstw ze stopniowaniem, `-256` lity); zero losowej lawy w lasach/na łąkach (`ADR-017`).
- [ ] `5.4` Dodać nakładkę analityczną pod detale `<16` bloków (wąskie koryta `4–8`, krawędzie klifów) oraz uszczelnienie den rzek/jezior (`4–5` bloków skały/gliny).
- [ ] `5.5` Dodać dwuwarstwowy system rud (baza survivalowa częściowo ukryta przed powietrzem jak w wanilii + wydłużone złoża geologiczne w `-64..-255` powiązane z prowincjami oraz wyraźne żyły w uskokach/paleokrasie wg `ADR-019`).
- [ ] `5.6` Testy JUnit (bilans rud względem wanilii z uwzględnieniem widocznych żył na ścianach, szczelność den, brak waniliowych carverów i powierzchniowych jeziorek lawy, przekrój pionowy `slice.png`).

---

## Faza 6 — Silnik jaskiń i `LocalFluidSolver` (`0.6.0` — wg `docs/CAVES_SPEC.md`)
- [ ] `6.1` Zbudować regionalny graf 3D jaskiń (Poziom 1) indeksowany do koszyków per chunk (spatial hash), z rzędami otworów rzadszymi na płaskich łąkach.
- [ ] `6.2` Dodać reguły 5 topologii Palmera / **Audry & Palmera (2011, 2013)** (gradient `>= 0,05 °C/m` lub H₂S dla `ramiform`), kinetykę **Dreybrodta (1990, 1996) i Dreybrodta & Gabrovška (2002)** (`~5×` krótszy czas przebicia w klimacie tropikalnym i umiarkowanym względem arktycznego/alpejskiego) i szerokości lognormalne (`r >= 1,8–2,5` główne / `1,0–1,5` szczeliny).
- [ ] `6.3` Dodać 5 znormalizowanych w blokach profili przekrojów SDF (**ograniczone przybliżenie elipsy Quileza z wygładzonym środkiem `max(k0*(k0-1)/k1, -min(r_x, r_y))`**, `vadose keyhole`, **ogólny profil tunelu**, `tilted fault fissure` z płynnym zwężaniem końców `w(y, s) -> 0`, `breakdown dome` ze stożkiem gruzu i filarami) + wielomianowe `smin` + anizotropowy szum ścian.
- [ ] `6.4` Zaimplementować `LocalFluidSolver` (brak zalania wszystkiego poniżej `Y = 63`!), 4 strefy ekologiczne, 3 strefy wodne (`vadose / epiphreatic / phreatic`) + wielopoziomowość, ochronę stropów pod piaskiem/żwirem, ograniczenie pojedynczego pionowego zrzutu studni (`<= 60` bloków; półki + woda w cenotach) oraz ścisły warunek `pointed_dripstone`.
- [ ] `6.5` Dodać 15 kategorii / 17 wariantów środowisk podziemnych z ich tagami rzadkości (`[Background]` / `[Common Ecosystem]` / `[Rare Wonder]`) — w tym 3 warianty grzybowe wg `ADR-018` (`Deep Mycelial Sanctuary` na `mushroom_fields` przy `Y <= powierzchnia - 20`, odcięte od kanionów/lejków/jaskiń morskich + rzadki `shroomlight` w kapeluszach i niższych kępach przy kałużach ze światłem `>= 9` pod naturalny spawn mooshroomów; plus 2 warianty niebezpieczne i rzadkie punkty `shroomlight` w *Spore & Root Grotto*), kolosalne katedry (`1` na `1 500×1 500–2 200×2 200` w pełnym zakresie `Y = -64..-220`, *Sơn Đoòng* `1` na `2 500×2 500–4 000×4 000` wyłącznie pod ciepłym lub umiarkowanym wilgotnym lądem/niskim płaskowyżem krasowym `powierzchnia <= Y ~90–110`), jaskinie głazowe (*Talus/Boulder*), paleokras (*Breccia Pipes*) i źródła krasowe łączące się z rzekami.
- [ ] `6.6` Testy JUnit (**`%` pustki `<= 16%` mierzony na poziomie kafelka Poziomu 1 `1024×1024`**, nie pojedynczego chunka `16×16`, w `Y = -250..powierzchnia-12`; suche jaskinie niezalewane; **izolacja `4×4×4` `mushroom_fields` przy `Y <= powierzchnia - 20` i odcięcie od kanionów/jaskiń morskich + światło `>= 9` na kępach przy kałużach Sanktuarium**) + przekroje poziome PNG (`Y = 32, -32, -120, -210`).

---

## Faza 7 — `GeologicalFeatureRegistry` i cuda geologiczne (`0.7.0`)
- [ ] `7.1` Uruchomić ogólny rejestr makro/regionalnych obiektów geologicznych (`GeologicalFeatureRegistry`).
- [ ] `7.2` Dodać wulkany tarczowe, stratowulkany, kaldery, pola/kolumny bazaltowe, **szczeliny erupcyjne (*fissure vents*) i stożki żużlowe (*cinder cones*)** jako zamienniki `lake_lava_surface` + **podpiąć profile tuneli lawowych z Fazy 6** (tylko *pahoehoe*, półki lawowe, świetliki `Carter 1992, 2014` Scaled Span, lepkość VFT i heurystyczne `20×` chłodzenie podwodne zatrzymujące tunele przy wybrzeżu — `docs/CAVES_SPEC.md`).
- [ ] `7.3` Dodać kratery proste (`D = 40–150`, Poziom 1) i złożone (`D = 250–900`, Poziom 0) z wiekiem erozyjnym i zbalansowaną mineralizacją.
- [ ] `7.4` Dodać podmorskie kominy hydrotermalne (`soul_sand` bąbelki — `ADR-014`) i lądowe baseny geotermalne/gejzery oraz **fumarole z samych skał/minerałów + `magma_block` + `soul_sand` w gorącej wodzie (`ADR-029` — zero ukrytych ognisk `campfire`)**, `GEOTHERMAL_VENT` w API.
- [ ] `7.5` Dodać fiordy, cyrki/granie/szczyty piramidalne, głazy narzutowe.
- [ ] `7.6` Dodać atole koralowe, wyspy barierowe/laguny, ostance i łuki morskie.
- [ ] `7.7` Dodać wieże krasowe, cenoty, tarasy trawertynowe, mega-kaniony ryftowe, wydmy, dajki/sille, pokłady węgla/skamieniałości i geody powiązane z prowincjami.
- [ ] `7.8` Testy JUnit (brak szwów przy kraterach/wulkanach, brak kolizji z bezpiecznym spawnem) + zrzuty PNG.

---

## Faza 8 — Biomy, struktury i drzewa (`0.8.0`)
- [ ] `8.1` Zaimplementować pełne mapowanie wewnętrznych ekosystemów na wszystkie **53 naturalnie generujące się waniliowe biomy Overworld `1.21.1`** (powierzchniowe i podziemne: `deep_dark`, `lush_caves`, `dripstone_caves` + odizolowane `mushroom_fields` wg `ADR-018` — `ADR-008`).
- [ ] `8.2` Zintegrować `Beardifier` i 3-warstwową politykę struktur (w tym `Ocean Monument` Strategia Płaskowyżów `Y = 24..38` / podłoga `Y = 39` — `ADR-022`, `Trial Chambers` `start_height -40..-20` poza startem w `deep_dark`, `Ancient City` `Y = -51` chronione przed katedrami, `Stronghold`).
- [ ] `8.3` Zaimplementować silnik proceduralnych drzew (limity `3×3` chunków, korzenie na stokach, granica drzew wg szerokości geograficznej).
- [ ] `8.4` Dodać gatunki dla pierwszej grupy drewna Overworld (`oak`, `birch`, `spruce`, `dark_oak`) + test zasięgu `3×3`.
- [ ] `8.5` Dodać pozostałe gatunki Overworld (`jungle`, `acacia`, `mangrove`, `cherry`, `bamboo`) + runo, polany, powalone pnie, głazy, ule/pszczoły.
- [ ] `8.6` Testy JUnit (granice `3×3`, poprawne pokrycie wszystkich `53` biomów i **zgodność spawnu mobów biomowych** [aksolotle, pandy, kozy, żaby, żółwie, szlamy, mooshroomy], brak wycieku `mushroom_fields` na trawę powierzchniową oraz **gwarancje dla `Lone Island` (`ADR-025`): wszystkie `9` typów drewna Overworld, `≥1` `Ocean Monument`, `Ancient City`, `Stronghold`, rafy koralowe, izolowane `mushroom_fields` na zewnętrznej wysepce**) + wizualny test w MC.

---

## Faza 9 — Fabric `1.21.1`, API i wydanie `v1.0.0` (`0.9.0` → `1.0.0`)
- [ ] `9.1` Uruchomić i przetestować moduł `fabric` (`1.21.1` + `fabric-api`, w tym tryb serwerowy dla waniliowych klientów — `ADR-027`).
- [ ] `9.2` Zamrozić i udokumentować publiczne API `com.entityexep.entitys_worldgen.api`.
- [ ] `9.3` Przeprowadzić pełne testy kompatybilności: *Distant Horizons* (full chunks), *C2ME*, *Create* (NeoForge), mody temperaturowe, shadery, *Sodium / Lithium / FerriteCore / ScalableLux / Structure Layout Optimizer* (***Vertigo* wykluczone — `ADR-024`**) + wejście waniliowym klientem.
- [ ] `9.4` Zweryfikować wydajność, pauzy GC i budżet cache’u **`~256 MB` (`ADR-026`)** w modpacku `8–10 GB` heapu narzędziem `spark` (dev-only) na sprzęcie docelowym (`16 GB RAM`), doszlifować `CHANGELOG.md` i linki w `LICENSE`.
- [ ] `9.5` Opublikować **`Entity's Worldgen v1.0.0`** (GitHub Releases, Modrinth, CurseForge).

---

## Dalsza przyszłość (po `v1.0.0`)
- `v1.2+`: preset `Extreme (-256..2031)`, żywy prąd rzek, własne biomy JSON (`#minecraft:*` + `#c:*`), opcjonalne GUI ustawień w grze (niewymagane na serwerze).
- Porty: **`1.21.11` (NeoForge + Fabric — `Environment Attributes`, `Identifier`)** → **`26.x` (NeoForge + Fabric)** → opcjonalnie **`1.20.1`**.
- **Mod #2:** własne bloki i biomy.
- **Mod #3:** dynamiczne chmury, pogoda, **wylewy**, dynamiczne wody gruntowe, nawadnianie/parowanie w czasie rzeczywistym, żywe erupcje gejzerów.
- Odległa przyszłość: Nether i End.