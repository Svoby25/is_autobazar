# Analýza dopadu CR-01

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 26. 11. 2026 | Jan Svoboda | První verze analýzy dopadu k [CR-01](cr-01-vyprseni-rezervace-se-zalohou.md). Rozsah práce odvozen z dotčených artefaktů v repozitáři, pracnost je **odhad týmu**, nikoli nabídka. Připraveno s pomocí AI, seznam dotčených artefaktů ověřen vyhledáním všech výskytů pojmů *rezervace*, *podržení* a *záloha* v repozitáři. Podle [plánu semestru](../01-rizeni/plan-semestru.md) patří analýza dopadu vedoucí týmu, která ji zkontroluje a schválí. |

Zákazník v [CR-01](cr-01-vyprseni-rezervace-se-zalohou.md) žádá: „Prosím o posouzení, jak se tato změna promítne do dosavadního řešení, ceny a termínu.“ Tento dokument je odpověď. **Změna zatím není schválena**; artefakty v této větvi jsou návrh k odsouhlasení.

## 1. Shrnutí pro zákazníka

Změna je **proveditelná a nevyžaduje přepracování dosavadní analýzy**. Dotýká se jedné větve jednoho procesu — toho, co se stane po uplynutí doby rezervace — a přidává k ní evidenci stavu zálohy a rozhodnutí odpovědné role. Nic z dosud odsouhlaseného se neruší.

| Otázka zákazníka | Odpověď |
| --- | --- |
| Jak se změna promítne do řešení? | Přibývá 6 funkčních požadavků (F30–F35), 1 legislativní (L9, zatím nepotvrzený), 2 případy užití (UC29, UC30), 2 třídy v doménovém modelu a 6 pojmů ve slovníku. Jeden požadavek (F13) se zužuje. Zadání, katalog, slovník, specifikace UC a 5 diagramů se upravuje, nepřepisuje; nově vzniká jen specifikace UC12. Navíc se **slučuje třída Podržení do třídy Rezervace** — to je důsledek odpovědi zákazníka, ne samotné změny. Podrobně v kapitole 3. |
| Jak se promítne do ceny? | Odhad **17–28 člověkodnů** vývoje a testů nad rámec původního rozsahu, tedy zhruba 4–6 člověkotýdnů. Oproti první verzi analýzy přibyla lhůta s připomínáním a propadnutím a dělená oprávnění u vypořádání. Cenu nelze vyčíslit, dokud zákazník neuvede rozpočet — ten je stále otevřeným bodem kapitoly 9 zadání. Podrobně v kapitole 4. |
| Jak se promítne do termínu? | Při rozhodnutí do konce měsíce 1 (fáze upřesnění zadání) se změna vejde do první verze bez posunu termínu. Při pozdějším rozhodnutí hrozí posun o 2–4 týdny nebo přesun změny do kompletní verze. Podrobně v kapitole 5. |
| Co zákazník musí rozhodnout, aby se mohlo začít? | Osm otázek OT15–OT22 zákazník **zodpověděl** 26. 11. 2026. Z odpovědí vzešly čtyři nové; blokující jsou **OT23** (kdo propadnutí provede) a **OT24** (právní opora propadnutí). Podrobně v kapitole 6. |

## 2. Co změna znamená pro dosavadní návrh

Dosavadní návrh stojí na jednom pravidle: **u vozidla je nejvýše jeden platný závazek a po uplynutí jeho platnosti závazek zaniká sám**. CR-01 druhou polovinu tohoto pravidla ruší pro případ se zaplacenou zálohou. Závazek pak nezaniká uplynutím času, ale rozhodnutím člověka.

Pět důsledků, které jsou podstatné i mimo samotný scénář:

1. **Rezervace dostává vlastní stav.** Dosud stačilo vědět, do kdy platí. Nově musí systém rozlišit rezervaci *platnou*, *k dořešení* a *ukončenou*. Stav vozidla se ale nemění a nový stav vozidla se nezavádí — vozidlo zůstává *Rezervováno*, takže veřejná nabídka ani F16 se nemění.
2. **Záloha přestává být jen zápisem o přijaté platbě.** Má stav (zaplacená, vypořádaná) a vazbu na konkrétní rezervaci. Tím se v doménovém modelu uzavírá jedna ze dvou tečkovaných vazeb u OT12.
3. **Do procesu vstupuje druhá role.** Dosud celý průběh rezervace zvládl obchodník. Nově je v něm bod, kde musí rozhodnout majitel nebo seniorní obchodník, a druhý bod, kde zálohu vypořádá seniorní obchodník — s výjimkou vrácení, které si zákazník vyhradil pro sebe.
4. **Případ má lhůtu.** Rezervace k dořešení nesmí blokovat vozidlo déle než 30 dní; po tu dobu systém připomíná jednou týdně a po marném uplynutí lhůty záloha propadá a vozidlo se uvolní. Je to jediné místo změny, kde systém jedná sám od sebe, a právě proto je u něj otevřená otázka OT23.
5. **Podržení přestává být samostatným pojmem.** Odpověď „podržení je jen na slovo bez zálohy“ sloučila dva pojmy, které analýza od týdne 4 držela odděleně. V modelu tříd ubyla jedna třída a zmizel poslední tečkovaný vztah u příslibů.

**Co se nemění:** jediná platná rezervace u vozidla (F12), pořadí zájemců, individuálně sjednaná doba platnosti (F11), celý prodej a předání (UC19, UC23), veřejná nabídka a všechny legislativní požadavky.

## 3. Dotčené artefakty

Seznam vznikl vyhledáním všech výskytů pojmů *rezervace*, *podržení* a *záloha* v repozitáři, ne odhadem.

| Artefakt | Rozsah zásahu | Co se v něm mění |
| --- | --- | --- |
| [zadani-v1.0.md](../02-zadani/zadani-v1.0.md) | **střední** | Kap. 3 nový řádek oprávnění, kap. 4.3 požadavky F30–F34 a úprava F13, kap. 9 nové otevřené body. Verze 1.0 → 1.1. |
| [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md) | **střední** | Kap. 2.3 pět nových požadavků, kap. 5.3 sedmnáct nových akceptačních kritérií, kap. 6 osm nových otevřených otázek. Verze 0.5 → 0.7 (tabulka verzí katalogu byla mezitím srovnána podle #58). |
| [slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md) | **malý** | Nové pojmy *Rezervace k dořešení*, *Nevypořádaná záloha*, *Vypořádání zálohy*, *Rozhodnutí o vypršelé rezervaci*; úprava pojmů *Záloha* a *Rezervace*. Verze 0.2 → 0.3. |
| [vymezeni-rozsahu.md](../03-pozadavky/vymezeni-rozsahu.md) | **malý** | Rozsah modulu „Zájemci a rezervace“ se rozšiřuje o F30–F34. |
| [pripady-uziti.md](../04-pripady-uziti/pripady-uziti.md) | **malý** | Dva nové UC v seznamu, odkaz na specifikaci UC12. Verze 0.2 → 0.3. |
| [uc12-vyridit-vyprsele-podrzeni.md](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | **nový dokument** | Plná specifikace UC12 s větvením podle zálohy, včetně UC29 a UC30. |
| [uc10-podrzet-vozidlo.md](../04-pripady-uziti/uc10-podrzet-vozidlo.md) | **malý** | Alternativa A6, předpoklad P3, kapitoly 6 a 9. Verze 0.1 → 0.2. |
| [uc05-zmenit-stav-vozidla.md](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) | **malý** | Podmínka přechodu *Rezervováno → Připraveno k prodeji*, alternativa A2. Verze 0.1 → 0.2. |
| [akteri.md](../04-pripady-uziti/akteri.md) | **malý** | Cíl seniorního obchodníka a nejistý aktér UC30. Verze 0.1 → 0.2. |
| [vyber-klicovych-uc.md](../04-pripady-uziti/vyber-klicovych-uc.md) | **malý** | UC12 už není bez specifikace. |
| [domenovy-model.md](../05-modely/domenovy-model.md) | **střední** | Dvě nové třídy, atributy Rezervace a Zálohy, uzavření jedné vazby u OT12. Verze 0.2 → 0.4 (verze 0.2 patří vypořádání nálezů ze sekvencí podle #22, se kterým je změna sloučená). |
| [`diagrams/uc-diagram.puml`](../diagrams/uc-diagram.puml) | **malý** | Dva nové případy užití a jejich vazby. |
| [`diagrams/activity-rezervace.puml`](../diagrams/activity-rezervace.puml) | **střední** | Větev vypršení se dělí podle zálohy. |
| [`diagrams/seq-uc12-vyridit-vyprsele-podrzeni.puml`](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.puml) | **střední** | Nová větev se zálohou, rozhodnutím a vypořádáním. |
| [`diagrams/trid-domenovy.puml`](../diagrams/trid-domenovy.puml) | **střední** | Dvě třídy, nové atributy, plná vazba Záloha–Rezervace. |
| [registr-rizik.md](../01-rizeni/registr-rizik.md) | **malý** | Nová rizika R13 a R14, přepočítané počty u R1 a R10. |
| [`diagrams/seq-uc10-podrzet-vozidlo.puml`](../diagrams/seq-uc10-podrzet-vozidlo.puml) | **malý** | Podržení sloučeno do Rezervace; odpadl účastník i poznámka k OT12. |
| [uc09-zaevidovat-zajemce-a-domluvu.md](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) | **malý** | Uzavřena Q9.1, upřesněny alternativy A3 a A4. Verze 0.1 → 0.2. |

**Nedotčené:** [zadani-puvodni.md](../02-zadani/zadani-puvodni.md) a [otazky-a-odpovedi.md](../02-zadani/otazky-a-odpovedi.md) se podle pravidel nemění, jsou to záznamy toho, co zákazník řekl dřív. Specifikace [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) a [UC19/UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md), [activity-prodej.puml](../diagrams/activity-prodej.puml) a [seq-uc10](../diagrams/seq-uc10-podrzet-vozidlo.puml) zůstávají beze změny — vznik rezervace ani prodej se nemění.

## 4. Pracnost a cena

Odhad je **předpoklad týmu**. Vychází z rozsahu práce, ne z ceníku, protože ceník ani rozpočet zákazníka zatím nejsou známé (kap. 9 zadání, otevřený bod „Výše rozpočtu“).

| Oblast | Odhad | Poznámka |
| --- | --- | --- |
| Datový model: stav rezervace, stav a vypořádání zálohy, vazba Záloha–Rezervace, sloučení Podržení do Rezervace | 1–2 dny | Navazuje na F34 a na odpověď CR-01/8. |
| Vyhodnocení vypršení s větvením podle zálohy, stav *k dořešení*, blokace uvolnění | 3–5 dnů | Jádro F30. Včetně souběhu s UC10. |
| Upozornění a přehled případů k dořešení | 2–3 dny | F31, návaznost na F27 a UC25. |
| Rozhodnutí o prodloužení a zrušení, oprávnění rolí, záznam rozhodnutí | 1–2 dny | F32, UC29. |
| Samostatné vypořádání zálohy ve třech variantách, dělená oprávnění, návaznost na účetní systém | 4–6 dnů | F33, UC30. Horní hranice platí, pokud vypořádání a zálohová faktura vstupují i do Pohody (F26, F34). |
| Lhůta 30 dní, týdenní připomínka, propadnutí a uvolnění vozidla | 2–4 dny | F35. Rozpětí závisí na odpovědi na OT23: automatický úkon systému je dražší než záznam provedený člověkem. |
| Testy, akceptace a úprava dokumentace | 2–3 dny | 23 nových akceptačních kritérií. |
| **Celkem** | **17–28 dnů** | Zhruba 4–6 člověkotýdnů. |

Odhad už počítá s odpověďmi na OT15–OT22. Nezodpovězené **OT23** a **OT24** ho drží v rozpětí: podle OT23 se liší, zda propadnutí provede systém sám, a OT24 může přidat práci na doložení souhlasu zájemce (L9).

**K ceně.** Všech šest nových funkčních požadavků má prioritu **M**, takže podle kapitoly 8 zadání patří do první verze. Zadání zároveň říká, že při hrozbě překročení rozpočtu se snižuje rozsah požadavků s prioritou **S**, nikoli kvalita M požadavků. Pokud zákazník nechce rozpočet navýšit, jsou kandidáty na vypuštění tři S požadavky: **F19** (přehled, kde je vozidlo inzerováno), **F20** (e-maily z firemní schránky) a **F28** (přehledy prodejů a marží). Rozsahem zhruba odpovídají této změně. Jiná možnost je zařadit CR-01 do kompletní verze (měsíce 7–11) a v první verzi ponechat dosavadní F13.

## 5. Termín

| Kdy zákazník rozhodne | Dopad na termín |
| --- | --- |
| Do konce měsíce 1 (fáze upřesnění zadání) | **Bez posunu.** Změna se zapracuje do návrhu obrazovek i do první verze. Toto je doporučená varianta. |
| V průběhu měsíců 2–6 (první verze) | **Posun 2–4 týdny** u náhledové verze. Logika vypršení rezervace už bude hotová a bude se přepisovat, včetně testů. |
| Po dodání první verze | **Bez posunu první verze**, změna se zařadí do kompletní verze (měsíce 7–11). Zákazník ale do té doby jede podle dosavadního F13, tedy s rizikem, o kterém změna mluví. |

Termín dodání není podle kapitoly 8 zadání pevný, prioritou zákazníka je rozpočet. Proto je rozhodující ne tolik posun termínu, jako to, **co se z rozsahu vypustí**, pokud se rozpočet nemá zvýšit.

## 6. Co musí zákazník rozhodnout

Osm otázek z kapitoly 5 [CR-01](cr-01-vyprseni-rezervace-se-zalohou.md) zákazník [zodpověděl](odpovedi-zakaznika-k-cr-01.md) 26. 11. 2026. Odpověď na OT22 navíc uzavřela OT12, otevřenou od týdne 4, a tím i čtyři pojmy slovníku a poslední tečkované vztahy u příslibů v modelu.

Z odpovědí vzešly čtyři nové otázky. Seřazené podle toho, nakolik blokují práci:

| Priorita | Otázka | Co blokuje |
| --- | --- | --- |
| **blokující** | OT23 — je propadnutí zálohy po 30 dnech úkon systému, nebo seniorního obchodníka | Jediné místo, kde si odpověď (CR-01/3) a text CR-01 odporují. Rozhoduje o tom, co systém po 30 dnech udělá sám, a o rozpětí odhadu u F35. |
| **blokující** | OT24 — na čem propadnutí zálohy stojí právně | Záloha je obecně vratná, pokud se strany nedohodnou jinak. Bez ujednání se zájemcem je propadnutí vůči spotřebiteli sporné. Vede na požadavek **L9**, který je zatím ve stavu *otevřeno*. Není to právní posouzení. |
| střední | OT25 — eviduje se u vypořádání důvod | Co se u vypořádání ukládá a co jde do Pohody. |
| nízká | OT26 — majitel vrácení provede, nebo jen schválí | Nastavení oprávnění u UC30. |

## 7. Rizika změny

| Riziko | Dopad | Opatření |
| --- | --- | --- |
| ~~Vozidlo zůstane ve stavu *k dořešení* neomezeně dlouho.~~ **Ošetřeno** odpovědí CR-01/3: lhůta 30 dní, týdenní připomínka, poté propadnutí a uvolnění (F35). | — | Zbývá rozhodnout, kdo propadnutí provede (OT23). |
| Propadnutí zálohy nemá oporu v ujednání se zájemcem a autobazar si ponechá peníze bez právního titulu. | vysoký | Zodpovědět OT24 a nechat si propadnutí posoudit. Požadavek L9 je do té doby ve stavu *otevřeno*. Není to právní posouzení týmu. |
| Vypořádání zálohy se bude dít mimo systém a v evidenci zůstane nevypořádaná záloha navždy. | střední | Role i způsoby vypořádání jsou po odpovědích určené (F33). Přehled podle F31 musí ukazovat i zálohy čekající na vypořádání. |
| Změna se zapracuje jen do zadání a ne do modelu a diagramů. Artefakty se rozejdou — riziko R5 registru. | střední | Změna jde přes jednu větev a jeden pull request; rozdíl v něm je podkladem pro kontrolu. Matice trasovatelnosti (#28) musí pokrýt i F30–F34. |
| Tým rozhodne za zákazníka u OT15–OT22, protože se bez odpovědi nedá pokračovat. | vysoký | Požadavky a scénáře, které by to vyžadovaly, zůstávají označené jako předpoklad a nemají akceptační kritérium. Nové riziko R13 v [registru](../01-rizeni/registr-rizik.md). |

## 8. Doporučení týmu

1. **Změnu zapracovat.** Řeší skutečný obchodní problém a nevyžaduje přepsání dosavadní analýzy.
2. **Rozhodnout do konce fáze upřesnění zadání.** Pozdější rozhodnutí stojí 2–4 týdny navíc, protože se přepisuje už hotová logika.
3. **Zodpovědět OT23.** Je to jediné místo, kde si odpovědi a text změny odporují, a liší se podle něj i cena: automatické propadnutí po 30 dnech je dražší než záznam provedený člověkem.
4. **Nechat si právně posoudit propadnutí zálohy (OT24, L9).** Změna se poprvé dotýká nakládání s cizími penězi způsobem, který může mít dopad vůči spotřebiteli. Tým to posoudit nemůže; dokud se nevyjasní, je L9 ve stavu *otevřeno* a nenavrhuje se podle něj.
5. **Předem si vyjasnit, odkud se vezme rozpočet.** Buď se navýší, nebo se z první verze vypustí některý z S požadavků F19, F20, F28, nebo se změna zařadí až do kompletní verze. Po odpovědích odhad stoupl, takže je to naléhavější než ve verzi 0.1.

Co zákazník [odpověděl](odpovedi-zakaznika-k-cr-01.md), je zapracované; co odpovědi otevřely, je v kapitole 6.
