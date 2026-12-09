# Slovník pojmů

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 22. 10. 2026 | Dokumentarista (JanotkaSim), Koordinátor (alesmares) | První verze. Sloučeny dva nezávislé návrhy slovníku z issue #6. Zdroje sjednoceny s konvencí [katalogu požadavků](katalog-pozadavku.md), odkazy Q1–Q29 přečíslovány na O1–O29. Sloučení provedeno s pomocí AI, obsah pojmů pochází od autorů výše. |
| 0.2 | 12. 11. 2026 | Jan Svoboda | Slovník sjednocen s [doménovým modelem tříd](../05-modely/domenovy-model.md) (#17): doplněna kapitola 12 se srovnáním všech 19 tříd a u pojmů, na které zákazník mezitím odpověděl (OT2, OT4, OT7), upraven stav. Žádný pojem nebyl přejmenován — model i slovník používaly shodné názvy. Připraveno s pomocí AI, každá změna stavu ověřena proti odpovědi v kap. 6 [katalogu](katalog-pozadavku.md). |
| 0.3 | 26. 11. 2026 | Jan Svoboda | Zapracována změna zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md): tři nové pojmy (*Rezervace k dořešení*, *Vypořádání zálohy*, *Rozhodnutí o rezervaci*), upřesněné definice pojmů *Záloha* a *Rezervace* a aktualizovaná kapitola 12 (21 tříd místo 19). Pojmy *Podržení*, *Rezervace* a *Záloha* zůstávají se stavem **otevřeno**, protože CR-01 uzavírá jen vazbu zálohy na rezervaci, nikoli vztah podržení a rezervace (OT22). Připraveno s pomocí AI, každá definice odvozena z konkrétní věty dopisu zákazníka. |
| 0.4 | 26. 11. 2026 | Jan Svoboda | Zapracovány [odpovědi zákazníka k CR-01](../06-zmeny/odpovedi-zakaznika-k-cr-01.md). **Uzavřena OT12:** podržení je rezervace bez zaplacené zálohy, pojmy *Podržení*, *Rezervace* a *Záloha* přestávají být otevřené. Doplněny pojmy *Propadnutí zálohy* a *Zálohová faktura*, upřesněno *Vypořádání zálohy*. Kapitola 12 upravena podle sloučení tříd Podržení a Rezervace (20 tříd). |
| 0.5 | 7. 12. 2026 | Jan Svoboda | Opraveny nálezy z [kontroly před M1](../01-rizeni/kontrola-pred-m1.md) ([#59](https://github.com/Svoby25/is_autobazar/issues/59)): doplněn pojem *Klient* a odlišen od *Zákazníka*, u *Obchodníka* zapsáno, že zákazník pro něj v odpovědích používá slovo „obchodní zástupce“. Srovnáno pořadí řádků v této tabulce ([#58](https://github.com/Svoby25/is_autobazar/issues/58)); obsah řádků se nemění. |
| 0.6 | 7. 12. 2026 | Jan Svoboda | Sjednocení pojmů po konsolidovaném modelu tříd ([#24](https://github.com/Svoby25/is_autobazar/issues/24), [#23](https://github.com/Svoby25/is_autobazar/issues/23)). Doplněny dva pojmy, které artefakty už používají, ale slovník je neměl: **Položka kontrolního seznamu** (nová třída v konsolidovaném modelu, rozdíl D4) a **Uživatel** (používá ho kap. 3 zadání, N6, N8 a UC28). Kapitola 12 přepsána na obě verze modelu — doménový má 20 tříd, konsolidovaný 22. Připraveno s pomocí AI; shoda názvů ověřena skriptem proti `diagrams/trid-domenovy.puml` a `diagrams/trid-konsolidovany.puml`, ne přepsáním z dokumentů. |
| 0.7 | 9. 12. 2026 | Martin Špaňúr | Oprava definice VIN. |

## 1. Účel a pravidla

Slovník je závazný seznam pojmů pro všechny artefakty. Co je tady, se jinde nesmí nazývat jinak. Synonyma se nezavádějí — pokud se objeví nový pojem, patří nejdřív sem.

Sloupce mají stejný význam jako v [katalogu požadavků](katalog-pozadavku.md):

- **Zdroj** říká, odkud definice pochází:
  - *PZ* = [původní zadání](../02-zadani/zadani-puvodni.md),
  - *O1–O29* = odpověď zákazníka se stejným číslem v [otázkách a odpovědích](../02-zadani/otazky-a-odpovedi.md),
  - *F/N/L* = požadavek v [katalogu](katalog-pozadavku.md),
  - *CR-01* = změna zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md),
  - *CR-01/1–CR-01/8* = [odpověď zákazníka](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) na doplňující otázky k CR-01,
  - *kap.* = kapitola [zadání v1.0](../02-zadani/zadani-v1.0.md),
  - *Tým* = doplnil tým.
- **Stav** říká, nakolik je pojem ověřený:
  - **potvrzeno** – zákazník to řekl nebo napsal,
  - **částečně** – jádro potvrdil zákazník, detail doplnil tým,
  - **předpoklad** – odvodil tým, zákazník zatím nepotvrdil,
  - **otevřeno** – pojem je v rozporu s odpovědí zákazníka nebo chybí rozhodnutí; odkazuje na otevřenou otázku (OT) v katalogu.

Slovník je sjednocen s [doménovým modelem tříd](../05-modely/domenovy-model.md), viz kapitola 12.

## 2. Vozidlo a jeho identifikace

| Pojem | Definice | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- |
| Vozidlo | Automobil evidovaný v systému. Záznam lze založit ještě před fyzickým přivezením. | PZ, F1–F3, O3, O4 | potvrzeno | |
| VIN | Jedinečný sedmnáctiznakový identifikátor vozidla tvořený písmeny a číslicemi. Hlavní identifikátor vozidla v systému. | F1 | potvrzeno | |
| SPZ | Státní poznávací (registrační) značka. Vozidlo ji nemusí mít, například při dovozu ze zahraničí. | F1 | potvrzeno | |
| Hrubý technický stav | Stručné orientační zhodnocení stavu vozidla při jeho založení. | PZ, F1 | potvrzeno | Liší se od podrobného technického stavu v nabídce a předávacím protokolu. |
| Technický stav | Popis stavu vozidla ve veřejné nabídce. Při předání se dokládá předávacím protokolem a odkazem na doklad STK. | F1, F15, L6, O3, O4, O28 | částečně | Požadovaná podrobnost evidence není potvrzená. |
| Tachometr | Stav najetých kilometrů. Zapisuje se do předávacího protokolu. | L6 | potvrzeno | |
| Náklady | Výdaje evidované u vozidla: oprava, převoz, příprava. | F4, O2 | potvrzeno | |

## 3. Typy prodeje a ceny

| Pojem | Definice | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- |
| Vlastní vozidlo | Vozidlo, které autobazar koupil a je jeho majitelem. | PZ, F6, O5 | potvrzeno | |
| Komisní prodej | Prodej vozidla cizího majitele, za který autobazar dostane marži. Vozidlo mu nepatří. Sjednává se minimální prodejní cena. | PZ, F6, F8, O5 | potvrzeno | Rozpor s O27 vyřešen odpovědí na OT4: zákazník musí o komisi vědět dopředu, informace patří do nabídky (F18, L4). |
| Komitent | Majitel vozidla v komisním prodeji, který ho autobazaru svěřil k prodeji. | F8, L4 | částečně | Pojem pochází ze zadání, zákazník ho v odpovědích nedefinuje. |
| Protiúčet | Vozidlo zákazníka přijaté jako část platby za jiné vozidlo. Zakládá se jako nové vozidlo napojené na původní prodej. | PZ, F6, F9, O5 | částečně | Napojení na původní prodej navrhl tým. Není potvrzeno, kdy se vozidlo stává majetkem autobazaru. |
| Výkupní cena | Cena, za kterou autobazar vozidlo vykoupil. Sjednává ji obchodník nebo majitel, schvaluje majitel nebo seniorní obchodník. | F1, F7, O3 | částečně | Vztah k pojmu „nákupní cena“ není vyjasněn. |
| Nákupní cena | Označení používané v kapitole 3 a v N7 vedle výkupní ceny. | kap. 3, N7 | otevřeno | Je to totéž co výkupní cena, nebo se liší u komise a protiúčtu? Nutno potvrdit a jeden z pojmů zrušit. |
| Cena protiúčtu | Hodnota, za kterou autobazar přijímá staré vozidlo zákazníka. Schvaluje ji majitel nebo seniorní obchodník. | F9 | potvrzeno | |
| Minimální prodejní cena | Spodní hranice stanovená komitentem u komisního prodeje. Systém nedovolí prodej pod ní. | F8, O3, O5 | částečně | Blokaci prodeje pod minimální cenou odvodil tým. |
| Pořizovací cena | Skutečná cena vozidla: výkupní cena plus všechny evidované náklady. | F4 | potvrzeno | |
| Marže | Rozdíl mezi prodejní a pořizovací cenou. U komisního prodeje jde o provizi autobazaru. | F4, F8, O2, O5 | částečně | Způsob výpočtu marže u komisního prodeje není popsán. |
| Sleva | Snížení prodejní ceny. Smí ji poskytnout jen seniorní obchodník nebo majitel, každá se zaznamená. | F25 | potvrzeno | |
| Úvěr | Splátkový prodej, který autobazar zprostředkovává. Spouští přísnější povinnosti podle AML. | F24, L2, O26 | potvrzeno | |

## 4. Zájemci, rezervace a domluvy

| Pojem | Definice | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- |
| Zájemce | Osoba, která projevila zájem o konkrétní vozidlo, ale zatím nekoupila. | PZ, F10, F12, O6, O7 | potvrzeno | Není určeno, kdy se zájemce stává zákazníkem. |
| Zákazník | Osoba, se kterou autobazar jedná o prohlídce, zkušební jízdě nebo prodeji. | kap. 2, F17, F21, O8, O14 | otevřeno | Není určeno, zda pojem zahrnuje každého zájemce. Nutno používat jednotně a odlišit od zájemce. |
| Domluva | Jakákoli dohoda se zájemcem: prohlídka, zkušební jízda, podržení, záloha, podpis. Eviduje se, kdo ji sjednal a kdy. | PZ, F10, O6 | potvrzeno | |
| Podržení | **Rezervace sjednaná „jen na slovo“, tedy bez zaplacené zálohy.** Po uplynutí sjednané doby systém upozorní obchodníka a nabídne vozidlo dalšímu v pořadí. | PZ, F10, F11, F13, O6, CR-01/8 | potvrzeno | Není to samostatný pojem vedle rezervace. OT12 a OT22 uzavřeny odpovědí „Podržení je jen na slovo bez zálohy“. V modelu tříd proto Podržení není samostatná třída. |
| Rezervace | Závazek, že vozidlo je drženo pro jednoho zájemce po individuálně sjednanou dobu. Nejvýše jeden zájemce má rezervaci v daném okamžiku, ostatní čekají v pořadí. Rezervace je *platná*, *k dořešení*, nebo *ukončená*. Bez zaplacené zálohy se jí říká **podržení**. | PZ, F12, F16, F30, O7, CR-01, CR-01/8 | potvrzeno | OT12 uzavřena. Rozdíl mezi podržením a rezervací je jen v tom, zda je u ní zaplacená záloha. |
| Rezervace k dořešení | Rezervace, jejíž sjednaná doba uplynula, ale u které je zaplacená a dosud nevypořádaná záloha. Systém ji sám neukončí, vozidlo zůstává rezervované a případ čeká na rozhodnutí majitele nebo seniorního obchodníka. | F30, F31, CR-01 | potvrzeno | Je to stav **rezervace**, nikoli vozidla. Nový stav vozidla se nezavádí. |
| Rozhodnutí o rezervaci | Záznam o tom, že majitel nebo seniorní obchodník rozhodl o prodloužení nebo zrušení rezervace k dořešení. Eviduje se druh rozhodnutí, autor a čas. | F32, CR-01 | potvrzeno | Obchodník, který rezervaci sjednal, o ní sám rozhodnout nemůže. |
| Pořadí zájemců | Fronta dalších zájemců o vozidlo, které je už rezervované. | PZ, F12, F13, O7 | potvrzeno | |
| Záloha | Platba přijatá předem v souvislosti s prodejem vozidla. Eviduje se u konkrétní rezervace a má stav: *zaplacená* a zda už byla *vypořádaná*. Za zaplacenou se považuje záloha, ke které je zálohová faktura s potvrzením o přijetí platby. U jedné rezervace je nejvýše jedna. | F10, F24, F34, O6, O13, CR-01, CR-01/4, CR-01/6 | potvrzeno | Zaplacená záloha je to, co odlišuje rezervaci od podržení. |
| Nevypořádaná záloha | Zaplacená záloha, o jejímž osudu ještě nebylo rozhodnuto. Dokud je u rezervace nevypořádaná záloha, nelze vozidlo po vypršení automaticky uvolnit. | F30, F34, CR-01 | potvrzeno | |
| Vypořádání zálohy | Samostatný úkon seniorního obchodníka, kterým se nevypořádaná záloha uzavře — započtením do kupní ceny, vrácením zájemci, nebo propadnutím. Vrátit zálohu smí jen majitel. Eviduje se, kdo ho provedl, kdy a jakým způsobem; původní údaje o úhradě zůstávají beze změny. | F33, CR-01, CR-01/1, CR-01/2 | částečně | Zrušení rezervace vypořádání nespouští. Zda se eviduje důvod (OT25) a zda majitel vrácení provede, nebo jen schválí (OT26), zákazník neuvedl. |
| Propadnutí zálohy | Vypořádání zálohy, při kterém záloha zůstává autobazaru. Nastává, není-li rezervace k dořešení vyřešena do 30 dní od uplynutí platnosti; vozidlo se pak uvolní do prodeje. | F35, L9, CR-01/3 | částečně | Zda propadnutí provede systém sám, nebo ho zaznamená seniorní obchodník, není určeno (OT23). Právní opora propadnutí není ověřena (OT24, L9). |
| Zálohová faktura | Účetní doklad k přijaté záloze. Teprve s ní a s potvrzením o přijetí platby se záloha považuje za zaplacenou. | F34, F26, CR-01/4 | potvrzeno | Navazuje na účetní systém Pohoda (F26). |
| Zkušební jízda | Jízda zájemce s vozidlem. Eviduje se datum, čas, vozidlo a údaje z osobního dokladu. Jízdy jsou vidět v kalendáři. | F14, O8, O14 | částečně | Kalendář navrhl tým. Rozsah údajů z dokladu viz OT7. |

## 5. Provoz autobazaru

| Pojem | Definice | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- |
| Klient | **Objednatel systému** — majitel autobazaru jako firma, pro kterou se systém dělá. Zadání a katalog ho tak označují v legislativních požadavcích („klient přijímá hotovost do 100 000 Kč“, L1, L2, L5) a u napojení na účetní systém (F26). Není to *Zákazník*, který od autobazaru kupuje vozidlo, ani *Majitel* jako role v systému. | kap. 1 zadání, L1, L2, L5, F26 | potvrzeno | Doplněno podle [#59](https://github.com/Svoby25/is_autobazar/issues/59). V textu určeném zákazníkovi se mu říká zadavatel. |
| Plocha | Fyzické prodejní místo, kde stojí vozidla k vidění. „Na ploše“ znamená fyzicky v autobazaru. | PZ, F5 | potvrzeno | |
| Doba na ploše | Počet dnů, po které je vozidlo v prodeji. Podle ní se hledají dlouho neprodaná vozidla. | F5, F27 | potvrzeno | |
| Příprava vozidla | Úklid, opravy, servis a další práce, než se vozidlo může ukázat zákazníkovi. Provádí ji pracovník přípravy. | kap. 3, F4 | potvrzeno | |
| Lze ukázat | Vozidlo je fyzicky na ploše, připravené, lze ho předvést i vyzkoušet. Systém tuto informaci u každého vozidla viditelně uvádí. | PZ, kap. 2, kap. 4.1 | potvrzeno | |
| Veřejná nabídka | Webová nabídka vozidel připravených k prodeji. Obsahuje cenu, popis, technický stav a fotografie. | F15, F16, O10 | potvrzeno | |
| Inzerát | Záznam o inzerci vozidla na konkrétním místě: web, noviny, plakát. Systém eviduje, kde inzerce běží, a po prodeji připomíná její stažení. | F19, O9 | potvrzeno | |
| Štítek za sklo | Tisknutelný štítek ve vozidle s informací o komisním prodeji a vlastníkovi. | L4 | potvrzeno | OT4 zodpovězena: informace o komisi se uvádí dopředu, nikoli až při prohlídce. |

## 6. Doklady a dokumenty

| Pojem | Definice | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- |
| Kupní smlouva | Dokument generovaný systémem z údajů o vozidle a zákazníkovi. | F22, O12 | částečně | Zákazník mluví o „nákupní smlouvě“. Potvrdit, zda jde o kupní smlouvu k prodeji vozidla. |
| Předávací protokol | Dokument vznikající při předání vozidla. Obsahuje stav tachometru, technický stav a odkaz na doklad STK. | F22, L6 | potvrzeno | |
| Technický průkaz | Hovorový název dokladu o vozidle, formálně osvědčení o registraci vozidla. Je nutný k prodeji a předání. | F3, F23 | otevřeno | Zákazník může myslet „malý“, nebo „velký“ technický průkaz. Zjistit, který. |
| Plná moc | Písemné zmocnění, kterým komitent opravňuje autobazar prodat jeho vozidlo. Součást kontrolního seznamu před předáním. | F8, F23 | potvrzeno | |
| Kontrolní seznam před předáním | Podepsaná smlouva, technický průkaz, u komise plná moc, zaplaceno, identifikace zákazníka. Bez splnění nelze vozidlo označit jako předané. | F23 | potvrzeno | |
| Položka kontrolního seznamu | Jedna odškrtnutelná položka kontrolního seznamu: podepsaná smlouva, technický průkaz, plná moc u komisního prodeje, zaplaceno, identifikace zákazníka. U každé je vidět, kdo ji potvrdil a kdy. | F23/3, [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | potvrzeno | Samostatný pojem až v [konsolidovaném modelu](../05-modely/trid-konsolidovany.md), rozdíl D4. [Doménový model](../05-modely/domenovy-model.md) drží seznam jako pět logických hodnot, které autora ani čas nenesou. |
| Údaje z osobního dokladu | Údaje evidované u zákazníka pro jeho identifikaci: jméno, příjmení, adresa a číslo dokladu. U zkušebních jízd navíc číslo řidičského průkazu a kontakt. | F14, L2, L8, O14, O26 | potvrzeno | OT7 zodpovězena: číslo řidičského průkazu se eviduje jen u zkušebních jízd, protože majitelem vozidla může být i člověk bez řidičského oprávnění. |

## 7. Role

| Pojem | Definice | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- |
| Majitel | Nejvyšší role. Rozhoduje o požadavcích, schvaluje ceny a slevy, spravuje uživatele a vidí přehledy. | kap. 3, kap. 8, kap. 9, O2, O23 | potvrzeno | |
| Seniorní obchodník | Obchodník s rozšířenými pravomocemi: schvaluje výkupní cenu a cenu protiúčtu, poskytuje slevy. | kap. 3, F7, F9, F25, O2 | potvrzeno | OT2 zodpovězena: o přidělení role rozhoduje majitel. |
| Obchodník | Sjednává výkupní cenu, spravuje zájemce, rezervace a zkušební jízdy. Neposkytuje slevy ani neschvaluje ceny. | kap. 3, O1, O2 | potvrzeno | Zákazník pro tuto roli v odpovědích používá slovo **„obchodní zástupce“** („auta mají přiřazeného obchodního zástupce“, OT12). Kap. 3 zadání žádnou takovou roli nemá, jde o totéž. Závazný název je *Obchodník*; nový pojem se nezavádí ([#59](https://github.com/Svoby25/is_autobazar/issues/59)). |
| Pracovník přípravy | Připravuje vozidla a zapisuje práce a náklady. Nevidí nákupní ceny ani marži. | kap. 3, F4 | předpoklad | Zákazník mluví o „pracovníkovi skladu a přípravy vozidel“. Potvrdit, zda jde o jednu roli, a sjednotit název. Oprávnění odvodil tým, viz OT1. |
| Účetní | Pracuje s platbami a účetními údaji. | kap. 3, O1, O2 | předpoklad | Oprávnění odvodil tým, viz OT1. |
| Uživatel | Zaměstnanec s vlastním účtem v systému. Jeden uživatel může mít více rolí současně a jeho oprávnění je sjednocením oprávnění těch rolí. Není to role, ale účet, kterému se role přidělují. | kap. 3 zadání, N6, N8, UC28 | potvrzeno | Zákazník ani zájemce uživatelé nejsou — do systému nevstupují, zájemce vidí jen veřejnou nabídku. Kdo uživatele zakládá, určila odpověď na OT1: majitel. |

Jeden zaměstnanec může mít více rolí.

## 8. Legislativní pojmy a zkratky

| Pojem | Definice | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- |
| STK | Stanice technické kontroly. Protokol z STK dokládá technický stav vozidla, odkazuje se na něj předávací protokol. | F3, L6 | potvrzeno | |
| Přepis | Změna majitele (provozovatele) vozidla v registru vozidel, podle zadání do 10 pracovních dnů. Vyřizují zaměstnanci autobazaru, systém pouze hlídá termín. | F27, L7, O29 | potvrzeno | |
| Záruka | Lhůta evidovaná u prodeje vozidla, jejíž konec systém hlídá. | L5, O28 | otevřeno | Zákazník uvádí 2 měsíce u ojetých a 2 roky u nových vozidel. Zákon dává spotřebiteli právo z vad 24 měsíců, u použitého zboží lze smluvně zkrátit nejvýše na 12 měsíců. Viz OT5. |
| AML | Zákon proti praní špinavých peněz. Autobazar zprostředkovávající úvěry je povinnou osobou a musí identifikovat zákazníky. | L2, L3 | potvrzeno | |
| Povinná osoba | Subjekt, kterému zákon AML ukládá povinnosti, mimo jiné identifikaci klienta a archivaci dokladů po dobu 10 let. | L2 | potvrzeno | |
| GDPR | Nařízení o ochraně osobních údajů. Určuje, co se smí o zákaznících ukládat a jak dlouho. | L8 | částečně | Doba uchování údajů o zákaznících, kteří nekoupili, není určena. Viz OT8. |

## 9. Stavy vozidla

Podle kapitoly 4.1 zadání v1.0. Stav *Staženo z prodeje* a přesné přechody navrhl tým, jsou **předpoklad** (OT11). Upřesní je activity diagramy v týdnu 6.

| Pořadí | Stav | Význam |
| --- | --- | --- |
| 1 | Evidováno | Údaje jsou v systému, vozidlo ještě není na ploše. |
| 2 | V přípravě | Vozidlo je na ploše, ale nelze ho ještě ukázat. |
| 3 | Připraveno k prodeji | Vozidlo lze ukázat a vyzkoušet. Je ve veřejné nabídce. |
| 4 | Rezervováno | Vozidlo drží konkrétní zájemce. |
| 5 | Prodáno | Smlouva je podepsána, čeká se na předání a vyřízení dokladů. |
| 6 | Předáno | Vozidlo je u zákazníka, běží záruka a hlídá se přepis. |
| — | Staženo z prodeje | Vozidlo vypadlo z nabídky, například ho komitent stáhl. |

## 10. Značení v dokumentech

| Označení | Význam |
| --- | --- |
| F / N / L | Předpona ID požadavku: funkční, nefunkční, legislativní. |
| M / S | Priorita: M = nutné pro první verzi, S = žádoucí do kompletní verze. |
| OT | Otevřená otázka v [katalogu požadavků](katalog-pozadavku.md), kapitola 5. |
| PZ | [Původní zadání](../02-zadani/zadani-puvodni.md). |
| O1–O29 | Odpověď zákazníka v [otázkách a odpovědích](../02-zadani/otazky-a-odpovedi.md). |

## 11. Pojmy k ověření se zákazníkem

Čtyři pojmy mají stav **otevřeno**. Dokud se nevyjasní, nesmí se podle nich navrhovat.

| Pojem | Co je potřeba rozhodnout | Otevřená otázka |
| --- | --- | --- |
| Nákupní cena vs. Výkupní cena | Je to jeden pojem? Pokud ano, jeden z nich zrušit. | — |
| Zákazník vs. Zájemce | Zahrnuje pojem zákazník každého zájemce? | — |
| Technický průkaz | Malý, nebo velký technický průkaz? | — |
| Záruka | Jakou záruku zákazník poskytuje a jak ji sladit se zákonem? | OT5 |

Tři z nich (Nákupní cena, Zákazník, Technický průkaz) nemají v katalogu vlastní otevřenou otázku. Patří tam doplnit.

**Uzavřeno ve verzi 0.4** — zákazník odpověděl na doplňující otázky k [CR-01](../06-zmeny/odpovedi-zakaznika-k-cr-01.md):

| Pojem | Odpověď | Otázka |
| --- | --- | --- |
| Podržení, Rezervace | „Podržení je jen na slovo bez zálohy.“ Je to jedna věc, lišící se zaplacenou zálohou. | OT22, **uzavírá OT12** |
| Záloha | Za zaplacenou se považuje záloha se zálohovou fakturou a potvrzením o přijetí platby; u rezervace je nejvýše jedna. | OT19, OT20 |
| Vypořádání zálohy | Vypořádává seniorní obchodník; vrátit může jen majitel. Zůstává *částečně* kvůli OT25 a OT26. | OT15, OT16 |

**Uzavřeno ve verzi 0.2** — zákazník odpověděl a stav pojmu se změnil na *potvrzeno*:

| Pojem | Odpověď | Otázka |
| --- | --- | --- |
| Komisní prodej, Štítek za sklo | Zákazník musí o komisi vědět dopředu; informace patří do nabídky i na vozidlo. | OT4 |
| Údaje z osobního dokladu | Číslo řidičského průkazu jen u zkušebních jízd. | OT7 |
| Seniorní obchodník | O přidělení role rozhoduje majitel. | OT2 |

**OT12 je uzavřená.** První odpověď („auta mají přiřazeného obchodního zástupce, ten to vše řeší“) určovala odpovědnou osobu, ne chování systému, a pojmy Podržení, Rezervace a Záloha proto zůstávaly otevřené od týdne 4. Doplňující otázka k CR-01 to vyřešila: *„Podržení je jen na slovo bez zálohy“* (CR-01/8). Podržení a rezervace jsou jedna věc a liší se zaplacenou zálohou. Promítlo se to do definic výše, do kapitoly 12 a do [doménového modelu](../05-modely/domenovy-model.md), kde Podržení přestává být samostatnou třídou.

## 12. Srovnání s modelem tříd

Sjednoceno podle #17, doplněno po [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), po [odpovědích zákazníka](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) a po [konsolidovaném modelu](../05-modely/trid-konsolidovany.md) (#23, #24).

Modely jsou dva a oba v repozitáři zůstávají. [Doménový model](../05-modely/domenovy-model.md) má **20 tříd** a mluví se nad ním se zákazníkem. [Konsolidovaný model](../05-modely/trid-konsolidovany.md) má **22 tříd** v plné UML notaci a slouží týmu ke kontrole, že struktura unese scénáře.

**Každá třída obou modelů má ve slovníku pojem stejného názvu.** Žádný pojem nebylo nutné přejmenovat a žádné synonymum se nezavádí. Tabulka níže je vygenerovaná z `diagrams/trid-domenovy.puml` a `diagrams/trid-konsolidovany.puml`, takže se s diagramy nemůže rozejít.

| Třída | Kapitola slovníku | Doménový | Konsolidovaný | Stav pojmu |
| --- | --- | --- | --- | --- |
| Domluva | 4 | ano | ano | potvrzeno |
| Komisní prodej | 3 | ano | ano | potvrzeno |
| Komitent | 3 | ano | ano | částečně |
| Kontrolní seznam před předáním | 6 | ano | ano | potvrzeno |
| Kupní smlouva | 6 | ano | ano | částečně |
| Náklady | 2 | ano | ano | potvrzeno |
| Obchodník | 7 | ano | ano | potvrzeno |
| Plná moc | 6 | ano | ano | potvrzeno |
| Položka kontrolního seznamu | 6 | — | ano | potvrzeno |
| Pořadí zájemců | 4 | ano | ano | potvrzeno |
| Protiúčet | 3 | ano | ano | částečně |
| Předávací protokol | 6 | ano | ano | potvrzeno |
| Rezervace | 4 | ano | ano | potvrzeno |
| Rozhodnutí o rezervaci | 4 | ano | ano | potvrzeno |
| Sleva | 3 | ano | ano | potvrzeno |
| Technický průkaz | 6 | ano | ano | otevřeno |
| Vozidlo | 2 | ano | ano | potvrzeno |
| Vypořádání zálohy | 4 | ano | ano | částečně |
| Zkušební jízda | 4 | — | ano | částečně |
| Zájemce | 4 | ano | ano | potvrzeno |
| Zákazník | 4 | ano | ano | otevřeno |
| Záloha | 4 | ano | ano | potvrzeno |

### Dvě třídy jsou jen v konsolidovaném modelu

| Třída | Proč přibyla | Rozdíl |
| --- | --- | --- |
| **Zkušební jízda** | Podle odpovědi na OT7 se číslo řidičského průkazu eviduje **jen u zkušebních jízd**. Jako atributy třídy Domluva by to znamenalo, že je systém vyžaduje i u prohlídky a u podpisu. | D3 |
| **Položka kontrolního seznamu** | F23/3 žádá, aby u každé položky bylo vidět, kdo ji potvrdil a kdy. Pět logických hodnot u třídy Kontrolní seznam to neunese. | D4 |

Oba pojmy jsou ve slovníku: *Zkušební jízda* v kapitole 4 už od v0.1, *Položka kontrolního seznamu* v kapitole 6 od v0.6. Doménový model je nezavádí a nemusí — na úrovni, na které se o něm mluví se zákazníkem, jsou to podrobnosti.

### Co třída není

**Podržení** samostatná třída není. Po odpovědi CR-01/8 je to rezervace bez zaplacené zálohy, takže se sloučilo do třídy Rezervace. Pojem ve slovníku zůstává, protože ho zákazník běžně používá.

Ani **Rezervace k dořešení**, **Propadnutí zálohy** a **Nevypořádaná záloha** nejsou třídy — jsou to hodnoty: `stav` u Rezervace, `způsob` u Vypořádání zálohy a odvozený příznak `/vypořádaná` u Zálohy. V konsolidovaném modelu jsou z nich výčtové typy a odvozené atributy.

**Role** kromě Obchodníka třídami nejsou. Oprávnění jsou v kap. 3 zadání a u části rolí nejsou potvrzená (OT1); model by jinak tvrdil víc, než zadání říká. Nově doplněný pojem **Uživatel** také třída není — je to účet, kterému se role přidělují, a správu uživatelů řeší UC28, ne doménová struktura.

### Pojmy ze slovníku, které v žádném modelu nejsou

Atributy vozidla (VIN, SPZ, technický stav, tachometr, ceny, marže — v konsolidovaném modelu jsou to atributy, ne třídy), provozní pojmy (Plocha, Doba na ploše, Příprava vozidla, Lze ukázat, Veřejná nabídka, Inzerát, Štítek za sklo), role kromě Obchodníka, Uživatel, Úvěr a legislativní zkratky. Důvody jsou v kapitole 3 doménového modelu a v kapitole 5 konsolidovaného; nejde o opomenutí.

### Kde model stojí na nepotvrzeném pojmu

Ze 22 tříd stojí **sedm na pojmu, který zákazník plně nepotvrdil**: dvě na pojmu ve stavu *otevřeno* (Zákazník, Technický průkaz) a pět ve stavu *částečně* (Komitent, Kupní smlouva, Protiúčet, Vypořádání zálohy, Zkušební jízda). Model je v těchto místech vede jako tečkované vztahy a netvrdí nic, co zákazník nepotvrdil. Sloupec *Stav pojmu* v tabulce výše je u každé třídy vidět, takže se dá při obhajobě ukázat, kde přesně nejistota je.
