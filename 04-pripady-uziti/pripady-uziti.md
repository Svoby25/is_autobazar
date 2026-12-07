# Případy užití

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 15. 10. 2026 | Jan Svoboda | První verze UC diagramu a seznamu případů užití s trasováním na požadavky (#9). Připraveno s pomocí AI, ověřeno proti [katalogu požadavků](../03-pozadavky/katalog-pozadavku.md) v0.1. |
| 0.2 | 12. 11. 2026 | Jan Svoboda | Doplněna kapitola s odkazy na specifikace pěti klíčových UC (#11). Seznam UC ani diagram se nemění. |
| 0.3 | 26. 11. 2026 | Jan Svoboda | Zapracována změna zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md): do seznamu a do diagramu přibyly UC29 a UC30, UC12 dostal vlastní specifikaci a trasování UC12, UC24 a UC25 se rozšířilo o F30–F34. Připraveno s pomocí AI, každá vazba ověřena proti katalogu požadavků v0.5. **Zákazník o zapracování CR-01 zatím nerozhodl.** |
| 0.4 | 26. 11. 2026 | Jan Svoboda | Zapracovány [odpovědi zákazníka k CR-01](../06-zmeny/odpovedi-zakaznika-k-cr-01.md): aktérem UC30 je seniorní obchodník (vrácení zálohy jen majitel), UC12 a UC25 pokrývají i F35. Odpadl nepotvrzený aktér *oprávněná osoba*. |
| 0.5 | 7. 12. 2026 | Jan Svoboda | Opraven nález N2 z [kontroly před M1](../01-rizeni/kontrola-pred-m1.md) ([#56](https://github.com/Svoby25/is_autobazar/issues/56)): poznámky u UC04, UC05, UC10, UC14, UC24 a UC28 tvrdily, že otázky OT1, OT3, OT4, OT11 a OT12 jsou otevřené, přestože je zákazník zodpověděl. Poznámky srovnány se stavy v [katalogu](../03-pozadavky/katalog-pozadavku.md) v0.8, kap. 6. Seřazena tabulka verzí ([#58](https://github.com/Svoby25/is_autobazar/issues/58)). Seznam UC ani diagram se nemění. |

## Diagram

![Diagram případů užití](../diagrams/uc-diagram.svg)

Zdroj: [`diagrams/uc-diagram.puml`](../diagrams/uc-diagram.puml). Aktéři jsou popsaní v [akteri.md](akteri.md).

**Hranice systému** zatím vychází z kap. 7 zadání v1.0 (mimo rozsah). Po dokončení vymezení rozsahu (#7) se zkontroluje. Mimo systém zůstává:

- publikování inzerátů na externí portály,
- online platby,
- samotný přepis v registru vozidel,
- účetnictví.

**Přihlášení** se jako samostatný případ užití nekreslí. Je předpokladem všech případů užití zaměstnanců (N6).

## Specifikace klíčových UC

Pro M1 je podrobně rozpracováno pět případů užití vybraných v dokumentu [vyber-klicovych-uc.md](vyber-klicovych-uc.md). Ostatní UC zůstávají v seznamu a v diagramu bez samostatné specifikace.

| UC | Specifikace | Activity diagram |
| --- | --- | --- |
| UC05 Změnit stav vozidla | [uc05-zmenit-stav-vozidla.md](uc05-zmenit-stav-vozidla.md) | — |
| UC09 Zaevidovat zájemce a domluvu | [uc09-zaevidovat-zajemce-a-domluvu.md](uc09-zaevidovat-zajemce-a-domluvu.md) | — |
| UC10 Podržet vozidlo pro zájemce | [uc10-podrzet-vozidlo.md](uc10-podrzet-vozidlo.md) | [rezervace](../diagrams/activity-rezervace.svg) |
| UC12 Vyřídit vypršelé podržení | [uc12-vyridit-vyprsele-podrzeni.md](uc12-vyridit-vyprsele-podrzeni.md) | [rezervace](../diagrams/activity-rezervace.svg) |
| UC19 Prodat vozidlo | [uc19-uc23-prodej-a-predani.md](uc19-uc23-prodej-a-predani.md) | [prodej](../diagrams/activity-prodej.svg) |
| UC23 Předat vozidlo | [uc19-uc23-prodej-a-predani.md](uc19-uc23-prodej-a-predani.md) | [prodej](../diagrams/activity-prodej.svg) |

UC19 a UC23 sdílejí jeden dokument i jeden diagram, protože na sebe přímo navazují. Hranici mezi nimi tvoří podepsaná smlouva a stav *Prodáno*.

**UC12 nebyl mezi pěti klíčovými UC pro M1.** Vlastní specifikaci dostal až kvůli změně zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), protože se stal místem, kde se průběh dělí podle zaplacené zálohy. Součástí téhož dokumentu jsou i nové **UC29** a **UC30**, které z CR-01 vyplývají.

## Seznam případů užití

Číslo UC je stabilní stejně jako ID požadavků. Zrušený UC si své číslo ponechá.

| UC | Název | Aktéři | Požadavky | Poznámka |
| --- | --- | --- | --- | --- |
| UC01 | Založit vozidlo | Obchodník | F1, F2, F6, N9 | Lze i před přivezením vozidla. |
| UC02 | Zadat údaje komisního prodeje | Obchodník | F8 | `extend` UC01, podmínka: komisní prodej. |
| UC03 | Upravit vozidlo a přiložit doklady | Obchodník | F1, F3, F29 | |
| UC04 | Zapsat náklad na vozidlo | Obchodník, Pracovník přípravy | F4 | Oprávnění pracovníka přípravy je dál předpoklad týmu: odpověď na OT1 řekla jen to, že uživatele spravuje majitel. |
| UC05 | Změnit stav vozidla | Obchodník | kap. 2.1 katalogu, F16 | OT11 zodpovězena, přechody popisuje [specifikace UC05](uc05-zmenit-stav-vozidla.md). |
| UC06 | Vyhledat vozidlo | Obchodník, Pracovník přípravy | F5, N5 | |
| UC07 | Sjednat výkupní cenu | Obchodník | F7 | |
| UC08 | Schválit výkupní cenu nebo cenu protiúčtu | Seniorní obchodník | F7, F9 | |
| UC09 | Zaevidovat zájemce a domluvu | Obchodník | F10 | |
| UC10 | Podržet vozidlo pro zájemce | Obchodník | F11, F12, N5, L9 | OT12 uzavřena odpovědí CR-01/8: podržení je rezervace bez zaplacené zálohy. [Specifikace](uc10-podrzet-vozidlo.md). |
| UC11 | Naplánovat zkušební jízdu | Obchodník | F14 | `include` UC20. |
| UC12 | Vyřídit vypršelé podržení | Obchodník | F13, F30, F31, F34, F35 | Po [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) se dělí podle zaplacené zálohy. Má [vlastní specifikaci](uc12-vyridit-vyprsele-podrzeni.md). |
| UC13 | Potvrdit termín prohlídky | Obchodník | F17 | Navazuje na UC15. |
| UC14 | Prohlížet veřejnou nabídku | Zájemce | F15, F16, F18, L4, N7 | OT4 zodpovězena, F18 i L4 mají stav *potvrzeno*. |
| UC15 | Poslat dotaz nebo domluvit prohlídku | Zájemce | F17 | |
| UC16 | Evidovat inzerci vozidla | Obchodník | F19 | Priorita S. |
| UC17 | Přiřadit e-mail k zákazníkovi a vozidlu | Obchodník; Firemní e-mailová schránka | F20 | Priorita S. |
| UC18 | Zobrazit historii zákazníka | Obchodník | F21 | |
| UC19 | Prodat vozidlo | Obchodník | F8, F22 | `include` UC20. |
| UC20 | Identifikovat zákazníka z dokladu | (přes UC11, UC19) | F14, L2, L8 | Sdílený krok zkušební jízdy a prodeje. |
| UC21 | Poskytnout slevu | Seniorní obchodník | F25, F29 | `extend` UC19, podmínka: zákazník žádá slevu. |
| UC22 | Přijmout vozidlo na protiúčet | (přes UC19) | F9 | `extend` UC19. Vozidlo se zakládá jako nové a cenu schvaluje UC08. |
| UC23 | Předat vozidlo | Obchodník | F23, L5, L6 | |
| UC24 | Zaevidovat platbu | Účetní, Majitel; Účetní systém | F24, F26, L1, F34 | OT3 zodpovězena, L1 je *potvrzeno*, F24 zůstává *částečně* (rozpor ve způsobech platby). Kdo eviduje zálohu, je dál otevřené. Vypořádání zálohy řeší UC30, ne tento UC. |
| UC25 | Zobrazit upozornění | Obchodník | F13, F27, L5, L7, F31, F35 | Po [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) i upozornění na vypršelou rezervaci se zálohou a týdenní připomínka případů k dořešení. |
| UC26 | Zobrazit přehledy prodejů a marží | Majitel | F28 | Priorita S. Zda je vidí i seniorní obchodník, je otevřené. |
| UC27 | Zobrazit historii změn vozidla | Majitel | F29 | |
| UC28 | Spravovat uživatele a role | Majitel | N6, kap. 2.8 katalogu | OT1 zodpovězena: uživatele spravuje majitel. Oprávnění účetní a pracovníka přípravy odpověď neřeší. |
| UC29 | Rozhodnout o vypršelé rezervaci se zálohou | Seniorní obchodník | F32 | Nový z [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md). `extend` UC12, podmínka: rezervace má zaplacenou nevypořádanou zálohu. [Specifikace](uc12-vyridit-vyprsele-podrzeni.md). |
| UC30 | Vypořádat zálohu | Seniorní obchodník; vrácení zálohy jen Majitel | F33, L9 | Nový z [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), aktér potvrzen odpovědí CR-01/1. Samostatný úkon, nevzniká automaticky zrušením rezervace. [Specifikace](uc12-vyridit-vyprsele-podrzeni.md). |

Seniorní obchodník a majitel dědí všechny případy užití obchodníka (generalizace aktérů).

## Pokrytí požadavků

Funkční požadavky F1–F35 jsou pokryté všechny. F30, F31, F34 a F35 pokrývá UC12, F32 pokrývá UC29 a F33 pokrývá UC30. Legislativní L9 se promítá do UC10 (co zájemce odsouhlasí při sjednání zálohy) a UC30; dokud je ve stavu *otevřeno*, nenavrhuje se podle něj. Z nefunkčních a legislativních se do UC promítají N5, N6, N7, N9, L1, L2, L4–L8. Ostatní (N1–N4, N8, L3) jsou vlastnosti celého systému a v diagramu se nezobrazují.

## Otevřené body k diagramu

- Kdo eviduje zálohu: obchodník při podržení, nebo účetní? (F24, OT3)
- Smí pracovník přípravy měnit stav vozidla z „V přípravě“ na „Připraveno k prodeji“? (OT1, OT11)
- Vidí přehledy prodejů a marží i seniorní obchodník? (F28)
- Vidí obchodník případy k dořešení i u vozidel, která sám nesjednal? ([CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) to neurčuje; UC12 E12.2 s tím počítá.)
- Je propadnutí zálohy po 30 dnech úkon systému, nebo úkon seniorního obchodníka v UC30? (OT23 — podle odpovědi se liší, zda má UC30 v tomto případě vůbec aktéra.)
