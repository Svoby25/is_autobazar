# Kanban týmu

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze čitelného exportu tabule (#79). Pravidla toku převzata z [README](../README.md), stav sloupců odpovídá issues v repozitáři k 7. 12. 2026 odpoledne. Vzniklo s pomocí AI, ověřeno proti seznamu issues (`gh issue list`). |

Tabule týmu je v **GitHub Issues a Projects** ([#35](https://github.com/Svoby25/is_autobazar/issues/35)), komunikace v Microsoft Teams. Tenhle soubor je čitelný export tabule pro příjemce odevzdání — kdo nemá do repozitáře přístup, vidí z něj, jak tým práci řídil a kde skončil.

Karty jsou issues. Zadání jednotlivých karet je v [semestrálním backlogu](plan-semestru.md), který je po týdnech, a v [plánu do M3](plan-do-m3.md), který je po závislostech.

## Pracovní tok

**Backlog → K řešení → Rozpracováno → Ke kontrole → Hotovo**

- Každá karta má jednoho řešitele a termín. **Nejvýše 2 rozpracované karty na člena.**
- Z karty vzniká větev pojmenovaná číslem a názvem úkolu (`12-slovnik-pojmu`), práce se vrací jako pull request s textem `Closes #12`.
- Do sloupce *Hotovo* se karta dostane až po sloučení pull requestu. Sloučit ho smí jen schválený — do `main` se nezapisuje přímo.
- Ve sloupci *Ke kontrole* kontroluje **někdo jiný než autor** podle šesti bodů definice „hotovo“ v [README](../README.md). Nálezy se zapisují jako komentář ke kartě, nebo jako nová karta, když se neopraví hned.
- Blokovaná karta dostane důvod, vlastníka a další krok. Když se karta vrátí k opravě, prochází kontrolou znovu.

## Stav tabule k 7. 12. 2026

| Backlog | K řešení | Rozpracováno | Ke kontrole | Hotovo |
| --- | --- | --- | --- | --- |
| [#38](https://github.com/Svoby25/is_autobazar/issues/38) kontrola diagramů v CI jako povinná | [#32](https://github.com/Svoby25/is_autobazar/issues/32) závěrečná prezentace a příprava na obhajobu | [#79](https://github.com/Svoby25/is_autobazar/issues/79) finální sestava k odevzdání | — | 40 karet od #2 po #78 |

Rozdělení hotových karet podle milníků: **24 k M1**, **9 k M2**, **3 k M3**, zbytek jsou karty na založení repozitáře, šablony a pravidla práce.

Dvě karty zůstávají otevřené vědomě:

- **[#38](https://github.com/Svoby25/is_autobazar/issues/38)** — [kontrola diagramů](../.github/workflows/diagramy.yml) běží na každém pull requestu, ale není nastavená jako povinná podmínka pro sloučení. Je to nastavení repozitáře, ne obsah analýzy.
- **[#32](https://github.com/Svoby25/is_autobazar/issues/32)** — příprava na individuální obhajobu. Dělá si ji každý člen sám podle [osnovy závěrečné prezentace](../07-prezentace/osnova-zaverecne-prezentace.md), zavřít ji může až obhajoba.

## Co tabule neukazuje

Kontrola dalším členem týmu u artefaktů z posledních dvou týdnů proběhla v pull requestech, ne jako samostatné karty. Které artefakty kontrolu mají a které ne, je v kap. 11.2 [finální dokumentace](../07-prezentace/finalni-dokumentace.md). Tabule tím pádem vypadá hotověji, než definice „hotovo“ u těchto artefaktů ve skutečnosti je.
