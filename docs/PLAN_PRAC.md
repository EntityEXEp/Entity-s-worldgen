# Plan Prac — Entity's Worldgen

> Data zapisu: `2026-12-24` | Stan: **Faza 0 — Projektowanie (`0.0.0-design`)**  
> **Zasada pracy:** **1 mały punkt `[ ]` = 1 krótka sesja AI** → sprawdzenie/test → aktualizacja `docs/STATUS.md` → commit i push na GitHub.  
> Po każdym etapie `0.x.0` aktualizujemy `CHANGELOG.md` i opcjonalnie dodajemy tag Git.

---

## Faza 0 — Pełne domknięcie projektu (AKTUALNA)
- [x] `0.0` Tożsamość projektu, ARR, `CONTRIBUTING.md`, `AGENTS.md`, `CHANGELOG.md`, publiczne repo (`ADR-020`).
- [x] `0.1` Architektura 3 poziomów siatki, limity wysokości (`-256..1023`), 4 presety, `Ocean Monument` Opcja C (`ADR-022`), polityka małych sesji (`ADR-021`).
- [ ] `0.2` Zamknąć **`ADR-019` (Jaskinie):** zatwierdzić równania Dreybrodta/Palmera, przekroje SDF/`smin`, `LocalFluidSolver`, 13+ środowisk i doprecyzować: limit `%` pustki, rzadkość kolosalnych katedr, głębokość studni pionowych i rudy na ścianach.
- [ ] `0.3` **Temat A.1 — Drzewa:** gatunki i kształty koron dla wszystkich 9 typów drewna 1.21.1 (bez `pale_oak`), progi wysokościowe i klimatyczne.
- [ ] `0.4` **Temat A.2 — Las i detale:** korzenie na zboczach, promień `3×3` chunków, runo leśne, polany vs puszcza, powalone pnie, głazy, ule/pszczoły.
- [ ] `0.5` **Temat B — Oceany, wyspy i wybrzeża:** profil szelfu/skłonu/abisalu/rowów/płaskowyżów (`Y = 24..42`), atole Darwina, rafy, fiordy, ostance i łuki morskie, wraki.
- [ ] `0.6` **Temat C — Rzeki, jeziora i wodospady:** przekroje koryt, wyspy rzeczne, kaskady/kotły, groty za wodospadami, meandry, starorzecza, delty, słoniska, *wadi*.
- [ ] `0.7` **Temat D — Powierzchnia i stratyfikacja:** dokładne progi nachylenia (`0–25°`, `25–38°`, `38–90°`), grubość gleby, piargi, śnieg/lodowce (`powder_snow`), przejścia biomów.
- [ ] `0.8` **Temat E.1 — Presety i config:** konkretne tabele liczbowe dla `Continents`, `Archipelago`, `Lone Island`, `Highland` oraz schemat `config/entitys_worldgen.json` z `configSchemaVersion`.
- [ ] `0.9` **Temat E.2 — Publiczne API:** nazwy klas i sygnatury interfejsów read-only w `com.entityexep.entitys_worldgen.api`.
- [ ] `0.10` Przegląd końcowy spójności `docs/*` przed napisaniem pierwszej linijki kodu (zamiana wszystkich `[OPEN]`/`[PENDING]` na `[LOCKED]`).

---

## Faza 1 — Środowisko i szkielet projektu (`0.1.0-alpha`)
- [ ] `1.1` Zweryfikować instalację **JDK 21**, rozszerzeń Java/Gradle w **VS Code** oraz `git`.
- [ ] `1.2` Utworzyć szkielet MultiLoader (`core`, `common`, `neoforge`, `fabric`) na `ModDevGradle` z limitami RAM (Gradle `3 GB`, MC dev `4 GB`).
- [ ] `1.3` Skonfigurować **JUnit 5** w `core` (jedyny test-only dependency) i dodać pierwszy zielony test dymny.
- [ ] `1.4` Dodać **`.github/workflows/ci.yml`** (darmowy publiczny runner Linux: build + testy JUnit 5).
- [ ] `1.5` Zbudować w `core` szkielet **CLI do eksportu PNG** (zapis prostego testowego gradientu do `debug-output/`).
- [ ] `1.6` Zaktualizować `CHANGELOG.md` i otagować `v0.1.0-alpha`.

---

## Faza 2 — Poziom 0: makro-świat, klimat i presety (`0.2.0`)
- [ ] `2.1` Zaimplementować deterministyczny szum + **dual-seed domain warping** + test determinizmu.
- [ ] `2.2` Zaimplementować kafelki Poziomu 0 (`~128 bloków/komórka`, margines *halo*) z bezpiecznym wątkowo cachem.
- [ ] `2.3` Dodać tektonikę płyt (Warped Voronoi, granice zbieżne/rozbieżne/przesuwcze, plamy gorąca).
- [ ] `2.4` Dodać batymetrię oceanów (szelf, skłon, abisal `-20..20`, płaskowyże `24..42` pod monumenty, grzbiety, rowy `-60..-120`, łuki wysp).
- [ ] `2.5` Zaimplementować **4 presety** (w tym jawny spadek radialny w `Lone Island` dla średnicy `6 000–7 200` bloków).
- [ ] `2.6` Dodać klimat: pofalowane pasy szerokości geograficznej (`~16–20k`), 3 strefy wiatru, parowanie i cień opadowy.
- [ ] `2.7` Dodać deterministyczną wyszukiwarkę bezpiecznego spawnu wokół `(0, 0)`.
- [ ] `2.8` Testy JUnit (determinizm, 16 wątków, brak szwów na granicach, bezpieczny spawn `20 × 4`) + zrzuty PNG (`height`, `plates`, `climate`).

---

## Faza 3 — Poziom 1: erozja, rzeki i hydrologia (`0.3.0`)
- [ ] `3.1` Zaimplementować kafelki Poziomu 1 (`~16 bloków/komórka`, margines *halo*) próbkowane z Poziomu 0.
- [ ] `3.2` Dodać erozję *Stream Power* (`m/n ≈ 0.40–0.45`) + obowiązkową dyfuzję stoku.
- [ ] `3.3` Dodać erozję termiczną / zsuw piargu (kąt usypu).
- [ ] `3.4` Zaimplementować *Priority-Flood*, spływ D8 oraz bezodpływowe kotliny (*playas* / słoniska).
- [ ] `3.5` Dodać prawo Hacka, szerokość/głębokość koryt, wektor prędkości nurtu (Manning), meandry nizinne i *wadi*.
- [ ] `3.6` Dodać statyczne `waterTable` oraz `soilMoisture`.
- [ ] `3.7` Testy JUnit (spójność spadku rzek, brak szwów, brak nienaturalnych jezior) + PNG (`shaded_relief`, `rivers_watersheds`, `moisture`).

---

## Faza 4 — Podpięcie do Minecrafta 1.21.1 NeoForge + wczesny test (`0.4.0`)
- [ ] `4.1` Sprawdzić dekompilowany kod MC 1.21.1: `ChunkGenerator` vs `NoiseBasedChunkGenerator`, delegacja wątków w `fillFromNoise`, `MapCodec`, `Beardifier`, mechanizm `Ocean Monument` Opcja C (`ADR-022`).
- [ ] `4.2` Dodać wrapper `ResourceLocation` / `Identifier` w `common` + `dimension_type` (`-256..1023`, `logical_height = 1280`, `pack_format = 48`).
- [ ] `4.3` Zaimplementować `ChunkGenerator` (kamień + woda + szybkie `getBaseHeight()` z Poziomu 0/1 + pomijanie pustych sekcji powietrza).
- [ ] `4.4` Dodać snapshot ustawień w `MapCodec` (`level.dat`) oraz `config/entitys_worldgen.json` z `configSchemaVersion` i bezpieczną migracją.
- [ ] `4.5` Zaimplementować `WorldPreset` nadpisujące `minecraft:overworld` (4 presety) i rejestrację w `neoforge`.
- [ ] `4.6` Dodać komendę `/ewg debug` oraz automatyczny smoke test `runServer`.
- [ ] `4.7` **Wczesny test kompatybilności (`ADR-023`):** *C2ME*, *Lithium*, *FerriteCore*, *Distant Horizons* (tryb full chunks), *Create* + pomiar czasu szukania portalu Nether → Overworld przy `logical_height = 1280`.

---

## Faza 5 — Geologia 3D, powierzchnia i rudy (`0.5.0`)
- [ ] `5.1` Zaimplementować 3D prowincje skalne z fałdowaniami tektonicznymi (odsłanianie głębszych skał w górach).
- [ ] `5.2` Dodać reguły pokrycia powierzchni zależne od nachylenia, wysokości, szerokości, `soilMoisture` i prowincji (plaże, klify, piargi, śnieg; `powder_snow` tylko wysokie góry/lodowce).
- [ ] `5.3` Ustawić dno lawowe wyłącznie na `-208..-256`, bedrock na `-256..-251`, brak losowej lawy w lasach/na łąkach.
- [ ] `5.4` Dodać nakładkę analityczną pod detale `<16` bloków (wąskie koryta `4–8`, krawędzie klifów) oraz uszczelnienie den rzek/jezior (`4–5` bloków skały/gliny).
- [ ] `5.5` Dodać dwuwarstwowy system rud (baza survivalowa + wydłużone złoża geologiczne w `-64..-256` powiązane z prowincjami).
- [ ] `5.6` Testy JUnit (bilans rud względem wanilii, szczelność den, przekrój pionowy `slice.png`).

---

## Faza 6 — Silnik jaskiń i `LocalFluidSolver` (`0.6.0`)
- [ ] `6.1` Zbudować regionalny graf 3D jaskiń (Poziom 1) indeksowany do koszyków per chunk (spatial hash).
- [ ] `6.2` Dodać reguły topologii Palmera, kinetykę Dreybrodta (klimat ×5 w krasie) i szerokości lognormalne.
- [ ] `6.3` Dodać profile przekrojów SDF (`phreatic`, `keyhole`, **ogólny profil tunelu**, `fault fissure`, `breakdown dome`) + `smin` + szum anizotropowy.
- [ ] `6.4` Zaimplementować `LocalFluidSolver` (brak zalania wszystkiego poniżej `Y = 63`!), strefy *vadose / epiphreatic / phreatic* i ochronę stropów pod piaskiem.
- [ ] `6.5` Dodać środowiska podziemne (wg finału `ADR-019`), kolosalne katedry z filarami/półkami, jaskinie głazowe, paleokras i źródła krasowe łączące się z rzekami.
- [ ] `6.6` Testy JUnit (`%` pustki, suche jaskinie niezalewane) + przekroje poziome PNG (`Y = 32, -32, -120, -210`).

---

## Faza 7 — `GeologicalFeatureRegistry` i cuda geologiczne (`0.7.0`)
- [ ] `7.1` Uruchomić ogólny rejestr makro/regionalnych obiektów geologicznych (`GeologicalFeatureRegistry`).
- [ ] `7.2` Dodać wulkany tarczowe, stratowulkany, kaldery, pola/kolumny bazaltowe + **podpiąć profile tuneli lawowych z Fazy 6 do zboczy wulkanów i chłodzenia podwodnego**.
- [ ] `7.3` Dodać kratery proste (`D = 40–150`, Poziom 1) i złożone (`D = 250–900`, Poziom 0) z wiekiem erozyjnym i zbalansowaną mineralizacją.
- [ ] `7.4` Dodać podmorskie kominy hydrotermalne (`soul_sand` bąbelki) i lądowe baseny geotermalne/gejzery (`GEOTHERMAL_VENT` w API).
- [ ] `7.5` Dodać fiordy, cyrki/granie/szczyty piramidalne, głazy narzutowe.
- [ ] `7.6` Dodać atole koralowe, wyspy barierowe/laguny, ostance i łuki morskie.
- [ ] `7.7` Dodać wieże krasowe, cenoty, tarasy trawertynowe, mega-kaniony ryftowe, wydmy, dajki/sille, pokłady węgla/skamieniałości i geody powiązane z prowincjami.
- [ ] `7.8` Testy JUnit (brak szwów przy kraterach/wulkanach, brak kolizji z bezpiecznym spawnem) + zrzuty PNG.

---

## Faza 8 — Biomy, struktury i drzewa (`0.8.0`)
- [ ] `8.1` Zaimplementować pełne mapowanie wewnętrznych ekosystemów na **wszystkie waniliowe biomy 1.21.1** (powierzchniowe i podziemne: `deep_dark`, `lush_caves`, `dripstone_caves`).
- [ ] `8.2` Zintegrować `Beardifier` i 3-warstwową politykę struktur (w tym `Ocean Monument` Opcja C, `Trial Chambers`, `Ancient City`, `Stronghold`).
- [ ] `8.3` Zaimplementować silnik proceduralnych drzew (limity `3×3` chunków, korzenie na stokach, granica drzew wg szerokości geograficznej).
- [ ] `8.4` Dodać gatunki dla pierwszej grupy drewna (`oak`, `birch`, `spruce`, `dark_oak`) + test zasięgu `3×3`.
- [ ] `8.5` Dodać pozostałe gatunki (`jungle`, `acacia`, `mangrove`, `cherry`, `bamboo`) + runo, polany, powalone pnie, głazy, ule/pszczoły.
- [ ] `8.6` Testy JUnit (granice `3×3`, poprawne pokrycie wszystkich biomów) + wizualny test w MC.

---

## Faza 9 — Fabric `1.21.1`, API i wydanie `v1.0.0` (`0.9.0` → `1.0.0`)
- [ ] `9.1` Uruchomić i przetestować moduł `fabric` (`1.21.1` + `fabric-api`).
- [ ] `9.2` Zamrozić i udokumentować publiczne API `com.entityexep.entitys_worldgen.api`.
- [ ] `9.3` Przeprowadzić pełne testy kompatybilności: *Distant Horizons* (full chunks), *C2ME*, *Create* (NeoForge), shadery, *Sodium / Lithium / FerriteCore / ScalableLux / Structure Layout Optimizer*.
- [ ] `9.4` Zweryfikować wydajność i RAM na sprzęcie docelowym (16 GB RAM), doszlifować `CHANGELOG.md` i linki w `LICENSE`.
- [ ] `9.5` Opublikować **`Entity's Worldgen v1.0.0`** (GitHub Releases, Modrinth, CurseForge).

---

## Dalsza przyszłość (po `v1.0.0`)
- `v1.2+`: preset `Extreme (-256..2031)`, żywy prąd rzek, własne biomy JSON (`#minecraft:*` + `#c:*`), GUI ustawień w grze.
- Porty: **`1.21.11` (NeoForge + Fabric)** → **`26.x` (NeoForge + Fabric)** → opcjonalnie **`1.20.1`**.
- **Mod #2:** własne bloki i biomy.
- **Mod #3:** dynamiczne chmury, pogoda, nawadnianie/parowanie w czasie rzeczywistym, żywe erupcje gejzerów.
- Odległa przyszłość: Nether i End.