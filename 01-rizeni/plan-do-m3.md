# Plán dokončení do M2 a M3

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze. Sestaveno ze stavu repozitáře k 7. 12., z [plánu semestru](plan-semestru.md), z [plánu oprav po M1](plan-oprav-po-m1.md) a z plánu cvičení. Připraveno s pomocí AI; stav každé položky ověřen proti `main`, proti otevřeným issues a proti otevřeným pull requestům, ne proti paměti. **Rozdělení práce je návrh ke schválení koordinátorem.** |

Oba zbývající milníky padají na **čtvrtek 10. 12. 2026** — M2 a hned po něm M3. Plán semestru počítal s M3 až 17. 12., takže na všechno zbývají **tři dny**, ne deset. Tento dokument říká, co z toho plyne.

## 1. Kde to stojí k 7. 12.

Hotové a v `main` je všechno po **týden 9** včetně. Chybí týdny 10 až 13.

| Stav | Co |
| --- | --- |
| **V `main`** | Zadání v1.0, katalog požadavků, slovník, vymezení rozsahu, aktéři, UC diagram, výběr klíčových UC, čtyři specifikace UC, dva activity diagramy, doménový model, tři sekvenční diagramy, registr rizik, kontrola před M1 |
| **Čeká v pull requestu** | [#64](https://github.com/Svoby25/is_autobazar/pull/64) plán oprav po M1 (schváleno), [#65](https://github.com/Svoby25/is_autobazar/pull/65) nálezy ze sekvencí, [#66](https://github.com/Svoby25/is_autobazar/pull/66) změna zadání CR-01, [#63](https://github.com/Svoby25/is_autobazar/pull/63) diagram tříd (vráceno k přepracování) |
| **Nezačaté** | #23, #24, #28, #29, #30, #31, #32 a opravy #56–#60 |

### 1.1 Tři výstupy, které v plánu semestru vůbec nejsou

Plán cvičení žádá na týden 12 a 13 tři věci, které [plán semestru](plan-semestru.md) neobsahuje a nemá je ani žádné issue. Bez nich není sestava úplná:

| Co | Odkud plyne | Kde zatím není |
| --- | --- | --- |
| **Stavová skica** | Týden 12: „Dokončení modelu, **stavová skica** a ruční odhad nákladů“ | V repozitáři není žádný stavový diagram, přestože UC05 je celý o změnách stavu vozidla a OT11 je otevřená otázka přesně o stavech a přechodech |
| **Ruční odhad nákladů přes Use Case Points** | Týden 12: „výpočet UCP“ | Nikde. [Analýza dopadu CR-01](../06-zmeny/analyza-dopadu-cr-01.md) odhaduje člověkodny jinou cestou, UCP to nenahrazuje |
| **Záznam předání** | M3: „Dohodnuté závěry tým zapíše do **záznamu předání**“ | Nikde |

## 2. Co blokuje co

Pořadí není volné. Matice trasovatelnosti trasuje požadavek → UC → scénář → sekvence → třída, takže potřebuje všechny články pohromadě, a prezentace M2 potřebuje matici.

```
#65 ──► #66 ──┬──► #23 konsolidovaný model ──► #24 pojmy ──► #28 matice ──► #29 M2
              │
              ├──► stavová skica ─────────────────────────────┐
              ├──► odhad UCP ─────────────────────────────────┤
              └──► opravy #56–#60 ────────────────────────────┤
                                                              ▼
                              #30 osnova ──────────────► #31 finální dokumentace ──► #32 M3
                              záznam předání ───────────┘
```

**Prvním článkem je #65 a #66.** Změna zadání CR-01 mění slovník, katalog, doménový model, čtyři specifikace UC a pět diagramů. Cokoli, co se postaví vedle toho místo nad tím, bude po sloučení zastaralé.

### 2.1 Co musí udělat tým, ne jednotlivec

Podle [README](../README.md) musí každý pull request zkontrolovat a schválit **jiný člen týmu** a teprve pak se slučuje. Autor vlastní pull request schválit nemůže — GitHub to nedovolí a pravidlo týmu taky ne.

| Pull request | Autor | Čeká na |
| --- | --- | --- |
| [#65](https://github.com/Svoby25/is_autobazar/pull/65) | Jan Svoboda | **Schválení kýmkoli jiným.** Pět souborů, prověřené, CI zelená. Tohle je první článek celého řetězu. |
| [#66](https://github.com/Svoby25/is_autobazar/pull/66) | Jan Svoboda | Schválení kýmkoli jiným, po sloučení #65 |
| [#64](https://github.com/Svoby25/is_autobazar/pull/64) | Jan Svoboda | Schváleno, chce doplnit verzi 0.2 se třemi zastaralými tvrzeními a slít |
| [#63](https://github.com/Svoby25/is_autobazar/pull/63) | Martin Špaňúr | Přepracování, nebo rozhodnutí převzít ho jako vstup do #23 |

**Bez schválení #65 se nedá pokračovat.** Je to jediná položka plánu, kterou nelze obejít prací navíc.

## 3. Rozdělení práce

Čtyři balíky níže na sobě nezávisejí a každý píše do **vlastních nových souborů**, takže mohou běžet souběžně. Všechny stojí na stavu po CR-01, ne na `main`.

| # | Balík | Výstup | Role |
| --- | --- | --- | --- |
| B1 | **Stavová skica** | `diagrams/stavy-vozidla.puml` + SVG, `05-modely/stavy-vozidla.md` | Návrhář |
| B2 | **Odhad UCP** | `01-rizeni/odhad-ucp.md` | Vedoucí + Analytik |
| B3 | **Osnova M3 a záznam předání** | `07-prezentace/osnova-zaverecne-prezentace.md`, `07-prezentace/zaznam-predani.md` | Dokumentarista |
| B4 | **Konsolidovaný model tříd** (#23) | `diagrams/trid-konsolidovany.puml` + SVG, `05-modely/trid-konsolidovany.md` | Návrhář |

Sekvenční balíky, které musí jít po sobě:

| # | Balík | Závisí na | Výstup |
| --- | --- | --- | --- |
| S1 | Vyřešení řetězu #65 → #66 | — | Sloučitelné pull requesty |
| S2 | Sjednocení pojmů (#24) a opravy #56–#60 | B4 | Upravený slovník, katalog, UC, registr rizik |
| S3 | **Matice trasovatelnosti** (#28) | B4, S2 | `06-zmeny/matice-trasovatelnosti.md` |
| S4 | **Prezentace M2** (#29) | S3 | `07-prezentace/m2-zmena-a-konzistence.md` |
| S5 | **Finální dokumentace** (#31) | vše | `07-prezentace/finalni-dokumentace.md` |
| S6 | Příprava obhajoby (#32) | S5, B3 | Rozdělení částí, zkouška na čas |

## 4. Harmonogram

| Kdy | Co musí být hotové |
| --- | --- |
| **pondělí 7. 12. večer** | #65 schválené a sloučené, #66 bez konfliktu, B1–B4 rozpracované |
| **úterý 8. 12.** | B1–B4 hotové a v pull requestech, S2 sjednocení pojmů |
| **středa 9. 12.** | S3 matice trasovatelnosti, S4 prezentace M2, S5 finální dokumentace |
| **čtvrtek 10. 12. ráno** | S6 rozdělení obhajoby, tag `M2` a `M3`, kontrola odkazů |
| **čtvrtek 10. 12.** | **M2 a hned po něm M3** |

## 5. Co se stihnout nemusí a co s tím

Plán je napjatý a je poctivé říct dopředu, co padne první, kdyby se nestíhalo. Pořadí vyřazování:

1. **#60 dodatečná kontrola tří artefaktů** — je to procesní dluh z M1, ne obsahová chyba. Zůstane zapsaný jako otevřený bod.
2. **#58 srovnání tabulek verzí** — kosmetika, která se nikde netvrdí jako hotová.
3. **Stavová skica v plné notaci** — dá se odevzdat jako skica, což je ostatně slovo z plánu cvičení.

**Nevyřaditelné jsou #28 matice a #31 finální dokumentace.** Matice je hlavní důkaz, že analýza po změně drží pohromadě, a u M2 se na ni bude ukazovat. Finální dokumentace je to, co se u M3 odevzdává.

## 6. Co tento plán nepokrývá

- **Obsahovou validaci zákazníkem.** Otázky OT23–OT26 zůstávají otevřené a do čtvrtka je zákazník nezodpoví. Do dokumentace jdou jako otevřené body, ne jako domyšlené odpovědi.
- **Právní posouzení propadnutí zálohy** (L9, OT24). Tým ho neudělá a dělat nemá.
- **Rozdělení konkrétních lidí.** Role jsou z plánu semestru; jména přiděluje koordinátor.
- **Připomínky z M1**, které možná padly a nebyly zapsané — viz kapitola 1 [plánu oprav](plan-oprav-po-m1.md).

## 7. Vazby na ostatní artefakty

- **Plán, který tenhle dokument dotahuje:** [plan-semestru.md](plan-semestru.md).
- **Opravy, které do něj patří:** [plan-oprav-po-m1.md](plan-oprav-po-m1.md), [kontrola-pred-m1.md](kontrola-pred-m1.md).
- **Rizika:** [registr-rizik.md](registr-rizik.md) — na tenhle plán sedí R5 (artefakty se rozejdou) a R10 (rozsah se rozroste).
- **Změna, která běží:** [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) a její [analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md).
