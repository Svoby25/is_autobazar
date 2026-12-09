# Aktéři a jejich cíle

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.7 | 9. 12. 2026 | Martin Špaňúr | Účetní systém je Pohoda (OT6, [#84](https://github.com/Svoby25/is_autobazar/issues/84)). |
| 0.6 | 9. 12. 2026 | Martin Špaňúr | Je známo, jak seniorní obchodník dostává roli. |
| 0.5 | 9. 12. 2026 | Martin Špaňúr | U majitele potvrzena správa uživatelů (OT1, [#86](https://github.com/Svoby25/is_autobazar/issues/86)). |
| 0.4 | 9. 12. 2026 | Martin Špaňúr | U účetní potvrzena existence role a přístup k nákupním cenám (O1, O2, [#89](https://github.com/Svoby25/is_autobazar/issues/89)); ostatní oprávnění zůstávají předpokladem. |
| 0.3 | 26. 11. 2026 | Jan Svoboda | Zapracovány [odpovědi zákazníka k CR-01](../06-zmeny/odpovedi-zakaznika-k-cr-01.md): „oprávněnou osobou“ u vypořádání zálohy je seniorní obchodník, vrácení zálohy si vyhradil majitel. Nepotvrzený aktér *oprávněná osoba* z modelu mizí. |
| 0.2 | 26. 11. 2026 | Jan Svoboda | Zapracována změna zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md): seniornímu obchodníkovi přibyl cíl rozhodovat o vypršelé rezervaci se zálohou (UC29) a přibyl nepotvrzený aktér *oprávněná osoba* u vypořádání zálohy (UC30, OT15). Připraveno s pomocí AI. |
| 0.1 | 15. 10. 2026 | Jan Svoboda | Pracovní návrh jako podklad pro UC diagram (#9). Analytik ho ověří a dokončí v rámci #8. Připraveno s pomocí AI, ověřeno proti rolím v kap. 3 [zadání v1.0](../02-zadani/zadani-v1.0.md). |

Aktéři vycházejí z rolí v zadání v1.0 a z požadavků v [katalogu](../03-pozadavky/katalog-pozadavku.md). Jeden zaměstnanec může mít více rolí. V systému pak vystupuje jako všichni aktéři, kterým jeho role odpovídají.

## Primární aktéři

Spouštějí případy užití, protože chtějí něčeho dosáhnout.

| Aktér | Cíl v systému | Zdroj | Stav |
| --- | --- | --- | --- |
| Obchodník | Mít v každém okamžiku přehled, které vozidlo lze prodat a co bylo komu slíbeno. Evidovat vozidla, zájemce a domluvy, prodat a předat vozidlo. | O1, kap. 3 | potvrzeno |
| Seniorní obchodník | Totéž co obchodník. Navíc schvaluje výkupní cenu a cenu protiúčtu, poskytuje slevy, rozhoduje o prodloužení nebo zrušení vypršelé rezervace se zaplacenou zálohou (F32, UC29) a vypořádává zálohy započtením nebo propadnutím (F33, UC30). | O2, O3, O5, CR-01, CR-01/1 | potvrzeno, o seniorním obchodníkovi rozhoduje majitel (OT2) |
| Majitel | Mít pod kontrolou ceny, slevy a marže, rozhodovat a spravovat zaměstnance v systému. Má všechna oprávnění seniorního obchodníka a jako jediný smí vrátit zálohu zájemci (F33, UC30). | O2, O23, kap. 3, CR-01/2 | potvrzeno, uživatele spravuje majitel (OT1); zda vrácení provede, nebo jen schválí, je otevřené (OT26) |
| Účetní | Evidovat platby a předávat údaje do účetního systému. | O1, O2, O13 | částečně, role a přístup k nákupním cenám potvrzeny (O1, O2); správu uživatelů nedělá (OT1); ostatní oprávnění jsou předpoklad |
| Pracovník přípravy | Zapisovat práce a náklady na přípravu vozidla, aby bylo vidět, kdy je vozidlo připravené k prodeji. | O1 | **nezvalidováno** (OT1) |
| Zájemce | Na webu najít vozidlo, zjistit jeho cenu a stav, poslat dotaz nebo si domluvit prohlídku. | O10 | potvrzeno |

## Sekundární aktéři

Systém je využívá nebo jim předává data, sami případ užití nespouštějí.

| Aktér | Role vůči systému | Zdroj | Stav |
| --- | --- | --- | --- |
| Účetní systém | Přijímá údaje o prodejích a platbách (F26). | O13 | potvrzeno, systém Pohoda (OT6) |
| Firemní e-mailová schránka | Zdroj e-mailů, které se přiřazují k zákazníkovi a vozidlu (F20). | O11 | potvrzeno |

## Kdo aktérem není

- **Komitent** je vlastník vozidla v komisním prodeji. Systém o něm eviduje údaje (F8), ale komitent sám do systému nevstupuje.
- **Zákazník po koupi** do systému nevstupuje. Poprodejní kontakt eviduje obchodník (F21).
- **Čas** jako aktér pro upozornění se nezavádí. Upozornění (F13, F27, F31) a týdenní připomínka případů k dořešení (F35) se zobrazují obchodníkovi v rámci jeho případu užití. Jestli po 30 dnech propadnutí zálohy provede systém sám — tedy zda by tu aktér chyběl — zákazník neurčil (OT23).
- **„Oprávněná osoba“** se po odpovědi CR-01/1 nezavádí jako samostatný aktér. Je to seniorní obchodník, u vrácení zálohy majitel.

## Vztahy mezi aktéry

- Seniorní obchodník je specializací obchodníka, umí vše co on a něco navíc.
- Majitel je specializací seniorního obchodníka. Navíc spravuje uživatele, vidí přehledy a pracuje s platbami. Podle tabulky v kap. 3 má i oprávnění účetní, v diagramu je proto přímo napojený na její případy užití.
