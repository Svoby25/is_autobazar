# Doménový model — odpovědnosti tříd

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.5 | 7. 12. 2026 | Jan Svoboda | Opraven nález [#73](https://github.com/Svoby25/is_autobazar/issues/73) z [matice trasovatelnosti](../06-zmeny/matice-trasovatelnosti.md), kap. 5.3: třída **Domluva** věcně pokrývá prohlídku i zkušební jízdu, ale ve sloupci *Zdroj* měla uvedené jen F10. Doplněno **F14 a F17** v kap. 2.2 a v kap. 4. Odpovědnost třídy ani struktura modelu se nemění — chyběl jen zápis zdroje. |
| 0.4 | 26. 11. 2026 | Jan Svoboda | Zapracovány [odpovědi zákazníka k CR-01](../06-zmeny/odpovedi-zakaznika-k-cr-01.md). **Třída Podržení se slučuje do třídy Rezervace** — zákazník potvrdil, že podržení je rezervace bez zaplacené zálohy (CR-01/8). Tím je **OT12 uzavřena** a z modelu mizí poslední tečkovaný vztah u příslibů. Doplněny atributy podle odpovědí (zálohová faktura u Zálohy, propadnutí u Vypořádání). Připraveno s pomocí AI, sloučení odvozeno z jediné věty zákazníka a je nejvýraznější strukturální změnou modelu — patří proto do kontroly jako první. |
| 0.3 | 26. 11. 2026 | Jan Svoboda | Zapracována změna zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md): dvě nové třídy (Vypořádání zálohy, Rozhodnutí o rezervaci), stav u Rezervace a Zálohy a **plná asociace Záloha — Rezervace** místo dosavadního tečkovaného vztahu „účinek neurčen“. Tím se uzavírá jedna ze dvou vazeb otevřené otázky OT12; vztah Podržení — Rezervace zůstává tečkovaný (OT22). Připraveno s pomocí AI, každá nová odpovědnost ověřena proti konkrétní větě dopisu zákazníka. **Zákazník o zapracování CR-01 zatím nerozhodl.** |
| 0.2 | 23. 11. 2026 | Jan Svoboda | Vypořádány nálezy ze sekvenčních diagramů (#22): doplněna kapitola 8, omezení unikátnosti VIN u atributu a vědomé vynechání upozornění v kapitole 3. Struktura tříd ani vazby se nemění. |
| 0.1 | 12. 11. 2026 | Jan Svoboda | První verze (#16). Doprovodný text k [doménovému diagramu tříd](../diagrams/trid-domenovy.svg), na který diagram odkazuje: odpovědnosti tříd, zdroje atributů, omezení modelu a vysvětlení poznámek P1–P3 a Q1–Q4 z diagramu. Připraveno s pomocí AI, každá odpovědnost ověřena proti konkrétnímu požadavku, scénáři nebo odpovědi zákazníka; co se ověřit nedalo, je vedeno jako otevřená otázka v kap. 5. |

## 1. K čemu model slouží

Model zachycuje **pojmy a jejich vztahy**, ne návrh databáze ani implementaci. Nejsou v něm operace, datové typy ani klíče. Slouží ke třem věcem:

1. Ověřit, že analýza unese situace ze scénářů — hlavně více zájemců o jedno vozidlo a tři formy prodeje.
2. Držet pojmy jednotné se [slovníkem](../03-pozadavky/slovnik-pojmu.md) a [katalogem požadavků](../03-pozadavky/katalog-pozadavku.md).
3. Být podkladem pro sekvenční diagramy (#21) a konsolidovaný model v plné UML notaci (#23).

Rozsah odpovídá jádru scénářů pro M1. Účetnictví, správa účtů a inzerce rozpracované nejsou.

## 2. Odpovědnosti tříd

Každá třída má jednu až dvě věty o tom, za co v systému odpovídá, a zdroj, ze kterého odpovědnost plyne. **Žádná třída tu nemá odpovědnost, kterou nepodpírá požadavek, scénář nebo odpověď zákazníka.**

### 2.1 Vozidlo a formy prodeje

| Třída | Za co odpovídá | Zdroj |
| --- | --- | --- |
| **Vozidlo** | Drží identitu a aktuální stav předmětu obchodu: čím je jednoznačně určené (VIN), v jakém je stavu a zda ho lze ukázat zákazníkovi. Je středem celého modelu — váže na sebe náklady, domluvy, závazky, prodej i doklady. | F1, F2, F5, F6, kap. 4.1 zadání, [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) |
| **Náklady** | Evidují jednotlivý výdaj na vozidlo (oprava, převoz, příprava), aby šlo spočítat skutečnou pořizovací cenu, a ne jen nákupní. | F4, O2 |
| **Komisní prodej** | Drží podmínky, za kterých autobazar prodává cizí vozidlo: minimální prodejní cenu a marži. Podle nich systém odmítne prodej pod minimem. | F8, O5, [UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) A19.1 |
| **Komitent** | Zastupuje vlastníka vozidla v komisi. Do systému sám nevstupuje, je o něm pouze evidence. | F8, L4, [akteri.md](../04-pripady-uziti/akteri.md) |
| **Plná moc** | Dokládá, že autobazar smí cizí vozidlo prodat. Je povinnou položkou kontrolního seznamu u komisního prodeje. | F8, F23/2, O12 |
| **Protiúčet** | Zaznamenává, že zákazník dal své vozidlo jako část platby, a za jakou cenu je autobazar přijal. Přijaté vozidlo vzniká jako **nové Vozidlo** napojené na původní prodej. | F9, O5 |

### 2.2 Zájemci a přísliby

| Třída | Za co odpovídá | Zdroj |
| --- | --- | --- |
| **Zájemce** | Zastupuje člověka, který projevil zájem o konkrétní vozidlo, ale zatím nekoupil. Umožňuje dohledat, komu se co slíbilo, i když obchodník chybí. | F10, F12, O6, O7 |
| **Domluva** | Zaznamenává jednotlivou dohodu se zájemcem — prohlídku, zkušební jízdu, podržení, zálohu, podpis — včetně toho, kdo ji sjednal a kdy. Je to paměť firmy místo paměti obchodníka. Pokrývá tedy i **termín prohlídky** (F17) a **zkušební jízdu** (F14); [konsolidovaný model](trid-konsolidovany.md) z ní pro zkušební jízdu odvozuje potomka (rozdíl D3). | F10, F14, F17, O6, [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) |
| **Rezervace** | Jediný závazek vůči zájemci: že vozidlo je drženo právě pro něj po **individuálně sjednanou dobu**, a v jakém je ten závazek stavu — *platná*, *k dořešení*, *ukončená*. Zodpovídá za pravidlo, že platná rezervace je u vozidla nejvýše jedna; rezervace *k dořešení* blokuje stejně jako platná. Bez zaplacené zálohy se jí v provozu říká **podržení**. | F11, F12, F30, O6, O7, CR-01, CR-01/8, [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) |
| **Rozhodnutí o rezervaci** | Zaznamenává, že majitel nebo seniorní obchodník rozhodl o prodloužení nebo zrušení vypršelé rezervace se zaplacenou zálohou — co rozhodl, kdo a kdy. Existuje proto, že zákazník takové rozhodnutí vědomě odebral obchodníkovi. | F32, CR-01, [UC29](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) |
| **Pořadí zájemců** | Udržuje frontu dalších zájemců u jednoho vozidla, aby po zániku závazku bylo komu vozidlo nabídnout. Pořadí patří vozidlu, ne zájemci. | F12, F13, O7 |
| **Obchodník** | V modelu vystupuje jako autor záznamu — u koho je vidět, kdo domluvu a kdo rezervaci sjednal a kdo změnu provedl. Role a oprávnění model nemodeluje. | F10/3, F29, F31/1 |

### 2.3 Prodej a předání

| Třída | Za co odpovídá | Zdroj |
| --- | --- | --- |
| **Zákazník** | Zastupuje osobu, se kterou autobazar uzavírá obchod, a nese údaje potřebné pro smlouvu a pro identifikaci podle AML. | F21, L2, L8, O14 |
| **Kupní smlouva** | Zaznamenává uzavřený obchod mezi autobazarem a zákazníkem o konkrétním vozidle. Její podpis je okamžik, kdy se vozidlo stává prodaným. | F22, O12, [UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) |
| **Předávací protokol** | Dokládá, v jakém stavu bylo vozidlo předáno — technický stav, tachometr a odkaz na doklad STK. Bez těchto údajů nelze protokol vystavit. | F22/2, L6 |
| **Kontrolní seznam před předáním** | Odpovídá za to, že se vozidlo nepředá bez potřebných podkladů. Dokud není splněný, systém blokuje přechod do stavu *Předáno*. | F23, [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) E23.2 |
| **Technický průkaz** | Doklad o vozidle, který je nutný k prodeji a předání a je položkou kontrolního seznamu. | F3, F23 |
| **Sleva** | Zaznamenává snížení prodejní ceny včetně toho, kdo ji zadal, kdy a v jaké výši. Existuje proto, aby slevy nebyly mimo kontrolu. | F25, O2, O16 |
| **Záloha** | Zaznamenává platbu přijatou předem v souvislosti s prodejem vozidla a drží její stav: *zaplacená* a zda už byla *vypořádaná*. Podle tohoto stavu se po vypršení rezervace rozhoduje, co se s vozidlem stane. | F10, F24, F34, O6, CR-01 |
| **Vypořádání zálohy** | Dokládá, že nevypořádaná záloha byla uzavřena — kým, kdy a jakým způsobem: započtením do kupní ceny, vrácením zájemci, nebo propadnutím. Je to **samostatný záznam**, ne změna zálohy: původní údaje o úhradě zůstávají nedotčené, protože zákazník nechce „automatické vracení peněz ani ztrátu původních údajů o úhradě“. | F33, F35, CR-01, CR-01/1, CR-01/2, [UC30](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) |

## 3. Co model záměrně nezachycuje

| Co | Proč |
| --- | --- |
| Role jako samostatné třídy | Oprávnění jsou v kap. 3 zadání v1.0 a u části rolí nejsou potvrzená (OT1). Model by jinak tvrdil víc, než zadání říká. |
| Platbu jako proces | Evidenci platby řeší UC24 a napojení na účetní systém Pohoda (F26, OT6). Model drží jen Zálohu jako doloženou skutečnost. |
| Inzerát a veřejnou nabídku | Priorita S (F19, F20) nebo vlastnost zobrazení, ne doménový pojem jádra scénářů. |
| Stav jako samostatnou hierarchii tříd | Stav je atribut Vozidla. Přechody popisuje [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md), ne struktura tříd. |
| Upozornění | F13/1 a F27 žádají upozornění na vypršené podržení, nevyřízené doklady, neprovedený přepis a dlouho neprodaná vozidla. Jde o zobrazení odvozené z dat, která model už drží (platnost do, stav, kontrolní seznam, datum přepisu), ne o samostatný doménový pojem — slovník ho také nemá. Zachycení jako třídy by dávalo smysl, až kdyby se upozornění měla evidovat; to je otázka Q5 v kapitole 8. UC25 navíc není mezi klíčovými UC pro M1. |
| Vlastní vozidlo / komisní / protiúčet jako podtřídy Vozidla | Původ a vlastnictví se mohou v čase měnit — vozidlo přijaté na protiúčet se stane vlastním a může jít dál do prodeje. Neměnné podtřídy by to znemožnily. Proto je *typ prodeje* atribut (P1). |

## 4. Zdroje atributů

Atributy jsou jen ty, které vyplývají ze zadání nebo ze scénářů.

| Třída | Atribut | Zdroj |
| --- | --- | --- |
| Vozidlo | VIN, SPZ (nepovinná), hrubý technický stav, výkupní cena | F1, O4 |
| Vozidlo | VIN je **jednoznačný identifikátor** — druhé vozidlo se stejným VIN systém odmítne (F1/2) | F1, kritérium F1/2 |
| Vozidlo | technický stav | F15, L6 |
| Vozidlo | stav | kap. 4.1 zadání, OT11 |
| Vozidlo | typ prodeje | F6, O5 |
| Vozidlo | prodejní cena | F15, F25 |
| Vozidlo | /pořizovací cena (odvozená) | F4 — výkupní cena plus všechny náklady |
| Náklady | druh výdaje, částka | F4, O2 |
| Komisní prodej | minimální prodejní cena, marže | F8, O3, O5 |
| Protiúčet | cena protiúčtu | F9 |
| Domluva | druh domluvy, obsah domluvy, sjednáno kdy | F10, F14, F17, O6 — *druh domluvy* rozlišuje mimo jiné prohlídku (F17) a zkušební jízdu (F14) |
| Rezervace | platnost do | F11, F12, O6 — po sloučení s Podržením (CR-01/8) |
| Kupní smlouva | podepsána | F22, O12 |
| Předávací protokol | technický stav, tachometr, odkaz na doklad STK | L6 |
| Kontrolní seznam | podepsaná smlouva, technický průkaz, plná moc u komise, zaplaceno, identifikace zákazníka | F23 |
| Sleva | výše, zadána kdy | F25 |
| Záloha | částka | F24 |
| Záloha | uhrazeno kdy, způsob úhrady | F33/2 — údaje, které musí po zrušení rezervace zůstat beze změny |
| Záloha | stav (zaplacená / vypořádaná) | F34, CR-01 |
| Záloha | zálohová faktura | F34, CR-01/4 — doklad, bez kterého záloha není zaplacená |
| Rezervace | stav (platná / k dořešení / ukončená) | F30, F35, CR-01 |
| Rozhodnutí o rezervaci | druh (prodloužení / zrušení), rozhodnuto kdy | F32, CR-01 |
| Vypořádání zálohy | způsob vypořádání, vypořádáno kdy | F33, CR-01 |

Po [odpovědích zákazníka](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) mají atributy ze změny CR-01 i své hodnoty: způsob vypořádání je **započtení do kupní ceny, vrácení zájemci, nebo propadnutí** (CR-01/2), stav zálohy se opírá o **zálohovou fakturu s potvrzením o přijetí platby** (CR-01/4). Model hodnoty vyjmenovává v poznámkách, ne jako výčtové typy — na doménové úrovni to stačí a konsolidovaný model (#23) je převede do plné UML notace.

**Pořizovací cena** je jediný odvozený atribut (značený `/`). Způsob výpočtu marže u komisního prodeje zadání nepopisuje, proto marže u Komisního prodeje odvozená není — je to zadaná hodnota.

## 5. Předpoklady a otevřené otázky

[Diagram](../diagrams/trid-domenovy.svg) na tuto kapitolu odkazuje. Tečkované vztahy v něm označují otevřenou otázku, nikoli potvrzenou asociaci.

### 5.1 Předpoklady týmu (P1–P3)

| ID | Předpoklad | Proč je to jen předpoklad |
| --- | --- | --- |
| **P1** | Vozidlo může mít více záznamů o komisní dohodě (`1 -- 0..*`). | Zadání neříká, zda se komisní dohoda u vozidla může opakovat, například po vrácení komitentovi a novém svěření. Násobnost `0..*` tuto možnost nechává otevřenou, místo aby ji vyloučila. |
| **P2** | Vozidlo může být předmětem více kupních smluv (`1 -- 0..*`). | Pokrývá opakovaný prodej téhož vozidla, například po přijetí na protiúčet. Zadání opakovaný prodej neřeší. |
| **P3** | Kontrolní seznam je u smlouvy nejvýše jeden aktuální (`1 -- 0..1`). | F23 mluví o jedné kontrole před předáním. Zda se při odloženém předání zakládá nová, zadání neříká. |

### 5.2 Otevřené otázky (Q1–Q4)

| ID | Otázka | Čeho se v diagramu týká | Dopad |
| --- | --- | --- | --- |
| **Q1** | Podle jakého pravidla se řadí pořadí zájemců a eviduje se historie jeho změn? Odpověď O7 potvrzuje jen to, že pořadí existuje. FIFO se nezavádí. | `Pořadí zájemců -- Zájemce {ordered, unique}` | Model drží pořadí jako uspořádanou množinu bez pravidla řazení. |
| **Q2** | Jak spolu souvisí Zájemce a Zákazník — je to jeden záznam ve dvou rolích, nebo dva? Slovník otázku vede jako otevřenou. | `Zájemce .. Zákazník`, `Zákazník -- Kupní smlouva`, `Zákazník -- Záloha` | Dokud se nerozhodne, nelze sloučit historii zájmu a historie nákupů podle F21. |
| **Q3** | Kdy se vozidlo přijaté na protiúčet stává majetkem autobazaru, jak se počítá doplatek a co se stane s novým záznamem, když se prodej zruší? | `Protiúčet -- Vozidlo`, `Kupní smlouva -- Protiúčet` | Model zakládá přijaté vozidlo jako nové, ale okamžik převodu vlastnictví neurčuje. |
| **Q4** | Patří doklad (plná moc, technický průkaz, předávací protokol) k vozidlu, ke smlouvě, nebo ke komisní dohodě? Zadání dokládá jen to, že existovat musí. | `Komisní prodej -- Plná moc`, `Vozidlo -- Technický průkaz`, `Kupní smlouva -- Předávací protokol` | Vazby dokladů jsou v modelu vedeny tak, jak je vyžadují scénáře, ne jako potvrzené pravidlo. |

### 5.3 OT12 — podržení, rezervace a záloha (uzavřeno)

Diagram vede mezi **Podržením a Rezervací** tečkovaný vztah s popiskem „vztah nevyjasněn“ a mezi **Zálohou a Rezervací** vztah „účinek neurčen“. Je to nejdůležitější otevřené místo celého modelu.

První odpověď na OT12 zněla: *„Auta mají přiřazeného obchodního zástupce, ten to vše řeší.“* Určovala **odpovědnou osobu, nikoli chování systému**, a model proto musel od týdne 4 nechávat vztah Podržení — Rezervace tečkovaný a netvrdit, že jde o totéž.

**Doplňující otázka k CR-01 to uzavřela.** Zákazník odpověděl: *„Podržení je jen na slovo bez zálohy“* (CR-01/8). Z toho plyne, že nejde o dva pojmy, ale o jeden závazek se dvěma provozními názvy. Model se podle toho mění:

- **Podržení přestává být samostatnou třídou** a slučuje se do třídy Rezervace. Atribut *platnost do* přechází na Rezervaci.
- **Rezervace je jediný závazek** vůči zájemci. Podržení je její podoba bez zaplacené zálohy; rozlišuje se tím, zda u ní visí Záloha.
- **Oba tečkované vztahy u příslibů mizí.** Vztah *Podržení .. Rezervace* zaniká spolu s třídou, vztah *Záloha .. Rezervace* se stal plnou asociací už ve verzi 0.2.
- Záznam o tom, co bylo se zájemcem sjednáno, zůstává u **Domluvy** druhu *podržení* nebo *záloha* (F10). Domluva je jednání, Rezervace je závazek, který z něj vznikne přes [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md).

Sloučení tříd je **nejvýraznější strukturální změna modelu** a opírá se o jedinou větu zákazníka. Při kontrole je na ni proto potřeba se podívat jako na první.

**Co na tom změnila CR-01 (26. 11. 2026).** Zákazník poprvé mluví o záloze, která je „k rezervaci zaevidována“, a odvozuje od jejího stavu chování systému. Z toho plyne:

- vazba **Záloha — Rezervace** přestává být nevyjasněná. V diagramu je nově plná asociace `Rezervace "0..1" -- "0..*" Záloha` a popisek „účinek neurčen“ zmizel;
- vazba **Podržení — Rezervace** zůstává tečkovaná. Dopis obě slova používá zaměnitelně a rozlišuje případy jen podle zálohy, což je silný náznak, že jde o jeden pojem — ale náznak není odpověď. Je zapsán jako otevřená otázka **OT22**.

Uzavírají se tím i navazující otázky: **Q9.1** ve specifikaci [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) a **P6** ve specifikaci [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md). Otevřené u příslibů zůstává jediné, a to mimo strukturu modelu: kdo provede propadnutí zálohy po 30 dnech (OT23) a o co se propadnutí opírá právně (OT24, L9).

## 6. Ověření proti scénářům

Model unese situace, kvůli kterým vznikl:

| Situace ze scénáře | Jak ji model unese |
| --- | --- |
| Více zájemců o jedno vozidlo ([UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) A1) | `Vozidlo 1 -- 0..* Domluva` a `Pořadí zájemců 0..* -- 0..* Zájemce` |
| Nejvýše jedna platná rezervace ([UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) E1, F12) | Omezení je v poznámce u třídy Rezervace; `0..*` zachovává i ukončené rezervace |
| Jeden zájemce čeká u více vozidel ([UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) A5) | Pořadí patří vozidlu, zájemce v něm může být u více vozidel |
| Komisní prodej s plnou mocí ([UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) A19.1) | `Vozidlo -- Komisní prodej -- Komitent` a `Komisní prodej -- Plná moc` |
| Protiúčet i u komisního vozidla ([UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) A19.3) | Protiúčet visí na Kupní smlouvě, ne na typu prodávaného vozidla |
| Blokace předání bez podkladů ([UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) E23.2) | Kontrolní seznam s pěti položkami navázaný na Kupní smlouvu |
| Dohledatelnost autora a času (F10/3, F29) | `Obchodník 1 -- 0..* Domluva : zaznamenal` |
| Upozornění obchodníkovi, který rezervaci sjednal (F13/1, F31/1) | `Obchodník 1 -- 0..* Rezervace : sjednal` — vazba, kterou dřív Podržení dědilo z Domluvy |
| Vypršelá rezervace se zálohou se neuvolní ([UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.1, F30) | `Rezervace.stav` rozlišuje *platná* a *k dořešení*; stav vozidla se nemění |
| Rozlišení podržení a rezervace se zálohou (F13, F30, CR-01/8) | Jedna třída Rezervace; rozhoduje, zda u ní visí Záloha ve stavu *zaplacená, nevypořádaná* |
| Propadnutí zálohy po 30 dnech ([UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.7, F35) | Vypořádání zálohy se způsobem *propadnutí*; záloha i po něm drží původní údaje o úhradě |
| Rozhodnutí jiné role než autora rezervace ([UC29](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), F32) | `Rezervace 1 -- 0..* Rozhodnutí o rezervaci`; roli rozhodujícího model nemodeluje, drží ji kap. 3 zadání |
| Zrušení rezervace nemění zálohu ([UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.3, F33) | Vypořádání zálohy je **samostatná třída**, ne atribut Zálohy; zrušení rezervace se jí nedotkne |
| Záloha zůstane otevřená i po uvolnění vozidla ([UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.4) | Záloha visí na Rezervaci a Zákazníkovi, ne na aktuálním stavu Vozidla |

Situace, které model **neunese a ani nemá**: evidence platby, správa uživatelů a inzerce. Patří do navazujících UC mimo výběr pro M1.

## 7. Vazby na ostatní artefakty

- **Diagram:** [`diagrams/trid-domenovy.puml`](../diagrams/trid-domenovy.puml).
- **Slovník:** [slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md), kapitola 12 obsahuje srovnání názvů tříd s pojmy.
- **Scénáře:** specifikace [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md), [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md), [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC19 a UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md).
- **Navazuje:** sekvenční diagramy (#21), konsolidovaný model tříd v plné UML notaci (#23).
- **Změna, která model rozšířila:** [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) a její [analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md).

## 8. Co ukázaly sekvenční diagramy

Vypořádání nálezů podle #22. Sekvenční diagramy z #21 prověřily model tím, že si od tříd vyžádaly konkrétní odpovědnosti. Dva nálezy si diagramy poznamenaly samy, čtyři vyšly najevo při porovnání se scénáři.

Dobrá zpráva nejdřív: **všech 20 objektů ve třech sekvencích existuje v modelu jako třída a názvy souhlasí.** Žádná sekvence si nevymyslela pojem, který by model neznal.

| ID | Co sekvence ukázala | Vypořádání |
| --- | --- | --- |
| **S1** | [UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) zakládal po potvrzení zájmu nové Podržení i Rezervaci přímo, čímž obcházel celý UC10 včetně ověření konfliktu při ukládání. | **Opraveno v diagramu.** Nahrazeno odkazem `ref over` na UC10. Odpovídá alternativě A5 v [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) a kritériu F13/3 — nová rezervace nevzniká automaticky. |
| **S2** | Tentýž diagram tvrdil, že vozidlo po zániku závazku zůstává ve stavu *Rezervováno*. | **Opraveno v diagramu.** Doplněn přechod na *Připraveno k prodeji* podle tabulky přechodů v [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) a F13/2. Nový závazek stav vrátí zpět, ale až průchodem UC10. |
| **S3** | [UC01](../diagrams/seq-uc01-zalozit-vozidlo.svg) posílal zprávu *napojit na původní kupní smlouvu* od Kupní smlouvy, která v průběhu zakládání vozidla na protiúčet nevystupuje. | **Opraveno v diagramu.** Směr obrácen: iniciátorem je zakládaný Protiúčet (F9/2). Smlouva v tu chvíli existuje z dřívějšího prodeje. |
| **S4** | UC01 si poznamenal, že *chybí třída/katalog pro ověření unikátnosti VIN*. | **Vyřešeno upřesněním, ne novou třídou.** Unikátnost VIN je omezení na atributu třídy Vozidlo (F1/2), doplněné do kapitoly 4. Kolekce vozidel není doménový pojem — zavádět třídu „Evidence vozidel“ by byl návrh úložiště, ne analýza. |
| **S5** | UC12 si poznamenal, že *mechanismus upozornění obchodníka (F13, F27) není v modelu zachycen*. | **Rozhodnuto nezachycovat,** důvod je v kapitole 3. Upozornění jsou zobrazení odvozené z dat, která model drží. Pokud se mají evidovat, bude třída potřeba — viz Q5 níže. |
| **S6** | UC01 vytváří Vozidlo dřív, než ověří VIN, a při duplicitě ho ruší (`destroy`). | **Ponecháno.** V doménovém modelu bez třídy pro evidenci není kam ověření umístit dřív; `destroy` je přijatelná konvence pro „záznam nevznikne“. Při přechodu na návrhový model (#23) se to vyřeší samo. |

### Nová otevřená otázka

| ID | Otázka | Dopad |
| --- | --- | --- |
| **Q5** | Mají se upozornění (F13/1, F27) evidovat — s historií, potvrzením, že je někdo viděl, nebo adresátem — nebo stačí, aby se odvozovala z dat při zobrazení? Zákazník v odpovědi O15 vyjmenoval, na co chce upozorňovat, ne jak se to má uchovávat. | Rozhoduje, jestli model potřebuje třídu Upozornění. Dokud není odpověď, model ji nemá (S5). |

### Co z toho šlo do jiných artefaktů

Nic. Žádný nález neměnil požadavek, takže katalog ani slovník se nedotkly. Změny jsou ve dvou sekvenčních diagramech a v tomto dokumentu; struktura tříd a jejich vazby v [diagramu tříd](../diagrams/trid-domenovy.svg) zůstávají beze změny.

**Po změně CR-01.** Nálezy S1 a S2 popisují stav diagramu před změnou zadání, kdy byly Podržení a Rezervace dvě třídy. Po odpovědi CR-01/8 je Podržení součástí Rezervace, takže se oba nálezy týkají jedné třídy; samotné opravy — průchod přes UC10 (F13/3) a přechod stavu při zániku závazku (F13/2) — platí beze změny. Otázka **Q5** zůstává otevřená i po CR-01: nový požadavek F31 říká, na co upozornit, ne jak upozornění uchovávat.
