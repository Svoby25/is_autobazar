# Osnova závěrečné prezentace (M3)

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.2 | 7. 12. 2026 | Jan Svoboda | Opraven odkaz na stavovou skicu: soubor se jmenuje [stavova-skica.md](../05-modely/stavova-skica.md), ne `stavy-vozidla.md`, a pokrývá stavy vozidla i rezervace (pull request #68). Skica i [odhad UCP](../01-rizeni/odhad-ucp.md) (#70) jsou hotové, takže se z nepovinných doplňků staly řádné položky — skica v části 4, odhad UCP v části 8 a v části 7 jako podklad k tomu, že výši rozpočtu zákazník neuvedl. Názvy souborů ověřeny proti větvím obou pull requestů. |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze (#30). Sestaveno ze stavu repozitáře k 7. 12., z [plánu dokončení do M3](../01-rizeni/plan-do-m3.md), z akceptačních kritérií issues #30 a #32 a z tabulky týmu v [README](../README.md). Připraveno s pomocí AI; každý odkaz na artefakt ověřen proti souborům v repozitáři, otevřené body převzaty z kap. 6 [katalogu požadavků](../03-pozadavky/katalog-pozadavku.md), ne z paměti. Podle [plánu semestru](../01-rizeni/plan-semestru.md) patří úkol dokumentaristovi — **rozdělení částí na role níže je návrh ke schválení**, konkrétní jména přiděluje koordinátor. |

## 1. K čemu tahle osnova je

M3 je podle zadání předmětu **odevzdání a závěrečná konzultace**. Tým odevzdá finální dokumentaci a na konzultaci projde přímo v odevzdaných souborech zvolené řešení, zapracované opravy a otevřené otázky. Obhajuje se **individuálně**: každý člen mluví o tom, za co odpovídal, a musí umět říct, odkud to plyne (#32).

Osnova vzniká **před** finální dokumentací záměrně — určuje, v jakém pořadí se bude na artefakty ukazovat, takže podle ní lze dokumentaci poskládat, a ne naopak.

Závěry konzultace se zapisují do [záznamu předání](zaznam-predani.md), který je připravený jako šablona k vyplnění přímo během hovoru.

### 1.1 M2 a M3 jsou tentýž den

Oba milníky padají na **čtvrtek 10. 12. 2026**, M3 bezprostředně po M2. To mění obsah prezentace ve dvou věcech:

- **Změna zadání CR-01 se neprezentuje podruhé.** Celý její rozbor je obsahem M2 ([prezentace M2](m2-zmena-a-konzistence.md), vzniká souběžně). U M3 se na ni jen odkáže a ukáže se, co z ní zbylo ve výsledném modelu — viz část 5 níže, která je proto nejkratší.
- **Úvodní představení problému se zkracuje.** Posluchač ho před chvílí slyšel. Část 1 je připomenutí v jedné minutě, ne expozice.

Kdyby se M2 a M3 z jakéhokoli důvodu rozešly do dvou termínů, části 1 a 5 se rozšiřují — je to u nich poznamenáno.

### 1.2 Čas je předpoklad, ne zadání

Délka slotu pro M3 **není známa**. Minuty níže jsou rozpočet na **30 minut souvislého výkladu** plus neomezená diskuse nad soubory. U každé části je uvedeno, co se z ní vypouští, kdyby byl slot kratší. Rozpočet ověří koordinátor zkouškou na čas (#32).

## 2. Osnova v přehledu

| # | Část | Min. | Odpovídá role | Hlavní artefakt |
| --- | --- | --- | --- | --- |
| 1 | Problém zákazníka a rozsah | 3 | Vedoucí týmu / PO | [zadani-v1.0.md](../02-zadani/zadani-v1.0.md) |
| 2 | Z neúplného zadání k ověřeným požadavkům | 5 | Analytik + Dokumentarista | [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md) |
| 3 | Případy užití a scénáře | 5 | Analytik + Návrhář | [uc-diagram.svg](../diagrams/uc-diagram.svg) |
| 4 | Výsledný model | 5 | Návrhář | [trid-konsolidovany.md](../05-modely/trid-konsolidovany.md) |
| 5 | Změna zadání CR-01 — jen dopad | 3 | Analytik | [analyza-dopadu-cr-01.md](../06-zmeny/analyza-dopadu-cr-01.md) |
| 6 | Drží to pohromadě? Trasovatelnost | 3 | Tester / dokumentarista | [matice-trasovatelnosti.md](../06-zmeny/matice-trasovatelnosti.md) |
| 7 | **Co tým neví** | 4 | Vedoucí + Analytik | [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md) kap. 6 |
| 8 | Jak tým pracoval a co by udělal jinak | 2 | Koordinátor | [plan-do-m3.md](../01-rizeni/plan-do-m3.md) |
| — | Individuální obhajoba a diskuse | — | Všichni | podle dotazu |
| — | Zápis závěrů | — | Dokumentarista | [zaznam-predani.md](zaznam-predani.md) |

Součet souvislého výkladu: **30 minut.**

### 2.1 Odkazy, které zatím nikam nevedou

Osnova vzniká dřív než část artefaktů, na které ukazuje. V době psaní **nejsou v `main`** tyto soubory, a odkazy na ně se rozsvítí až po sloučení příslušných pull requestů:

| Soubor | Odkud přijde |
| --- | --- |
| [matice-trasovatelnosti.md](../06-zmeny/matice-trasovatelnosti.md) | #28, vzniká souběžně |
| [trid-konsolidovany.md](../05-modely/trid-konsolidovany.md) | #23, vzniká souběžně |
| [stavova-skica.md](../05-modely/stavova-skica.md) + [stavy-vozidla.svg](../diagrams/stavy-vozidla.svg), [stavy-rezervace.svg](../diagrams/stavy-rezervace.svg) | pull request #68, hotovo, čeká na sloučení |
| [odhad-ucp.md](../01-rizeni/odhad-ucp.md) | pull request #70, hotovo, čeká na sloučení |
| [m2-zmena-a-konzistence.md](m2-zmena-a-konzistence.md) | #29 prezentace M2 |
| [finalni-dokumentace.md](finalni-dokumentace.md) | #31 finální dokumentace |
| [plan-do-m3.md](../01-rizeni/plan-do-m3.md) | větev `30-plan-do-m3`, čeká na sloučení |
| [plan-oprav-po-m1.md](../01-rizeni/plan-oprav-po-m1.md) | pull request #64, schválený, čeká na sloučení |

Před odevzdáním je potřeba **odkazy projít znovu** — je to položka harmonogramu na čtvrtek ráno v [plánu dokončení do M3](../01-rizeni/plan-do-m3.md). Pořadí a závislosti jsou tamtéž.

## 3. Části podrobně

### Část 1 — Problém zákazníka a rozsah (3 min)

**Čím začít:** jednou větou ze zadání — majitel autobazaru potřebuje vědět, **které vozidlo může prodat a co bylo komu slíbeno**. Dnes má evidenci rozdělenou mezi tabulku, papírové složky a paměť obchodníků.

**Co ukázat:**

| Artefakt | Na co se na něm ukazuje |
| --- | --- |
| [zadani-puvodni.md](../02-zadani/zadani-puvodni.md) | Odkud se začínalo: text zákazníka, neúplný a místy rozporný. Neměněný. |
| [zadani-v1.0.md](../02-zadani/zadani-v1.0.md) | Co z toho tým udělal: role, požadavky F/N/L, rozsah, otevřené body v kap. 9. |
| [vymezeni-rozsahu.md](../03-pozadavky/vymezeni-rozsahu.md) | Co systém **nedělá** — hranice jsou výsledek, ne opomenutí. |

**Kdyby byl čas kratší:** vypustit `zadani-puvodni.md` a mluvit rovnou nad v1.0. Kdyby M3 neběželo hned po M2, naopak přidat minutu na popis zákazníka a uživatelů.

### Část 2 — Z neúplného zadání k ověřeným požadavkům (5 min)

**Čím začít:** zadání se nedoplňovalo domýšlením. Co zákazník neřekl, je v repozitáři vedeno jako otevřená otázka nebo předpoklad — a je to vidět v každé tabulce sloupcem *Stav*.

**Co ukázat:**

| Artefakt | Na co se na něm ukazuje |
| --- | --- |
| [otazky-a-odpovedi.md](../02-zadani/otazky-a-odpovedi.md) | Mechanismus: otázka → odpověď zákazníka → změna v požadavku. |
| [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md) | F/N/L požadavky s prioritou M/S, akceptační kritéria v kap. 5, stav *potvrzeno / částečně / otevřeno*. |
| [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md) kap. 5.9 | Požadavky, ke kterým kritérium zatím **napsat nejde**, a proč. |
| [slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md) | Jeden pojem = jedna definice; kap. 11 drží pojmy k ověření se zákazníkem. |
| [akteri.md](../04-pripady-uziti/akteri.md) | Role a jejich cíle, včetně toho, že oprávnění pracovníka přípravy a účetní jsou odvozená (OT1). |

**Dobrý konkrétní příklad na ukázku:** pojmy *podržení* a *rezervace*. Tým je dlouho vedl jako dvě věci (OT12), zákazník je v CR-01 zaměňoval, a teprve odpověď CR-01/8 „podržení je jen na slovo bez zálohy“ je sloučila do jednoho pojmu. Ve slovníku i v modelu tříd je ta změna vidět.

**Kdyby byl čas kratší:** vypustit `akteri.md` a `vymezeni-rozsahu.md`, nechat katalog a slovník.

### Část 3 — Případy užití a scénáře (5 min)

**Čím začít:** z požadavků se nedělaly obrazovky, ale případy užití. Klíčové UC tým vybíral podle rizika, ne podle počtu — kritérium výběru je zapsané.

**Co ukázat:**

| Artefakt | Na co se na něm ukazuje |
| --- | --- |
| [uc-diagram.svg](../diagrams/uc-diagram.svg) | Celek: aktéři a jejich případy užití. Zdroj je [uc-diagram.puml](../diagrams/uc-diagram.puml). |
| [vyber-klicovych-uc.md](../04-pripady-uziti/vyber-klicovych-uc.md) | Proč zrovna tyhle UC a ne jiné. |
| [pripady-uziti.md](../04-pripady-uziti/pripady-uziti.md) | Seznam UC a jejich vazba na požadavky. |
| [uc05-zmenit-stav-vozidla.md](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) | Stavy vozidla a podmínky přechodů. |
| [uc09-zaevidovat-zajemce-a-domluvu.md](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) | Kde v systému vzniká závazek vůči zájemci. |
| [uc10-podrzet-vozidlo.md](../04-pripady-uziti/uc10-podrzet-vozidlo.md) | Hlavní riziko zadání: aby jedno vozidlo nebylo slíbeno dvakrát (scénář E1). |
| [uc12-vyridit-vyprsele-podrzeni.md](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | Větvení po vypršení — místo, které změnilo CR-01. |
| [uc19-uc23-prodej-a-predani.md](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | Prodej a předání včetně kontrolního seznamu před předáním. |
| [activity-rezervace.svg](../diagrams/activity-rezervace.svg) | Průběh rezervace jako celek. |
| [activity-prodej.svg](../diagrams/activity-prodej.svg) | Průběh prodeje a předání. |

**Kdyby byl čas kratší:** ukázat UC diagram, UC10 a jeden activity diagram; zbylé specifikace jen vyjmenovat s tím, že jsou v odevzdaných souborech.

### Část 4 — Výsledný model (5 min)

**Čím začít:** model není překreslené zadání. Vznikal z toho, co musí fungovat ve scénářích, a sekvenční diagramy ho opravily — nález z review sekvence UC10 vedl ke změně scénáře, ne naopak.

**Co ukázat:**

| Artefakt | Na co se na něm ukazuje |
| --- | --- |
| [seq-uc01-zalozit-vozidlo.svg](../diagrams/seq-uc01-zalozit-vozidlo.svg) | Základní tok při založení vozidla. |
| [seq-uc10-podrzet-vozidlo.svg](../diagrams/seq-uc10-podrzet-vozidlo.svg) | Ověření platné rezervace při ukládání — oprava, která vznikla z review (#22, pull request #65). |
| [seq-uc12-vyridit-vyprsele-podrzeni.svg](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) | Větev se zaplacenou zálohou po CR-01. |
| [domenovy-model.md](../05-modely/domenovy-model.md) | Odpovědnosti tříd a jejich zdůvodnění. |
| [trid-konsolidovany.md](../05-modely/trid-konsolidovany.md) *(vzniká souběžně)* | Jeden sjednocený model tříd; viz část 7, bod B. |
| [trid-domenovy.svg](../diagrams/trid-domenovy.svg) | Diagram tříd. |
| [stavova-skica.md](../05-modely/stavova-skica.md) *(pull request #68)* | Stavová skica: přechody **vozidla** i **rezervace** ve dvou diagramech a zdůvodnění, proč jsou dva. |
| [stavy-vozidla.svg](../diagrams/stavy-vozidla.svg) | Stavy vozidla podle kap. 4.1 zadání v1.0; přechody jsou částečně předpoklad (OT11). |
| [stavy-rezervace.svg](../diagrams/stavy-rezervace.svg) | Stav *k dořešení* — přesně to, co přidala změna CR-01. Stav rezervace, ne vozidla. |

**Dobrý konkrétní příklad na ukázku:** dvojice stavových diagramů. Že *rezervace k dořešení* je stav rezervace a **ne** nový stav vozidla, je rozhodnutí, které se ze samotného textu CR-01 nepozná — teprve skica ho ukáže na jednom obrázku.

**Kdyby byl čas kratší:** ze sekvencí nechat jen UC10 a UC12.

### Část 5 — Změna zadání CR-01 — jen dopad (3 min)

**Tato část se u M3 neopakuje celá.** Rozbor změny, její pracnost, cena a termín jsou obsahem M2, který zazní bezprostředně předtím. U M3 se k ní tým vrací jen proto, aby ukázal **výsledek**.

**Čím začít:** jednou větou — zaplacená záloha mění rezervaci z nezávazného příslibu na závazek, který nesmí zaniknout bez rozhodnutí člověka.

**Co ukázat:**

| Artefakt | Na co se na něm ukazuje |
| --- | --- |
| [cr-01-vyprseni-rezervace-se-zalohou.md](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) | Co zákazník chtěl, odkud to plyne (jen zběžně, zaznělo u M2). |
| [odpovedi-zakaznika-k-cr-01.md](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) | Odpovědi CR-01/1–8, které uzavřely OT12, OT15–OT22. |
| [analyza-dopadu-cr-01.md](../06-zmeny/analyza-dopadu-cr-01.md) kap. 3 | Seznam dotčených artefaktů — a že jsou opravdu opravené. |

**Co je pointa:** změna se nezapracovala jen do textu požadavků. Prošla slovníkem, katalogem, čtyřmi specifikacemi UC, modelem tříd i diagramy, a je to dohledatelné v pull requestu, ne jen tvrzené.

**Kdyby M3 neběželo hned po M2:** tato část se rozšiřuje na 6–8 minut o obsah změny a o rozhodnutí zákazníka.

### Část 6 — Drží to pohromadě? Trasovatelnost (3 min)

**Čím začít:** tvrzení „analýza je konzistentní“ se nedá odprezentovat, dá se jen ukázat. K tomu slouží matice.

**Co ukázat:**

| Artefakt | Na co se na něm ukazuje |
| --- | --- |
| [matice-trasovatelnosti.md](../06-zmeny/matice-trasovatelnosti.md) *(vzniká souběžně)* | Řetěz požadavek → UC → scénář → sekvence → třída, pro každý požadavek. |
| [kontrola-pred-m1.md](../01-rizeni/kontrola-pred-m1.md) | Vlastní kontrola artefaktů proti definici „hotovo“ a její nálezy. |
| [plan-oprav-po-m1.md](../01-rizeni/plan-oprav-po-m1.md) | Co z nálezů se opravilo, co se vědomě neřešilo a proč. |

**Dobrý konkrétní příklad:** řádek požadavku F35 (propadnutí zálohy) — vede přes UC12 a sekvenci až ke třídě, ale legislativní opora L9 u něj zůstává otevřená. Matice tedy neukazuje jen, co drží, ale i kde řetěz končí otazníkem.

**Kdyby byl čas kratší:** vypustit kontrolu před M1 a plán oprav, nechat matici.

### Část 7 — Co tým neví (4 min)

**Tahle část není omluva na konec, je to samostatný bod osnovy.** Definice „hotovo“ v [README](../README.md) vyžaduje otevřené otázky místo domýšlení a pravidlo předmětu říká, že výstup AI není potvrzený požadavek zákazníka. Prezentace to musí unést nahlas.

**Čím začít:** všechno, co následuje, je v repozitáři zapsané jako otevřené — ne objevené teď při prezentaci.

#### A. Otevřené otázky na zákazníka

Zdroj: [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md) kap. 6.

| ID | Co není jasné | Dotčené |
| --- | --- | --- |
| **OT5** | Délka záruční lhůty. Zákazník uvádí 2 měsíce u ojetých vozidel, zákon dává spotřebiteli právo z vad 24 měsíců a u použitého zboží lze smluvně zkrátit nejvýše na 12. Odpověď zákazníka a legislativní požadavek **si odporují**. | L5 |
| **OT23** | Je propadnutí zálohy po 30 dnech automatický úkon systému, nebo ho musí zaznamenat seniorní obchodník? Odpověď CR-01/3 a text CR-01 se v tom rozcházejí. | F33, F35 |
| **OT24** | Na čem propadnutí zálohy stojí právně? Je lhůta a propadnutí součástí ujednání, které zájemce podepíše? | L9, F35 |
| **OT25** | Eviduje se u vypořádání zálohy důvod? Na tuto část otázky zákazník neodpověděl. | F33, F26 |
| **OT26** | Znamená „vrátit může jen majitel“, že majitel vrácení sám provede, nebo že ho jen schválí? | F33 |

**Co u toho říct:** OT23 a OT24 jsou podstatné, OT25 a OT26 lze doplnit později bez zásahu do jádra. Pořadí podle naléhavosti je v [analýze dopadu](../06-zmeny/analyza-dopadu-cr-01.md) kap. 6.

#### B. Požadavek, podle kterého se vědomě nenavrhuje

**L9 (propadnutí zálohy)** je v katalogu ve stavu **otevřeno**. Doplnil ho tým po odpovědi CR-01/3; není to právní posouzení a tým ho dělat nebude. Dokud se nevyjasní OT24, podle L9 se nenavrhuje — v modelu tedy chybí záměrně, ne opomenutím.

#### C. Co tým ví, že má slabé

| Co | Stav |
| --- | --- |
| **Připomínky z M1** | Prezentace M1 proběhla 19. 11., ale **nejsou zapsané žádné připomínky**. Nedá se odlišit, jestli žádné nepadly, nebo jestli padly a nikdo si je nezapsal. Viz [plan-oprav-po-m1.md](../01-rizeni/plan-oprav-po-m1.md) kap. 1. |
| **Dvě verze modelu tříd** | CRC model z pull requestu #63 a [doménový model](../05-modely/domenovy-model.md) vznikaly vedle sebe s různými pojmy. Sjednocení běží jako samostatný úkol (#23, #24) a výsledkem má být [trid-konsolidovany.md](../05-modely/trid-konsolidovany.md). |
| **Předpoklady místo odpovědí** | Oprávnění pracovníka přípravy a účetní (OT1), stavy vozidla a přechody (OT11), doba uchování údajů u nekupujících (OT8), rozsah údajů z dokladu (OT7). Všude je ve slovníku i v katalogu stav *předpoklad* nebo *částečně*. |
| **Rozpočet a pracnost** | Zákazník uvádí jako prioritu dodržení rozpočtu, ale **jeho výši neuvedl** — je to nezaškrtnutý otevřený bod v kap. 9 zadání. [Odhad UCP](../01-rizeni/odhad-ucp.md) proto nejde s ničím porovnat. Jeho dílčí odhad CR-01 se navíc rozchází s [analýzou dopadu](../06-zmeny/analyza-dopadu-cr-01.md) 1,6–2,6násobně a rozchod nezmizel. |
| **Rizika** | Co tým ví, že mu může ublížit, je v [registru rizik](../01-rizeni/registr-rizik.md) — mimo jiné R5 (artefakty se rozejdou) a R10 (rozsah se rozroste). |

**Kdyby byl čas kratší:** tato část se **nekrátí**. Krátí se části 1, 3 a 6.

### Část 8 — Jak tým pracoval a co by udělal jinak (2 min)

**Co ukázat:**

| Artefakt | Na co se na něm ukazuje |
| --- | --- |
| [README](../README.md) | Pravidla týmu, workflow přes větve a pull requesty, definice „hotovo“. |
| [plan-semestru.md](../01-rizeni/plan-semestru.md) | Původní plán po týdnech. |
| [plan-do-m3.md](../01-rizeni/plan-do-m3.md) | Jak se plán musel přepsat, když M2 i M3 padly na jeden čtvrtek. |
| [odhad-ucp.md](../01-rizeni/odhad-ucp.md) *(pull request #70)* | Ruční odhad pracnosti přes Use Case Points: jak se z počtu a složitosti UC dostal řádový rozsah práce. Je to **odhad týmu, ne nabídka zákazníkovi** — viz část 7, řádek *Rozpočet a pracnost*. |

**Co u toho říct nahlas:** AI se používala jako pomocný nástroj — na formulaci otázek, návrh struktury a hledání rozporů. U rozhodnutí, na kterých se podílela, je to uvedeno v tabulce verzí daného dokumentu spolu s tím, jak se ověřovalo. Výstup AI nikde nefiguruje jako potvrzený požadavek zákazníka.

**Kdyby byl čas kratší:** zůstává jen věta o použití AI a odkaz na plán.

## 4. Kdo co prezentuje

Rozdělení vychází z **odpovědnosti za artefakt**, ne z abecedy ani z rovnoměrného počtu minut. U M3 se obhajuje individuálně a kritérium #32 zní: *každý člen umí obhájit artefakty, za které odpovídal — proč to tak je a odkud to plyne*. Kdo něco dělal, ten to také obhajuje.

| Role podle [README](../README.md) | Odpovídá za (README) | Části osnovy | Min. |
| --- | --- | --- | --- |
| Vedoucí týmu / Product owner | Komunikace se zákazníkem, rozsah, finální rozhodnutí, prezentace milníků | 1, 7A, 7B | 3 + 3 |
| Analytik | Požadavky, případy užití, upřesňování se zákazníkem | 2 (požadavky), 3 (UC), 5 | 5 |
| Návrhář | UC diagram, activity, sekvenční a třídní diagramy | 3 (diagramy), 4 | 5 + 2 |
| Tester / dokumentarista | Akceptační kritéria, kontrola proti zadání, slovník, finální dokumentace | 2 (slovník, kritéria), 6, zápis do [záznamu předání](zaznam-predani.md) | 3 + 2 |
| Koordinátor | Kanban, termíny, schůzky, dodržování pravidel | 8, hlídání času, 7C | 2 + 2 |

**Konkrétní jména přiděluje koordinátor** na schůzce nad kanbanem; tabulka týmu v [README](../README.md) je k tomu podkladem. Role určuje, za co člen odpovídá, ne že dělá jen to — části 3 a 7 proto mají dva mluvčí a je potřeba předem domluvit, kdo přebírá slovo kde.

### 4.1 Na co se má každý připravit nad rámec své části

Kritéria #32 nejsou o přednesu, ale o otázkách. Každý člen musí nezávisle na své části zvládnout:

- **co zákazník řekl, co si tým domyslel a jak to ověřil** — u svých artefaktů jmenovitě, s odkazem na odpověď O*, CR-01/* nebo na stav *předpoklad*;
- **které rozpory v zadání zůstaly nevyřešené a proč** — minimálně OT5, OT23, OT24 a L9 z části 7;
- **kde v repozitáři to je** — konzultace probíhá přímo v odevzdaných souborech, takže se na artefakt musí dát rychle kliknout.

## 5. Čím prezentace končí

1. **Dotazy a individuální obhajoba.** Bez pevné délky.
2. **Zápis závěrů do [záznamu předání](zaznam-predani.md).** Zapisuje dokumentarista průběžně během konzultace, ne zpětně.
3. **Označení odevzdaného stavu tagem `M3`** podle pravidel verzování v [README](../README.md).

## 6. Co tato osnova nepokrývá

- **Obsah finální dokumentace (#31).** Osnova určuje pořadí a výběr artefaktů, ne text dokumentace.
- **Délku slotu.** Rozpočet 30 minut je předpoklad týmu, viz kap. 1.2.
- **Konkrétní řešitele.** Role jsou z [README](../README.md) a z [plánu semestru](../01-rizeni/plan-semestru.md), jména přiděluje koordinátor.
- **Zkoušku na čas.** Patří do #32; dokud neproběhne, jsou minuty odhad.
- **Artefakty, které ještě nejsou v `main`.** Jejich seznam je v kap. 2.1. Stavová skica a odhad UCP jsou hotové a čekají v pull requestech #68 a #70; matice trasovatelnosti, konsolidovaný model tříd a prezentace M2 jsou zařazené podle [plánu dokončení](../01-rizeni/plan-do-m3.md). Pokud některý z nich nevznikne, patří do části 7, ne do částí 4, 6 a 8.
