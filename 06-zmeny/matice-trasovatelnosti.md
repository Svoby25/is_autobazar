# Matice trasovatelnosti

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.2 | 7. 12. 2026 | Jan Svoboda | Přegenerovány kapitoly 3 a 4 po opravě [#73](https://github.com/Svoby25/is_autobazar/issues/73) v [doménovém modelu](../05-modely/domenovy-model.md): F14 a F17 mají nově doloženou vazbu na třídu Domluva, takže požadavků bez třídy je 22 místo 24 a v kapitole 5.3 nezůstala žádná mezera. Kapitoly 5.3, 6 a souhrn upraveny podle nového stavu; metoda ani zdroje se nemění. |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze ([#28](https://github.com/Svoby25/is_autobazar/issues/28)). Trasuje všech 53 požadavků přes akceptační kritéria, případy užití, specifikace a diagramy do tříd doménového modelu, a zpětně zpět. Vazby **nejsou psané ručně** — kapitoly 3 a 4 jsou vygenerované z tabulek v [katalogu požadavků](../03-pozadavky/katalog-pozadavku.md) v0.8, [přehledu případů užití](../04-pripady-uziti/pripady-uziti.md) v0.5 a [doménovém modelu](../05-modely/domenovy-model.md), takže se nemohou rozejít s tím, co v těch dokumentech skutečně stojí. Ručně je dopsaný jen výklad v kapitolách 2, 5 a 6. Připraveno s pomocí AI; kontrola dalším členem týmu čeká. |

## 1. K čemu matice je

Matice odpovídá na jedinou otázku: **drží analýza po změně zadání [CR-01](cr-01-vyprseni-rezervace-se-zalohou.md) pohromadě?** Každý požadavek by měl mít akceptační kritérium, případ užití, který ho realizuje, a v modelu třídu, která za něj odpovídá. Kde některý z těch článků chybí, je to buď vědomé rozhodnutí — a pak je zdůvodněné — nebo mezera.

Je to **kontrolní nástroj, ne další zdroj pravdy.** Zdrojem pravdy zůstávají katalog, přehled UC a model. Matice z nich jen poskládá pohled napříč a ukáže díry.

### Proč je generovaná

Ručně psaná matice trasovatelnosti zastará do týdne — a pak tvrdí nepravdu na místě, které má dokazovat konzistenci. Právě na tohle narazila [kontrola před M1](../01-rizeni/kontrola-pred-m1.md) u nálezů N1 a N2: souhrnná tabulka katalogu a poznámky v přehledu UC uváděly čísla a stavy, které už neplatily.

Kapitoly 3 a 4 proto vznikají skriptem, který čte tabulky ze zdrojových dokumentů. Když se změní katalog nebo přehled UC, matice se přegeneruje a rozdíl je vidět v diffu.

## 2. Jak se matice čte

| Sloupec | Odkud pochází | Co znamená prázdné pole |
| --- | --- | --- |
| **Požadavek, Pri., Stav** | [katalog](../03-pozadavky/katalog-pozadavku.md) kap. 2–4 | — |
| **Kritéria** | katalog kap. 5 | Kritérium zatím nejde napsat. Důvod je u každého v kap. 5.9 katalogu. |
| **Případy užití** | [přehled UC](../04-pripady-uziti/pripady-uziti.md), sloupec *Požadavky* | Požadavek není vlastností žádné jednotlivé interakce. |
| **Specifikace** | pět podrobných specifikací klíčových UC a [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | UC existuje, ale podrobný scénář pro něj zatím napsaný není. |
| **Diagram** | `diagrams/` | Žádný z diagramů tenhle požadavek nekreslí. |
| **Třída modelu** | [doménový model](../05-modely/domenovy-model.md) kap. 2 a 4, sloupec *Zdroj* | Model za požadavek nedrží žádnou třídu. Většinou je to vědomé rozhodnutí z kap. 3 modelu — viz kapitola 5. |

**Prázdné pole není automaticky chyba.** Kapitola 5 prochází všechna prázdná místa a říká u každého, jestli je zdůvodněné, nebo je to mezera.

## 3. Požadavek → případ užití → model

Všech 53 požadavků, seřazeno podle ID. Vygenerováno.

| Požadavek | Pri. | Stav | Kritéria | Případy užití | Specifikace | Diagram | Třída modelu |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **F1** | M | potvrzeno | F1/1–4 | UC01, UC03 | — | [seq UC01](../diagrams/seq-uc01-zalozit-vozidlo.svg) | Vozidlo |
| **F2** | M | potvrzeno | F2/1–2 | UC01 | — | [seq UC01](../diagrams/seq-uc01-zalozit-vozidlo.svg) | Vozidlo |
| **F3** | M | potvrzeno | F3/1–2 | UC03 | — | — | Technický průkaz |
| **F4** | M | potvrzeno | F4/1–3 | UC04 | — | — | Náklady, Vozidlo |
| **F5** | M | potvrzeno | F5/1–2 | UC06 | — | — | Vozidlo |
| **F6** | M | potvrzeno | F6/1–2 | UC01 | — | [seq UC01](../diagrams/seq-uc01-zalozit-vozidlo.svg) | Vozidlo |
| **F7** | M | potvrzeno | F7/1–4 | UC07, UC08 | — | — | — |
| **F8** | M | potvrzeno | F8/1–4 | UC02, UC19 | [UC19/23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | [act prodej](../diagrams/activity-prodej.svg) | Komisní prodej, Komitent, Plná moc |
| **F9** | M | potvrzeno | F9/1–3 | UC08, UC22 | — | — | Protiúčet |
| **F10** | M | potvrzeno | F10/1–4 | UC09 | [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) | — | Domluva, Obchodník, Zájemce, Záloha |
| **F11** | M | potvrzeno | F11/1–3 | UC10 | [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) | [seq UC10](../diagrams/seq-uc10-podrzet-vozidlo.svg), [act rezervace](../diagrams/activity-rezervace.svg) | Rezervace |
| **F12** | M | potvrzeno | F12/1–4 | UC10 | [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) | [seq UC10](../diagrams/seq-uc10-podrzet-vozidlo.svg), [act rezervace](../diagrams/activity-rezervace.svg) | Pořadí zájemců, Rezervace, Zájemce |
| **F13** | M | potvrzeno | F13/1–3 | UC12, UC25 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | [seq UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), [act rezervace](../diagrams/activity-rezervace.svg), [stavy rezervace](../diagrams/stavy-rezervace.svg) | Pořadí zájemců |
| **F14** | M | potvrzeno | F14/1–4 | UC11, UC20 | — | — | Domluva |
| **F15** | M | potvrzeno | F15/1–2 | UC14 | — | — | Vozidlo |
| **F16** | M | **částečně** | F16/1–4 | UC05, UC14 | [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) | [stavy vozidla](../diagrams/stavy-vozidla.svg) | — |
| **F17** | M | potvrzeno | F17/1–3 | UC13, UC15 | — | — | Domluva |
| **F18** | M | potvrzeno | F18/1–2 | UC14 | — | — | — |
| **F19** | S | potvrzeno | — | UC16 | — | — | — |
| **F20** | S | potvrzeno | — | UC17 | — | — | — |
| **F21** | M | potvrzeno | F21/1–3 | UC18 | — | — | Zákazník |
| **F22** | M | potvrzeno | F22/1–3 | UC19 | [UC19/23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | [act prodej](../diagrams/activity-prodej.svg) | Kupní smlouva, Předávací protokol |
| **F23** | M | potvrzeno | F23/1–4 | UC23 | [UC19/23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | [act prodej](../diagrams/activity-prodej.svg) | Kontrolní seznam před předáním, Plná moc, Technický průkaz |
| **F24** | M | **částečně** | F24/1–3 | UC24 | — | — | Záloha |
| **F25** | M | potvrzeno | F25/1–2 | UC21 | — | — | Sleva, Vozidlo |
| **F26** | M | potvrzeno | F26/1 | UC24 | — | — | — |
| **F27** | M | potvrzeno | F27/1–3 | UC25 | — | — | — |
| **F28** | S | potvrzeno | — | UC26 | — | — | — |
| **F29** | M | potvrzeno | F29/1–4 | UC03, UC21, UC27 | — | — | Obchodník |
| **F30** | M | potvrzeno | F30/1–3 | UC12 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | [seq UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), [act rezervace](../diagrams/activity-rezervace.svg), [stavy rezervace](../diagrams/stavy-rezervace.svg) | Rezervace |
| **F31** | M | potvrzeno | F31/1–3 | UC12, UC25 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | [seq UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), [act rezervace](../diagrams/activity-rezervace.svg), [stavy rezervace](../diagrams/stavy-rezervace.svg) | Obchodník |
| **F32** | M | potvrzeno | F32/1–4 | UC29 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | [seq UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), [stavy rezervace](../diagrams/stavy-rezervace.svg) | Rozhodnutí o rezervaci |
| **F33** | M | potvrzeno | F33/1–6 | UC30 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | [seq UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) | Vypořádání zálohy, Záloha |
| **F34** | M | potvrzeno | F34/1–4 | UC12, UC24 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | [seq UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), [act rezervace](../diagrams/activity-rezervace.svg), [stavy rezervace](../diagrams/stavy-rezervace.svg) | Záloha |
| **F35** | M | potvrzeno | F35/1–3 | UC12, UC25 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | [seq UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), [act rezervace](../diagrams/activity-rezervace.svg), [stavy rezervace](../diagrams/stavy-rezervace.svg) | Rezervace, Vypořádání zálohy |
| **N1** | M | potvrzeno | N1/1–2 | — | — | — | — |
| **N2** | M | potvrzeno | N2/1 | — | — | — | — |
| **N3** | M | potvrzeno | N3/1–2 | — | — | — | — |
| **N4** | M | potvrzeno | N4/1–2 | — | — | — | — |
| **N5** | M | potvrzeno | N5/1 | UC06, UC10 | [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) | [seq UC10](../diagrams/seq-uc10-podrzet-vozidlo.svg), [act rezervace](../diagrams/activity-rezervace.svg) | — |
| **N6** | M | potvrzeno | N6/1–2 | UC28 | — | — | — |
| **N7** | M | potvrzeno | N7/1–2 | UC14 | — | — | — |
| **N8** | M | potvrzeno | N8/1 | — | — | — | — |
| **N9** | M | **částečně** | N9/1 | UC01 | — | [seq UC01](../diagrams/seq-uc01-zalozit-vozidlo.svg) | — |
| **L1** | M | potvrzeno | L1/1 | UC24 | — | — | — |
| **L2** | M | potvrzeno | L2/1 | UC20 | — | — | Zákazník |
| **L3** | M | potvrzeno | L3/1 | — | — | — | — |
| **L4** | M | potvrzeno | L4/1–2 | UC14 | — | — | Komitent |
| **L5** | M | **částečně** | — | UC23, UC25 | [UC19/23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | [act prodej](../diagrams/activity-prodej.svg) | — |
| **L6** | M | potvrzeno | L6/1 | UC23 | [UC19/23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | [act prodej](../diagrams/activity-prodej.svg) | Předávací protokol, Vozidlo |
| **L7** | M | potvrzeno | L7/1–2 | UC25 | — | — | — |
| **L8** | M | potvrzeno | L8/1–2 | UC20 | — | — | Zákazník |
| **L9** | M | **otevřeno** | — | UC10, UC30 | [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | [seq UC10](../diagrams/seq-uc10-podrzet-vozidlo.svg), [seq UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), [act rezervace](../diagrams/activity-rezervace.svg) | — |

## 4. Zpětná trasa

Matice musí platit i obráceně: každý případ užití má mít požadavek, ze kterého plyne, a každá třída modelu má mít požadavek, který ji odůvodňuje. Jinak je v analýze něco, co zákazník nikdy nechtěl.

### 4.1 Případ užití → požadavky

Vygenerováno z přehledu UC. Sloupec *Scénář* říká, zda má UC podrobnou specifikaci.

| UC | Název | Požadavky | Scénář |
| --- | --- | --- | --- |
| UC01 | Založit vozidlo | F1, F2, F6, N9 | — |
| UC02 | Zadat údaje komisního prodeje | F8 | — |
| UC03 | Upravit vozidlo a přiložit doklady | F1, F3, F29 | — |
| UC04 | Zapsat náklad na vozidlo | F4 | — |
| UC05 | Změnit stav vozidla | F16 | [ano](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) |
| UC06 | Vyhledat vozidlo | F5, N5 | — |
| UC07 | Sjednat výkupní cenu | F7 | — |
| UC08 | Schválit výkupní cenu nebo cenu protiúčtu | F7, F9 | — |
| UC09 | Zaevidovat zájemce a domluvu | F10 | [ano](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) |
| UC10 | Podržet vozidlo pro zájemce | F11, F12, N5, L9 | [ano](../04-pripady-uziti/uc10-podrzet-vozidlo.md) |
| UC11 | Naplánovat zkušební jízdu | F14 | — |
| UC12 | Vyřídit vypršelé podržení | F13, F30, F31, F34, F35 | [ano](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) |
| UC13 | Potvrdit termín prohlídky | F17 | — |
| UC14 | Prohlížet veřejnou nabídku | F15, F16, F18, L4, N7 | — |
| UC15 | Poslat dotaz nebo domluvit prohlídku | F17 | — |
| UC16 | Evidovat inzerci vozidla | F19 | — |
| UC17 | Přiřadit e-mail k zákazníkovi a vozidlu | F20 | — |
| UC18 | Zobrazit historii zákazníka | F21 | — |
| UC19 | Prodat vozidlo | F8, F22 | [ano](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) |
| UC20 | Identifikovat zákazníka z dokladu | F14, L2, L8 | — |
| UC21 | Poskytnout slevu | F25, F29 | — |
| UC22 | Přijmout vozidlo na protiúčet | F9 | — |
| UC23 | Předat vozidlo | F23, L5, L6 | [ano](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) |
| UC24 | Zaevidovat platbu | F24, F26, L1, F34 | — |
| UC25 | Zobrazit upozornění | F13, F27, L5, L7, F31, F35 | — |
| UC26 | Zobrazit přehledy prodejů a marží | F28 | — |
| UC27 | Zobrazit historii změn vozidla | F29 | — |
| UC28 | Spravovat uživatele a role | N6 | — |
| UC29 | Rozhodnout o vypršelé rezervaci se zálohou | F32 | [ano](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) |
| UC30 | Vypořádat zálohu | F33, L9 | [ano](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) |

**Žádný případ užití není bez požadavku.** Specifikaci má 8 z 30 — pět klíčových UC vybraných pro M1 ([výběr](../04-pripady-uziti/vyber-klicovych-uc.md)) plus UC12, UC29 a UC30, které si vyžádala změna CR-01.

### 4.2 Třída modelu → požadavky

Vygenerováno ze sloupce *Zdroj* v kapitole 2 doménového modelu. Zdroje tvaru O3 jsou odpovědi zákazníka z [otázek a odpovědí](../02-zadani/otazky-a-odpovedi.md), CR-01/x odpovědi ke [změně zadání](odpovedi-zakaznika-k-cr-01.md); v tabulce jsou vypsané jen požadavky.

| Třída | Požadavky | Doloženo |
| --- | --- | --- |
| Vozidlo | F1, F2, F5, F6 | ano |
| Náklady | F4 | ano |
| Komisní prodej | F8 | ano |
| Komitent | F8, L4 | ano |
| Plná moc | F8, F23/2 | ano |
| Protiúčet | F9 | ano |
| Zájemce | F10, F12 | ano |
| Domluva | F10 | ano |
| Rezervace | F11, F12, F30 | ano |
| Rozhodnutí o rezervaci | F32 | ano |
| Pořadí zájemců | F12, F13 | ano |
| Obchodník | F10/3, F29, F31/1 | ano |
| Zákazník | F21, L2, L8 | ano |
| Kupní smlouva | F22 | ano |
| Předávací protokol | F22/2, L6 | ano |
| Kontrolní seznam před předáním | F23 | ano |
| Technický průkaz | F3, F23 | ano |
| Sleva | F25 | ano |
| Záloha | F10, F24, F34 | ano |
| Vypořádání zálohy | F33, F35 | ano |

**Všech 20 tříd má alespoň jeden požadavek.** Žádná třída v modelu nevznikla jen proto, že „by tam asi měla být“.

## 5. Prázdná místa a co znamenají

Prošli jsme všechna prázdná pole z kapitoly 3. Rozdělili jsme je na **zdůvodněná** (dokument někde říká proč) a **mezery** (nikdo to zatím nerozhodl).

### 5.1 Požadavky bez případu užití — 6, všechny zdůvodněné

| Požadavky | Proč je to v pořádku |
| --- | --- |
| N1 (platforma), N2 (dostupnost), N3 (zálohování), N4 (objem dat), N8 (počet uživatelů) | Vlastnosti celého systému, ne jednotlivé interakce. Nekreslí se do UC diagramu, protože by visely u všech UC najednou. Totéž konstatuje kap. „Pokrytí požadavků“ v [přehledu UC](../04-pripady-uziti/pripady-uziti.md). |
| L3 (archivace) | Povinnost uchovávat záznamy po stanovenou dobu. Není to úkon, který by někdo v systému dělal. |

### 5.2 Požadavky bez akceptačního kritéria — 5, všechny zdůvodněné

Kapitola 5.9 [katalogu](../03-pozadavky/katalog-pozadavku.md) u každého uvádí důvod:

| Požadavek | Proč kritérium zatím nejde napsat |
| --- | --- |
| F19, F20, F28 | Priorita **S** — patří až do kompletní verze a zákazník u nich zatím neurčil podrobnosti. |
| L5 (záruka) | Rozpor mezi tím, co zákazník řekl (2 měsíce), a zákonem (24 měsíců, u použitého zboží lze zkrátit na 12). Kritérium by muselo jednu lhůtu zvolit. Otevřená otázka **OT5**. |
| L9 (propadnutí zálohy) | Stav **otevřeno**. Zákazník propadnutí po 30 dnech potvrdil (CR-01/3), ale neřekl, co ho právně opírá. Otevřená otázka **OT24**. |

### 5.3 Požadavky bez třídy v modelu — 22, všechny zdůvodněné

Většinu vysvětluje kapitola 3 doménového modelu, která vyjmenovává, co model **záměrně** nezachycuje:

| Požadavky | Důvod podle modelu |
| --- | --- |
| F7 (schválení výkupní ceny), N6 (účty a role), N7 (viditelnost cen a marží) | Role nejsou samostatné třídy — oprávnění jsou v kap. 3 zadání a u části rolí nejsou potvrzená (OT1). Model by jinak tvrdil víc, než zadání říká. |
| F26 (napojení na Pohodu), L1 (limit hotovosti) | Platba jako proces není v modelu. Model drží jen Zálohu jako doloženou skutečnost. |
| F18, F19, F20, F28 | Inzerát a veřejná nabídka: priorita S nebo vlastnost zobrazení, ne doménový pojem jádra scénářů. |
| F16 (veřejná nabídka a stavy) | Stav je atribut Vozidla, ne hierarchie tříd. Přechody popisuje [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) a [stavová skica](../05-modely/stavova-skica.md). |
| F13/1, F27, L7 | Upozornění nejsou třída. Jsou to zobrazení odvozená z dat, která model už drží. Otázka Q5 v kap. 8 modelu. |
| N1–N5, N8, N9, L3 | Nefunkční a archivační požadavky; doménový model je nezachycuje z principu. |
| L5 (záruka) | Stav *částečně*, lhůta není rozhodnutá. Model podle nerozhodnutého požadavku atribut nezavádí. |
| L9 | Stav *otevřeno*. Podle L9 se zatím nenavrhuje. |

**Žádná mezera nezbývá.** Do verze 0.1 téhle matice jich tu byly dvě: **F14** (zkušební jízda) a **F17** (dotaz a termín prohlídky) neměly doloženou vazbu na žádnou třídu, přestože je třída **Domluva** věcně pokrývá — ve sloupci *Zdroj* měla uvedené jen F10. Nebyla to chyba v návrhu modelu, jen chybějící zápis zdroje. Opraveno v [doménovém modelu](../05-modely/domenovy-model.md) v0.5 jako [#73](https://github.com/Svoby25/is_autobazar/issues/73); tabulka v kapitole 3 je po opravě přegenerovaná a počet požadavků bez třídy klesl z 24 na 22.

### 5.4 Požadavky bez diagramu — 32, zdůvodněné rozsahem

Diagramy pokrývají jen scénáře vybrané pro podrobnou analýzu: pět klíčových UC pro M1 a tři UC ze změny CR-01. To je vědomé rozhodnutí z [výběru klíčových UC](../04-pripady-uziti/vyber-klicovych-uc.md), ne opomenutí. Pro M1 až M3 se podrobně nemodelují všechny případy užití.

## 6. Co matice ukázala

Čtyři věci, které stojí za zmínku u obhajoby.

1. **Celá změna CR-01 je protrasovaná až do modelu.** Požadavky F30–F35 mají kritéria, UC12, UC29 nebo UC30, specifikaci, sekvenční i stavový diagram a třídu — [Rezervace](../05-modely/domenovy-model.md), Rozhodnutí o rezervaci, Záloha a Vypořádání zálohy. Žádný článek řetězu nechybí. U změny, která přišla v týdnu 11, je to hlavní doklad, že se zapracovala celá, a ne jen do textu požadavků.

2. **Žádný případ užití a žádná třída nevznikly bez požadavku.** Zpětná trasa (kapitola 4) je úplná: 30 UC a 20 tříd, všechny doložené. To je přímý doklad pravidla z [README](../README.md), že výstup AI není potvrzený požadavek zákazníka.

3. **Jediný nález matice byly dvě chybějící vazby u třídy Domluva** (F14, F17) — zápis, ne návrh. Opraveno jako [#73](https://github.com/Svoby25/is_autobazar/issues/73), matice je po opravě bez mezer. Že se takový nález vůbec našel, je ukázka, k čemu matice je: v modelu samotném ani v katalogu nebylo nic vidět.

4. **Jediný požadavek ve stavu *otevřeno* je L9** a jediný s nerozhodnutým rozporem je L5. Obojí visí na otázkách, které má zodpovědět zákazník — **OT24** a **OT5**. Matice ukazuje, kam až ta nejistota sahá: L9 se dotýká UC10 a UC30 a jejich diagramů, L5 se dotýká UC23 a UC25.

## 7. Co matice nepokrývá

- **Věcnou správnost.** Matice ověřuje, že vazba existuje, ne že je správná. Že UC10 realizuje F12, se pozná z přehledu UC — jestli to tak doopravdy je, ověří jen čtení scénáře.
- **Úplnost požadavků.** Neříká, jestli 53 požadavků pokrývá celý problém zákazníka.
- **Kvalitu kritérií.** Že F24 má tři kritéria, neznamená, že pokrývají všechny způsoby platby. Rozpor u F24 (OT3 proti O26) je dál otevřený.
- **Nefunkční požadavky v návrhu.** N1–N9 se do UC ani do tříd nepromítají; že je výsledný systém splní, matice doložit neumí.

## 8. Vazby na ostatní artefakty

- **Zdroje:** [katalog požadavků](../03-pozadavky/katalog-pozadavku.md), [přehled případů užití](../04-pripady-uziti/pripady-uziti.md), [doménový model](../05-modely/domenovy-model.md), specifikace UC v `04-pripady-uziti/`, diagramy v `diagrams/`.
- **Změna, kterou matice ověřuje:** [CR-01](cr-01-vyprseni-rezervace-se-zalohou.md) a její [analýza dopadu](analyza-dopadu-cr-01.md).
- **Kontrola, která si matici vyžádala:** [kontrola před M1](../01-rizeni/kontrola-pred-m1.md), nálezy N1 a N2.
- **Stavový pohled na tytéž požadavky:** [stavová skica](../05-modely/stavova-skica.md).
