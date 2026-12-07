# Finální sestava k odevzdání — IS Autobazar

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze rozcestníku odevzdání (#79). Obsah tabulky *Povinný obsah finální sestavy* je převzatý z plánu semestru a z ukázkové sestavy půjčovny kol; sloupec *Kde to je* sestaven ručně proti souborům v `main` a ověřen tím, že každý odkaz vede na existující soubor. Vzniklo s pomocí AI, ověřeno kontrolou odkazů a porovnáním s [maticí trasovatelnosti](06-zmeny/matice-trasovatelnosti.md). |

**Tým 5 lidí, předmět NNPSW, FEI Univerzita Pardubice.** Rozdělení rolí je v [README](README.md#tým).

Tenhle soubor je vstupní bod odevzdané analýzy. Vyučující z něj otevře hlavní dokumenty, diagramy a podklady k milníkům. [README](README.md) oproti tomu popisuje pravidla a workflow týmu, ne odevzdání.

Odevzdaný stav je stav větve `main` k datu odevzdání. Pracovní verze (v0.x) nejsou nedodělky — podle [pravidel verzování](README.md) je v1.0 jen to, co prošlo kontrolou dalšího člena týmu a nemá otevřený nález. Co zůstává otevřené, je v kapitole [Co je vědomě otevřené](#co-je-vědomě-otevřené) a v kap. 9 [finální dokumentace](07-prezentace/finalni-dokumentace.md).

## Povinný obsah finální sestavy

| Podklad | Kde to je |
| --- | --- |
| Výchozí zadání a rozhodnutí | [Původní text zákazníka](02-zadani/zadani-puvodni.md) · [Zadání v1.3](02-zadani/zadani-v1.0.md) · [Otázky a odpovědi zákazníka v1.0](02-zadani/otazky-a-odpovedi.md) · [Vymezení rozsahu v0.3](03-pozadavky/vymezeni-rozsahu.md) |
| Požadavky a sjednocené pojmy | [Katalog požadavků v0.9](03-pozadavky/katalog-pozadavku.md) — 53 požadavků (35 F, 9 N, 9 L) včetně akceptačních kritérií u každého z nich · [Slovník pojmů v0.6](03-pozadavky/slovnik-pojmu.md) |
| Use Case diagram a specifikace | [UC diagram](diagrams/uc-diagram.svg) · [Aktéři v0.3](04-pripady-uziti/akteri.md) · [Přehled 30 UC v0.5](04-pripady-uziti/pripady-uziti.md) · [Zdůvodnění výběru klíčových UC v1.0](04-pripady-uziti/vyber-klicovych-uc.md) · specifikace [UC05](04-pripady-uziti/uc05-zmenit-stav-vozidla.md), [UC09](04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md), [UC10](04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC12](04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), [UC19 + UC23](04-pripady-uziti/uc19-uc23-prodej-a-predani.md) |
| Průchody a chování | Activity [rezervace](diagrams/activity-rezervace.svg) a [prodej a předání](diagrams/activity-prodej.svg) · sekvence [UC01 založení vozidla](diagrams/seq-uc01-zalozit-vozidlo.svg), [UC10 podržení](diagrams/seq-uc10-podrzet-vozidlo.svg), [UC12 vypršelé podržení](diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) · stavy [vozidla](diagrams/stavy-vozidla.svg) a [rezervace](diagrams/stavy-rezervace.svg) se [stavovou skicou v0.1](05-modely/stavova-skica.md) |
| Analytický model tříd | [Konsolidovaný model v plné UML notaci](diagrams/trid-konsolidovany.svg) a [doprovodný dokument v0.2](05-modely/trid-konsolidovany.md) s odpovědnostmi nejdůležitějších tříd · [doménový model](diagrams/trid-domenovy.svg) a [dokument v0.5](05-modely/domenovy-model.md) |
| Upravitelný zdroj a čitelný export | [Přehled párů PlantUML a SVG](diagrams/README.md) — 10 diagramů, u každého zdroj i export a návod, jak export zopakovat |
| Doklad návazností a změny | [Matice trasovatelnosti v0.2](06-zmeny/matice-trasovatelnosti.md) · [Change request CR-01](06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) · [Analýza dopadu](06-zmeny/analyza-dopadu-cr-01.md) s variantami řešení a pracností · [Dotaz na zákazníka v1.0](06-zmeny/odpoved-zakaznikovi-cr-01.md) a [jeho odpovědi v1.0](06-zmeny/odpovedi-zakaznika-k-cr-01.md) |
| Řízení práce | [Semestrální backlog v0.2](01-rizeni/plan-semestru.md) · [Kanban v0.1](01-rizeni/kanban.md) · [Role a odpovědnosti](README.md#tým) · [Registr rizik v0.4](01-rizeni/registr-rizik.md) · [Verzování, workflow a definice „hotovo“](README.md) |
| Příloha cv12 | [Ruční odhad Use Case Points v0.3](01-rizeni/odhad-ucp.md) — UCP, člověkohodiny, člověkodny, ilustrativní přepočet na Kč a dílčí odhad za změnu CR-01 |

## Sestavy milníků

| Milník | Co bylo předvedeno a co z toho zbylo v repozitáři |
| --- | --- |
| **M1 — validace analýzy, 12. 11. 2026** | Prezentace proběhla ústně nad soubory v repozitáři, samostatný soubor po ní nezůstal ([#18](https://github.com/Svoby25/is_autobazar/issues/18)). Stav analýzy při M1 je commit [`dbb1e8f`](https://github.com/Svoby25/is_autobazar/commit/dbb1e8f). Doložené výstupy: [vlastní kontrola podle definice „hotovo“ v0.2](01-rizeni/kontrola-pred-m1.md) a [plán oprav po M1 v0.1](01-rizeni/plan-oprav-po-m1.md). |
| **M2 — změna a konzistence, 10. 12. 2026** | [Podklad pro prezentaci M2 v0.2](07-prezentace/m2-zmena-a-konzistence.md): co se změnilo po CR-01, co z toho plyne pro ostatní artefakty a čím je doložená konzistence. Vstupy: [CR-01](06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), [analýza dopadu](06-zmeny/analyza-dopadu-cr-01.md), [matice trasovatelnosti](06-zmeny/matice-trasovatelnosti.md), [plán do M3 v0.1](01-rizeni/plan-do-m3.md). |
| **M3 — finální obhajoba, 10. 12. 2026** | Tenhle rozcestník, [finální dokumentace analýzy v0.2](07-prezentace/finalni-dokumentace.md), [osnova závěrečné prezentace v0.2](07-prezentace/osnova-zaverecne-prezentace.md) a [záznam předání v0.1](07-prezentace/zaznam-predani.md), který se vyplňuje během konzultace. |

## Příklad průchodu pro konzultaci

Nejkratší cesta, jak si ověřit, že analýza drží pohromadě — požadavek **F12** (pořadí zájemců u podrženého vozidla):

1. [Katalog](03-pozadavky/katalog-pozadavku.md) — F12 s akceptačními kritérii F12/1 až F12/4 a odpovědí zákazníka, ze které vznikl.
2. [Matice trasovatelnosti](06-zmeny/matice-trasovatelnosti.md), řádek F12 — vede na UC10, dva diagramy a tři třídy.
3. [Specifikace UC10](04-pripady-uziti/uc10-podrzet-vozidlo.md) — hlavní scénář, alternativy a chybové průchody.
4. [Sekvenční diagram UC10](diagrams/seq-uc10-podrzet-vozidlo.svg) — kdo koho volá a kde vzniká konflikt dvou zájemců.
5. [Konsolidovaný model tříd](diagrams/trid-konsolidovany.svg) — třídy Rezervace, Pořadí zájemců a Zájemce i s operacemi, které ten scénář vyžaduje.

Stejnou cestou jde projít dopad změny: **CR-01** → [analýza dopadu](06-zmeny/analyza-dopadu-cr-01.md) → nové UC29 a UC30 v [přehledu UC](04-pripady-uziti/pripady-uziti.md) → [sekvence UC12](diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), kde je vidět větev se zaplacenou zálohou.

## Co je vědomě otevřené

Předmět žádá otevřené otázky místo domyšlených detailů. Otevřené body proto nejsou skryté:

- **Otázky na zákazníka OT1–OT26** v [zadání kap. 9](02-zadani/zadani-v1.0.md) a v [katalogu](03-pozadavky/katalog-pozadavku.md). Shrnutí, které blokují práci a které jen upřesňují, je v kap. 9 [finální dokumentace](07-prezentace/finalni-dokumentace.md).
- **Kontrola dalším členem týmu** u artefaktů, které vznikly v posledních dvou týdnech. Je to důvod, proč většina dokumentů zůstává ve v0.x — viz kap. 11 finální dokumentace.
- **Otázky k odhadu U1–U5** v [odhadu UCP](01-rizeni/odhad-ucp.md), především chybějící sazba za člověkohodinu.
- **Kontrola diagramů v CI** běží na každém pull requestu, ale není nastavená jako povinná ([#38](https://github.com/Svoby25/is_autobazar/issues/38)).

## Struktura repozitáře

```
01-rizeni/          backlog, kanban, registr rizik, kontroly, plány oprav, odhad UCP
02-zadani/          původní text zákazníka, otázky a odpovědi, zadání v1.3
03-pozadavky/       katalog požadavků s kritérii, slovník pojmů, vymezení rozsahu
04-pripady-uziti/   aktéři, přehled 30 UC, výběr klíčových UC, specifikace UC
05-modely/          doprovodné dokumenty k modelům tříd a stavová skica
06-zmeny/           change request CR-01, analýza dopadu, matice trasovatelnosti
07-prezentace/      podklady k M2 a M3, finální dokumentace, záznam předání
diagrams/           zdroje PlantUML (.puml) a vygenerované SVG, přehled v README
```
