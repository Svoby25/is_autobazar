# Konsolidovaný model tříd — plná UML notace

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.2 | 7. 12. 2026 | Jan Svoboda | Doplněna kapitola 6 s odpovědnostmi osmi nejdůležitějších tříd na úrovni konsolidovaného modelu — co třída umí a proč je operace zrovna u ní ([#24](https://github.com/Svoby25/is_autobazar/issues/24)). Doménový model popisuje odpovědnosti pojmů, tahle kapitola chování. Následující kapitoly přečíslovány o jedna. Ověřeno proti `diagrams/trid-konsolidovany.puml`: každá uvedená operace a odvozený atribut v diagramu skutečně jsou. |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze (#23). Doprovodný text ke [konsolidovanému diagramu tříd](../diagrams/trid-konsolidovany.svg). Vychází z [doménového modelu](domenovy-model.md) v0.4 po změně zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) a převádí ho do plné UML notace: typy atributů, operace, výčtové typy, viditelnosti, názvy rolí a typy vazeb. Z pull requestu [#63](https://github.com/Svoby25/is_autobazar/pull/63) (Martin Špaňúr) převzat způsob zápisu násobností, pojmenovaných rolí a kompozic — pojmosloví a struktura převzaty nejsou, viz kapitola 9. Připraveno s pomocí AI; **každý typ vazby, každý atribut navíc oproti doménovému modelu a každá přidaná třída jsou v kapitolách 3 až 5 dohledatelné ke konkrétnímu požadavku, scénáři nebo odpovědi zákazníka.** Co se ověřit nedalo, je vedeno jako otevřený bod v kapitole 8. |

## 1. K čemu model slouží a jak navazuje

[Doménový model](domenovy-model.md) odpovídá na otázku **„jaké pojmy a vztahy v problému existují“**. Je vědomě bez operací, datových typů a klíčů, aby se o něm dalo mluvit se zákazníkem.

Konsolidovaný model odpovídá na otázku **„unese tahle struktura všechno, co po systému chtějí scénáře“**. Je to týž problém zapsaný v plné UML notaci — s typy, operacemi, výčty, viditelnostmi, rolemi a rozlišenými typy vazeb.

**Doménový model tímto dokumentem nekončí a nenahrazuje se.** Oba zůstávají v repozitáři a mají různé čtenáře:

| | Doménový model | Konsolidovaný model |
| --- | --- | --- |
| Soubor | [`diagrams/trid-domenovy.puml`](../diagrams/trid-domenovy.puml) | [`diagrams/trid-konsolidovany.puml`](../diagrams/trid-konsolidovany.puml) |
| Dokument | [`domenovy-model.md`](domenovy-model.md) | tento |
| Pro koho | zákazník, validace pojmů | tým, kontrola úplnosti analýzy |
| Obsahuje | pojmy, vztahy, otevřené otázky | navíc typy, operace, výčty, typy vazeb |
| Tříd | 20 | 22 (viz kap. 3) |

Platí pravidlo předmětu: **výstup AI není potvrzený požadavek zákazníka.** Vše, co zákazník neřekl, je níže vedeno jako předpoklad nebo otevřený bod, nikoli jako fakt.

## 2. Zápis, který model používá

| Prvek | Jak se zapisuje | Poznámka |
| --- | --- | --- |
| Viditelnost | `-` atribut, `+` operace | Analytická úroveň: atributy skryté, operace veřejné. |
| Typy | `Text`, `Celé číslo`, `Částka`, `Datum`, `DatumČas`, `Ano/Ne` | **Analytické, ne implementační.** Žádné `String`, `Long` ani `Decimal` — model není návrh databáze. |
| Odvozená hodnota | `/pořizovacíCena` | Počítá se, neukládá. |
| Nepovinnost | `spz: Text [0..1]` | Násobnost atributu. |
| Omezení | `vin: Text {jednoznačný}`, `{ordered, unique}` | Omezení u atributu nebo u vazby. |
| Výčtové typy | balíček *Výčtové typy* | Hodnoty pocházejí ze zadání a odpovědí, viz kap. 4.3. |
| Názvy tříd | přesně podle [slovníku](../03-pozadavky/slovnik-pojmu.md), včetně diakritiky | `class "Pořadí zájemců"`, ne `PoradiZajemcu`. |
| Názvy atributů a operací | česky, lowerCamelCase, s diakritikou | `platnostDo`, `máPlatnouRezervaci()`. |

**Názvy rolí** jsou u obou konců vazby tam, kde nesou informaci. U třídy **Obchodník** se sbíhá šest vazeb autorství, proto je na jejím konci jen násobnost a roli nese název asociace (*zaznamenal*, *sjednal*, *rozhodl*, *zadal*, *vypořádal*, *potvrdil*). Jinak by se popisky u jedné hrany překrývaly a diagram by se nedal číst.

## 3. Co je oproti doménovému modelu jinak

Sedm rozdílů. Žádný z nich není kosmetický, každý má zdroj.

| ID | Rozdíl | Proč | Zdroj |
| --- | --- | --- | --- |
| **D1** | Vazba `Rezervace — Záloha` zúžena z `0..1 — 0..*` na **`0..1 — 0..1`**. | Zákazník na OT20 odpověděl, že u jedné rezervace je nejvýše jedna záloha a vypořádává se celá. Doménový model byl napsán dřív a zúžení nestihl. | CR-01/6, OT20, F34 |
| **D2** | Vazba `Kupní smlouva — Předávací protokol` zúžena z `0..*` na **`0..1`**. | UC23 vystavuje k jednomu prodeji jeden protokol; druhý by znamenal, že se vozidlo předalo dvakrát. Odložené předání (A23.2) nový protokol nezakládá. | [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) kap. 7, A23.2 |
| **D3** | Přidána třída **Zkušební jízda** jako potomek třídy Domluva. | F14 vyžaduje u zkušební jízdy datum, čas a údaje z osobního dokladu. Podle odpovědi na OT7 se **číslo řidičského průkazu eviduje jen u zkušebních jízd** — u ostatních druhů domluv ne. Jako atributy třídy Domluva by to znamenalo, že je systém vyžaduje u prohlídky i u podpisu. Dědičnost je jediný zápis, který to v plné notaci unese. Pojem *Zkušební jízda* je ve slovníku, kap. 4. | F14, OT7, [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) A2, E3 |
| **D4** | Přidána třída **Položka kontrolního seznamu**. | F23/3 žádá, aby u každé položky bylo vidět, **kdo ji potvrdil a kdy**. Pět logických hodnot u třídy Kontrolní seznam to neunese. Násobnost je pevně `5` podle F23. | F23/3, [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) krok 5 |
| **D5** | Přidány vazby autorství `Obchodník — Rozhodnutí o rezervaci`, `— Vypořádání zálohy`, `— Sleva`, `— Položka kontrolního seznamu`. | U všech čtyř záznamů požadavek výslovně žádá autora a čas. Doménový model měl vazbu autorství jen u Domluvy a Rezervace. | F32/3, F33, F25/2, F23/3, F29 |
| **D6** | Doplněny atributy: `Protiúčet.schváleno`, `Kupní smlouva.sjednanáCena / podepsánaKdy / zárukaDo / /konečnáCena`, `Předávací protokol.předánoKdy / /termínPřepisuDo / přepsánoKdy`, identifikační údaje u tříd Zákazník, Zájemce a Komitent. | Bez nich model neunese výstupní podmínky UC19 a UC23 (běžící záruka, hlídaný termín přepisu, schválená cena protiúčtu) ani L4. Dvě umístění jsou **rozhodnutí týmu**: L7/1 mluví o datu přepisu „u prodeje“, model ho dává k Předávacímu protokolu, protože lhůta podle L7/2 běží od předání. Rozsah údajů o zájemci a komitentovi je **předpoklad týmu** — viz K3. | F9/1, F22, L2, L4, L5, L6, L7, O14, O29 |
| **D7** | `Záloha.zaplacená` a `Záloha.vypořádaná` jsou **odvozené** (`/`), ne ukládané. | *Zaplacená* plyne z existence zálohové faktury s potvrzením o přijetí platby (CR-01/4), *vypořádaná* z existence záznamu Vypořádání zálohy. Doménový model měl jediný atribut `stav`, který obě věci slučoval. | F34, CR-01/4, F33 |

Tříd je proto **22** místo dvaceti. Zbývajících 20 má stejný název i význam jako v doménovém modelu a ve slovníku; žádná nebyla přejmenována ani sloučena.

## 4. Obhajoba typů vazeb

Akceptační kritérium #23 žádá, aby **každý použitý typ vazby byl obhajitelný**. Kompozici používáme tam, kde část nedává smysl bez celku, patří právě jednomu celku a zaniká s ním. Agregaci tam, kde celek části jen seskupuje a ty žijí vlastním životem. Jinde asociaci.

### 4.1 Kompozice (plný kosočtverec) — devět

| Vazba | Jednou větou proč |
| --- | --- |
| `Vozidlo *-- Náklady` | Výdaj se eviduje k jednomu konkrétnímu vozidlu kvůli jeho pořizovací ceně (F4) a bez něj nemá žádný význam ani vlastníka. |
| `Vozidlo *-- Domluva` | Domluva je záznam jednání **o jednom konkrétním vozidle** (F10) a mimo ně neexistuje; to, že je vidět i v historii zákazníka (F21), je navigace přes vazbu na Zájemce, ne druhé vlastnictví. |
| `Vozidlo *-- Rezervace` | Rezervace je závazek, že se drží **toto** vozidlo; historie rezervací patří vozidlu a jiné vozidlo si ji převzít nemůže ([UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), F12). |
| `Vozidlo *-- Pořadí zájemců` | Zákazník potvrdil, že pořadí patří vozidlu, nikoli osobě globálně (O7); jedno vozidlo má nejvýše jedno aktuální pořadí a se zánikem vozidla zaniká. |
| `Rezervace *-- Rozhodnutí o rezervaci` | Rozhodnutí o prodloužení nebo zrušení se váže k jedné rezervaci a samostatně nedává smysl (F32, [UC29](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md)). |
| `Kupní smlouva *-- Sleva` | Sleva je snížení ceny **tohoto** prodeje; přenést ji na jinou smlouvu nelze (F25). |
| `Kupní smlouva *-- Kontrolní seznam před předáním` | Kontrola před předáním se dělá k jedné smlouvě a bez ní nemá co kontrolovat (F23, P3). |
| `Kontrolní seznam *-- Položka kontrolního seznamu` | Položka je součást právě jednoho seznamu; násobnost `5` odpovídá pěti položkám vyjmenovaným v F23. |
| `Záloha *-- Vypořádání zálohy` | Vypořádání uzavírá jednu konkrétní zálohu a bez ní neexistuje. **Kompozice neznamená, že vypořádání zálohu mění** — je to samostatný záznam a původní údaje o úhradě zůstávají beze změny (F33/2); kompozice vyjadřuje jen to, komu záznam patří a s čím zaniká. |

### 4.2 Sdílená agregace (prázdný kosočtverec) — tři

| Vazba | Jednou větou proč |
| --- | --- |
| `Pořadí zájemců o-- Zájemce` | Pořadí zájemce jen seskupuje — týž zájemce čeká u více vozidel současně ([UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) A5), takže ho žádné pořadí nevlastní; omezení `{ordered, unique}` drží řazení a jedinečnost ve frontě. |
| `Komisní prodej o-- Plná moc` | Plná moc je dokument s vlastní právní existencí, který podepisuje komitent; komisní dohoda ho jen připojuje jako doklad oprávnění (F8, F23/2). |
| `Vozidlo o-- Technický průkaz` | Technický průkaz je fyzický doklad, který existuje nezávisle na záznamu v systému a při prodeji odchází se zákazníkem; vozidlo ho jen má přiložený (F3). |

U obou dokladů je navíc otevřené, **k čemu vlastně patří** — k vozidlu, ke smlouvě, nebo ke komisní dohodě (Q4 doménového modelu). Agregace je proto vědomě slabší tvrzení než kompozice.

### 4.3 Dědičnost (trojúhelník) — jedna

`Domluva <|-- Zkušební jízda`. Zdůvodnění je v D3: zkušební jízda je druh domluvy, který navíc vyžaduje datum, čas a údaje z osobního dokladu, a podle OT7 se číslo řidičského průkazu eviduje **jen u ní**. Ostatní druhy domluvy zvláštní atributy nemají, proto model žádné další podtřídy nezavádí — druh domluvy zůstává výčtovou hodnotou.

**Kde se dědičnost vědomě nepoužila:**

- **Vozidlo** se nedělí na *vlastní / komisní / protiúčet*. Původ a vlastnictví se v čase mění — vozidlo přijaté na protiúčet se stane vlastním a jde znovu do prodeje. Neměnné podtřídy by to znemožnily, proto je typ prodeje atribut (P1 doménového modelu).
- **Zájemce a Zákazník** nejsou potomky společného předka. Jejich vztah je **otevřená otázka Q2** a slovník ji vede jako otevřenou. Zavést dědičnost by znamenalo rozhodnout za zákazníka. V diagramu je proto tečkovaná závislost s popiskem „návaznost identity neurčena (Q2)“, ne generalizace.
- **Doklady** (Plná moc, Technický průkaz, Předávací protokol, Kupní smlouva) nemají společného předka *Doklad*. Slovník takový pojem nezná a společné atributy by se musely vymyslet. Příbuznost je vyjádřena jen stereotypem `<<doklad>>`.

### 4.4 Kde kompozice vědomě **není**

| Vazba | Proč zůstala asociací |
| --- | --- |
| `Vozidlo — Kupní smlouva` | Smlouva je právní dokument, který existuje dál i po zániku evidence vozidla; archivační povinnosti (L2, L3) to vyžadují. |
| `Zákazník — Kupní smlouva` | Obě strany existují nezávisle; smlouvu nevlastní ani jedna z nich. |
| `Kupní smlouva — Předávací protokol` | Kam doklad patří, je otevřené (Q4); kompozice by to rozhodla. |
| `Vozidlo — Komisní prodej` | Komisní dohoda je ujednání mezi autobazarem a komitentem; podle P1 se u téhož vozidla může opakovat a nemusí vzniknout až po založení vozidla. |
| `Rezervace — Záloha` | Zrušení rezervace zálohu **neruší ani nemění** (F33/1). Kompozice by tvrdila opak, protože by se zálohou nakládala jako se součástí rezervace. Tohle je nejdůležitější místo, kde se kompozice použít nesmí. |
| `Vozidlo — Záloha` | Uvolnění vozidla zálohu neruší — zůstává vedená u zálohy ([UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.4). |
| `Protiúčet — Vozidlo` | Přijaté vozidlo vzniká jako **nové samostatné vozidlo** (F9/2) a žije dál, i když se původní prodej zruší; co přesně se s ním v takovém případě stane, je Q3. |

## 5. Co model vědomě neunese

| Co | Proč | Kde je to rozhodnuto |
| --- | --- | --- |
| **Upozornění jako třída** | F13/1, F27 a F31 žádají upozornit na vypršelé rezervace, nevyřízené doklady, neprovedený přepis a dlouho neprodaná vozidla. Jsou to **zobrazení odvozená z dat, která model už drží** (`platnostDo`, `stav`, `/lhůtaDořešeníDo`, kontrolní seznam, `/termínPřepisuDo`). Zda se mají evidovat s historií a potvrzením o přečtení, zákazník neřekl. Dokud to neřekne, třída nevzniká. | **Q5** v kap. 8 [doménového modelu](domenovy-model.md). Pull request [#63](https://github.com/Svoby25/is_autobazar/pull/63) třídu `Upozorneni` zavádí; tento model ji vědomě nezavádí a drží se Q5. |
| **Uživatel a Role jako třídy** | Oprávnění jsou v kap. 3 [zadání v1.0](../02-zadani/zadani-v1.0.md) a u pracovníka přípravy, účetní a správy uživatelů **nejsou potvrzená** (OT1). Model s rolemi by tvrdil víc, než zadání říká. Model proto drží jen třídu **Obchodník** jako autora záznamu; kdo smí rozhodnout o rezervaci (F32) nebo vrátit zálohu (F33/6), je omezení popsané v požadavku, ne struktura tříd. | Kap. 3 doménového modelu. Rozhodnutí je zároveň odpovědí na nález z [#63](https://github.com/Svoby25/is_autobazar/pull/63), kde `Uzivatel` a `Role` jsou. |
| **Úplná historie změn podle F29** | Model drží autora a čas u záznamů, které scénáře jmenují (domluva, rezervace, rozhodnutí, vypořádání, sleva, položka seznamu). **Historii změn atributů vozidla, zejména ceny a stavu, neunese** — na to by byla potřeba samostatná třída. Je to otevřený bod **K2**, ne opomenutí. | Kap. 7, bod K2. |
| **Pobočka** | Zadání říká, že autobazar má jednu pobočku. Třída by byla struktura bez obsahu. | Kap. 1 zadání v1.0. V [#63](https://github.com/Svoby25/is_autobazar/pull/63) třída `Pobocka` je. |
| **Evidence platby** | Model drží jen Zálohu jako doloženou skutečnost. Platbu řeší UC24 a napojení na účetní systém Pohoda (F26, OT6). Výčet `ZpůsobÚhrady` je u zálohy, ne u samostatné třídy Platba. | Kap. 3 doménového modelu. |
| **Inzerát a veřejná nabídka** | Priorita S (F19) nebo vlastnost zobrazení (F16), ne pojem jádra klíčových scénářů. | Kap. 3 doménového modelu. |
| **Stav vozidla jako hierarchie tříd** | Stav je atribut typu `StavVozidla`; přechody popisuje [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md), ne struktura tříd. | Kap. 3 doménového modelu. |
| **Evidence vozidel jako třída** | Jednoznačnost VIN je omezení `{jednoznačný}` na atributu (F1/2). Kolekce vozidel není doménový pojem; třída „Evidence vozidel“ by byla návrh úložiště. | Nález **S4** v kap. 8 doménového modelu. |

## 6. Odpovědnosti nejdůležitějších tříd

Kapitola 2 [doménového modelu](domenovy-model.md) popisuje odpovědnost všech 20 tříd na doménové úrovni — čím pojem v problému je. Tady jde o něco jiného: **co třída v konsolidovaném modelu umí a proč zrovna ona**. Rozdíl je v operacích a v odvozených hodnotách, které doménový model nemá.

Vybráno je osm tříd, na kterých stojí scénáře vybrané pro podrobnou analýzu. U každé je uvedena operace, kterou třída nese, a scénář, který si ji vyžádal. Zbývajících čtrnáct tříd je nositelem dat bez vlastního chování; jejich odpovědnost se proti doménovému modelu nemění.

| Třída | Za co v konsolidovaném modelu odpovídá | Co z toho umí sama | Odkud to plyne |
| --- | --- | --- | --- |
| **Vozidlo** | Drží identitu (`vin {jednoznačný}`), aktuální `stav` a `typProdeje`, a umí odpovědět na dvě otázky, na kterých stojí celé zadání: **lze ho ukázat zákazníkovi** a **je na něj platný závazek**. `/pořizovacíCena` se počítá z výkupní ceny a nákladů, neukládá se. | `lzeUkázat()`, `máPlatnouRezervaci()`, `změnitStav()`, `dalšíZájemceVPořadí()` | F1, F5, F16, kap. 4.1 zadání, [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md), [stavová skica](stavova-skica.md) |
| **Rezervace** | Jediný závazek vůči zájemci. Odpovídá za pravidlo, že platná rezervace je u vozidla **nejvýše jedna**, a od změny CR-01 i za to, že rezervace *k dořešení* blokuje stejně jako platná. Sama ví, kolik dní zbývá do třicetidenní lhůty. | `jePlatná()`, `vypršela()`, `máZaplacenouNevypořádanouZálohu()`, `prodloužit()`, `ukončit()`, `zbýváDníDoLhůty()` | F11, F12, F30, F32, F35, [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) |
| **Záloha** | Drží přijatou platbu **a nic o ní nepřepisuje**. `/zaplacená` plyne z existence zálohové faktury s potvrzením o přijetí platby, `/vypořádaná` z existence záznamu Vypořádání zálohy. Obojí je odvozené právě proto, aby se původní údaje o úhradě nedaly ztratit. | `jeZaplacená()`, `jeNevypořádaná()`, `vypořádat()` | F33/2, F34, CR-01/4, rozdíl **D7** |
| **Vypořádání zálohy** | Dokládá, že nevypořádaná záloha byla uzavřena — kým, kdy a jak. Je to **samostatný záznam**, ne změna zálohy: zrušení rezervace ho nespouští. | — (nositel dat, vzniká operací `Záloha.vypořádat()`) | F33/3, F33/5, CR-01/1, CR-01/2, [UC30](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) |
| **Rozhodnutí o rezervaci** | Zaznamenává, co majitel nebo seniorní obchodník s vypršelou rezervací se zálohou udělal, kdo to byl a kdy. Existuje proto, že zákazník tohle rozhodnutí vědomě odebral obchodníkovi. | — (nositel dat) | F32/3, CR-01/1, [UC29](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) |
| **Kontrolní seznam před předáním** | Odpovídá za to, že se vozidlo nepředá bez podkladů. V konsolidovaném modelu **nedrží data**, jen vyhodnocuje své položky. | `jeSplněn()`, `nesplněnéPoložky()` | F23/1, [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) E23.2 |
| **Položka kontrolního seznamu** | Jedna odškrtnutelná položka a u ní **kdo ji potvrdil a kdy**. Právě tohle pět logických hodnot u seznamu neuneslo. | — (nositel dat) | F23/3, rozdíl **D4** |
| **Zkušební jízda** | Potomek třídy Domluva pro jediný druh domluvy, u kterého se eviduje **číslo řidičského průkazu**. Dědičnost je tu proto, aby systém ten údaj nevyžadoval u prohlídky ani u podpisu. | — (nositel dat) | F14, OT7, rozdíl **D3** |

### Proč jsou operace zrovna tam, kde jsou

Tři rozhodnutí, která by šla udělat i jinak:

1. **`máZaplacenouNevypořádanouZálohu()` je na Rezervaci, ne na Záloze.** Ptá se na to [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) v kroku 2, a ptá se na rezervaci — záloha u ní být nemusí. Na Záloze by operace musela umět odpovědět i za neexistující zálohu.
2. **`lzeUkázat()` je na Vozidle, ne u veřejné nabídky.** Veřejná nabídka není třída (kap. 5) a stav vozidla rozhoduje i mimo ni — například při prohlídce na ploše.
3. **`vypořádat()` vrací Vypořádání zálohy.** Vypořádání nevzniká jako vedlejší účinek, ale jako výsledek úkonu, za který někdo odpovídá. Odpovídá to pravidlu F33/3, že zrušení rezervace vypořádání nespouští.

**Operace jsou analytické, ne návrh rozhraní.** Říkají, co třída umí zodpovědět, ne jak se to naprogramuje. Žádná z nich nemá parametry, které by vyplývaly z technologie — ta zvolená není.

## 7. Ověření proti klíčovým scénářům a sekvencím

### 7.1 Specifikace případů užití

| Scénář | Co po modelu chce | Čím to model unese |
| --- | --- | --- |
| [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) hlavní scénář | Nabídnout možné cílové stavy, ověřit podmínku, uložit s autorem a časem. | `Vozidlo.stav: StavVozidla`, `změnitStav(cílový, kdo)`, `lzeUkázat()`. |
| [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) A2, E3 | *Rezervováno → Připraveno k prodeji* jen při zániku závazku; zablokovat, je-li zaplacená nevypořádaná záloha. | `Vozidlo.máPlatnouRezervaci()` + `Rezervace.máZaplacenouNevypořádanouZálohu()`. |
| [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) hlavní scénář | Zájemce, druh a obsah domluvy, autor a čas. | `Domluva` + vazby na Vozidlo, Zájemce a Obchodníka; `DruhDomluvy`. |
| [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) A2, E3 | U zkušební jízdy navíc datum, čas a údaje z dokladu; číslo řidičského průkazu **jen** zde (OT7). | Podtřída `Zkušební jízda` (D3). |
| [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) A5, A6 | Jeden zájemce u více vozidel, více domluv u jednoho vozidla. | `Vozidlo 1 — 0..* Domluva`, sdílená agregace `Pořadí zájemců 0..* — 0..* Zájemce`. |
| [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) hlavní scénář, E1 | Dvojí ověření konfliktu — při zobrazení i při ukládání. | `Vozidlo.máPlatnouRezervaci()` volatelné opakovaně; omezení „nejvýše jedna platná“ je v poznámce u třídy Rezervace, protože násobnost `0..*` musí unést i historii ukončených. |
| [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) A1, A5 | Zařadit a odebrat čekajícího, nabídnout dalšímu v pořadí. | `Pořadí zájemců.zařadit() / odebrat() / prvníČekající()`. |
| [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) hlavní scénář | Rozpoznat vypršení, ukončit rezervaci, uvolnit vozidlo, najít dalšího. | `Rezervace.vypršela() / ukončit()`, `Vozidlo.změnitStav()`, `dalšíZájemceVPořadí()`. |
| [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.1 | Rozlišit zaplacenou nevypořádanou zálohu, přejít do stavu *k dořešení*, blokovat vznik jiné rezervace. | `Rezervace.máZaplacenouNevypořádanouZálohu()`, `StavRezervace`, `Záloha./zaplacená`, `/vypořádaná`. |
| [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.1 krok 5, A12.7 | Týdenní připomínka, zbývající dny z třicetidenní lhůty, propadnutí po marném uplynutí. | `Rezervace./lhůtaDořešeníDo`, `zbýváDníDoLhůty()`, `ZpůsobVypořádání.propadnutí`. |
| [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.3, E12.3 | Zrušení rezervace zálohu **nemění**; vypořádání je samostatný úkon. | `Vypořádání zálohy` jako samostatná třída; `Rezervace — Záloha` je asociace, **ne** kompozice (kap. 4.4). |
| [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.4 | Záloha zůstane otevřená i po uvolnění vozidla. | Záloha visí na Rezervaci a Zákazníkovi, ne na aktuálním stavu Vozidla. |
| [UC29](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | Prodloužit nebo zrušit, zaznamenat druh, autora a čas. | `Rozhodnutí o rezervaci` + `DruhRozhodnutí` + vazba *rozhodl*. |
| [UC30](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | Tři způsoby vypořádání, autor, čas, původní údaje beze změny. | `Záloha.vypořádat(způsob, kdo)` vracející `Vypořádání zálohy`; `ZpůsobVypořádání`. |
| [UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) A19.1, E19.4 | U komise komitent, minimální cena a plná moc; blokovat prodej pod minimem. | `Komisní prodej.povolujeCenu()`, agregace `Plná moc`, vazba na `Komitent`. |
| [UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) A19.3, E19.6 | Protiúčet i u komisního vozidla; neschválená cena prodej zastaví. | `Protiúčet` visí na Kupní smlouvě, ne na typu prodeje; `Protiúčet.schváleno` (D6). |
| [UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) A19.2 | Sleva jen od oprávněné role, s autorem, časem a výší. | `Sleva` + vazba *zadal*; role je omezení z F25, ne struktura (kap. 5). |
| [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) E23.2 | Bez splněného seznamu nelze předat. | `Kontrolní seznam.jeSplněn() / nesplněnéPoložky()`. |
| [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) krok 5 | U každé položky kdo ji potvrdil a kdy. | `Položka kontrolního seznamu` + vazba *potvrdil* (D4, D5). |
| [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) krok 8 | Běžící záruka a hlídaný termín přepisu. | `Kupní smlouva.zárukaDo`, `Předávací protokol./termínPřepisuDo`, `přepsánoKdy` (D6). |

### 7.2 Sekvenční diagramy

Všechny tři sekvence z #21 a #22 byly projity zprávu po zprávě. **Každý objekt v nich odpovídá třídě tohoto modelu a každá zpráva má v modelu operaci nebo vazbu**, kterou lze poslat.

| Sekvence | Zprávy, které model musel unést | Čím |
| --- | --- | --- |
| [UC01](../diagrams/seq-uc01-zalozit-vozidlo.svg) | `založit(VIN, SPZ, hrubý technický stav, typ prodeje, výkupní cena)`, odmítnutí duplicitního VIN, `nastavit stav = "Evidováno"` | Atributy třídy Vozidlo včetně `{jednoznačný}` u VIN (nález S4); `změnitStav()`. |
| [UC01](../diagrams/seq-uc01-zalozit-vozidlo.svg) | `založit(minimální prodejní cena, marže)`, `přiřadit komitenta`, `přiložit plnou moc`, `evidovat komisní dohodu` | Třída Komisní prodej a její tři vazby. |
| [UC01](../diagrams/seq-uc01-zalozit-vozidlo.svg) | `založit(cena protiúčtu)`, `propojit přijaté vozidlo`, `navázat na původní prodej` | `Protiúčet — Vozidlo` a `Kupní smlouva — Protiúčet`; směr podle opravy S3. |
| [UC10](../diagrams/seq-uc10-podrzet-vozidlo.svg) | `ověřit stav a platnou rezervaci()`, `existuje platná rezervace?` **a totéž znovu při ukládání** | `Vozidlo.máPlatnouRezervaci()` a `Rezervace.jePlatná()` — obě bez vedlejšího účinku, takže je lze zavolat dvakrát (F12/4). |
| [UC10](../diagrams/seq-uc10-podrzet-vozidlo.svg) | `založit(druh="podržení", …)` a odděleně `založit(platnost do)` | Domluva a Rezervace jsou dvě třídy: domluva je jednání, rezervace závazek (CR-01/8, [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) A3). |
| [UC10](../diagrams/seq-uc10-podrzet-vozidlo.svg) | `přiřadit k historii rezervací`, `rezervováno pro zájemce`, `sjednal obchodník`, `přidat čekajícího(Z)` | Tři vazby třídy Rezervace a operace `Pořadí zájemců.zařadit()`. |
| [UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) | `ověřit vypršení(platnost do)`, `je zaplacená a dosud nevypořádaná?` | `Rezervace.vypršela()`, `Záloha.jeZaplacená() / jeNevypořádaná()`. |
| [UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) | `ukončit platnost rezervace()`, `změnit stav na "Připraveno k prodeji"` hned (oprava S2) | `Rezervace.ukončit()` a `Vozidlo.změnitStav()` jsou oddělené — stav vozidla nemění rezervace sama. |
| [UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) | `získat prvního čekajícího()`, `odebrat čekajícího(Z)`, `ref over … UC10` (oprava S1) | `prvníČekající()`, `odebrat()`; nová rezervace vzniká jen operacemi UC10, model k ní nemá zkratku. |
| [UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) | `stav := "k dořešení"`, `prodloužit(nová platnost do)`, `zrušit rezervaci()` | `StavRezervace`, `prodloužit()`, `ukončit()`, třída Rozhodnutí o rezervaci. |
| [UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) | `připomínka jednou týdně`, „kolik dní z lhůty zbývá“ | `/lhůtaDořešeníDo` a `zbýváDníDoLhůty()`. **Vlastní doručení upozornění model neunese** — viz kap. 5 a Q5. |
| [UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) | `ponechat beze změny`, `vypořádat(způsob, kdy)`, `propadnutí` | `Záloha.vypořádat()` zakládá `Vypořádání zálohy`; záloha si drží `uhrazenoKdy` a `způsobÚhrady` beze změny (F33/2). |

**Jediná zpráva, kterou model vědomě neunese**, je doručení upozornění obchodníkovi (`upozornění na vypršelou rezervaci`, `vést v přehledu k dořešení`). Sekvence UC12 si to poznamenala sama jako nález **S5**; model drží data, ze kterých se přehled i připomínka odvodí, ale ne samotné upozornění. Dokud trvá Q5, je to správně.

## 8. Otevřené otázky

### 8.1 Otázky z předchozích artefaktů, kterých se model dotýká

| ID | Otázka | Jak se jí model drží |
| --- | --- | --- |
| **Q1** | Podle jakého pravidla se řadí pořadí zájemců a eviduje se historie jeho změn? | Řazení nese omezení `{ordered}` na agregaci, pravidlo model nestanovuje. FIFO se nezavádí. |
| **Q2** | Jak spolu souvisí Zájemce a Zákazník? | Tečkovaná závislost s popiskem, žádná dědičnost ani sloučení — viz kap. 4.3. |
| **Q3** | Kdy se vozidlo z protiúčtu stává majetkem autobazaru? | `Protiúčet — Vozidlo` zůstává asociací, okamžik převodu model neurčuje. |
| **Q4** | Patří doklad k vozidlu, ke smlouvě, nebo ke komisní dohodě? | Doklady jsou agregace, ne kompozice — slabší tvrzení, viz kap. 4.2. |
| **Q5** | Mají se upozornění evidovat, nebo stačí odvodit při zobrazení? | Třída Upozornění **nevzniká**, viz kap. 5. |
| **OT23** | Je propadnutí zálohy po 30 dnech úkon systému, nebo ho zaznamená seniorní obchodník? | Model drží `ZpůsobVypořádání.propadnutí` a autora vypořádání. Kdo jím je, neurčuje — vazba *vypořádal* má na straně Obchodníka `1`, protože záznam autora vyžaduje F29, ale roli model nemodeluje. |
| **OT24 / L9** | Na čem propadnutí stojí právně? | Model ho umí zaznamenat, k právní opoře se nevyjadřuje. |
| **OT25** | Eviduje se u vypořádání důvod? | Atribut `důvod` **v modelu není**. Doplní se, až zákazník odpoví. |
| **OT26** | Provede majitel vrácení sám, nebo ho jen schválí? | Model drží jedno autorství u Vypořádání zálohy. Pokud platí „schválí“, bude potřeba druhá vazba (schvalovatel) — to je přesně dopad této otázky na strukturu tříd. |

### 8.2 Nové otevřené body, které vyplynuly z konsolidace

Značí se **K1–K6**, aby se nepletly s OT v [katalogu](../03-pozadavky/katalog-pozadavku.md) ani s Q doménového modelu. Pokud s nimi tým souhlasí, patří K1, K2 a K3 doplnit do katalogu jako řádné otevřené otázky.

| ID | Otázka | Proč vznikla | Dopad |
| --- | --- | --- | --- |
| **K1** | Je marže u komisního prodeje **částka, nebo procento** z prodejní ceny? | Plná notace vyžaduje typ. Zadání ani odpovědi jednotku neuvádějí a F4 říká jen, že se marže počítá. | `Komisní prodej.marže`, výpočet podle F4 |
| **K2** | Má se evidovat **historie změn** podle F29 — kdo a kdy změnil cenu, stav a slevu — jako samostatný záznam? | Model drží autora a čas jen u záznamů, které scénáře jmenují. Historii změn atributů vozidla neunese. | Případná nová třída; F29, [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) krok 5 |
| **K3** | Které údaje jsou povinné u **Zájemce** a u **Komitenta**? | L4 žádá zobrazit vlastníka komisního vozidla ve veřejné nabídce, takže jméno komitenta model mít musí; rozsah je ale **předpoklad týmu**. U zájemce je to otevřené už od Q9.2 ([UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) E1) a L8 žádá minimalizaci. | Atributy tříd Zájemce a Komitent |
| **K4** | Souhlasí tým se **Zkušební jízdou jako podtřídou Domluvy**, nebo má zůstat jen hodnotou výčtu `DruhDomluvy`? | D3. Doménový model třídu nemá; bez ní ale model neunese OT7 (řidičský průkaz jen u zkušebních jízd). | Struktura balíčku *Zájemci a přísliby*, slovník kap. 12 |
| **K5** | Má se do slovníku doplnit pojem **Položka kontrolního seznamu**? | D4. Je to jediná třída modelu, kterou slovník nezná; vznikla jako zjemnění kvůli F23/3, ne jako nový doménový pojem. | Slovník kap. 6 a 12 |
| **K6** | Skládá zálohu **zájemce, nebo zákazník**? | Model ji podle doménového modelu váže na třídu Zákazník, ale kritérium **F34/2** říká, že záloha je vedená „u konkrétní rezervace, vozidla a **zájemce**“, a [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) i UC30 mluví důsledně o **vrácení zájemci**. Je to další projev Q2, který se dřív neprojevil. | Vazba *složil*, Q2, F34/2 |

## 9. Co se převzalo z pull requestu [#63](https://github.com/Svoby25/is_autobazar/pull/63) a co ne

| Převzato | Nepřevzato |
| --- | --- |
| Způsob zápisu **násobností u obou konců** vazby. | **Pojmosloví bez diakritiky v identifikátorovém tvaru** (`ZajemOVozidlo`, `ZkusebniJizda`, `ZaznamZmeny`). Názvy tříd se řídí [slovníkem](../03-pozadavky/slovnik-pojmu.md) včetně diakritiky a mezer. |
| **Pojmenované role** u konců vazeb. | **Sloučení zájemce a kupujícího do třídy `Zakaznik`.** Slovník i doménový model je rozlišují, oba pojmy zákazník potvrdil a jejich vztah je otevřená otázka Q2. |
| **Kompozice** tam, kde část bez celku nedává smysl — `Vozidlo *-- Naklad`, `*-- ZaznamZmeny`, `ZajemOVozidlo *-- Domluva`, `Prodej *-- Platba`. Tentýž princip je použit u devíti vazeb v kap. 4.1. | **Třída `Pobocka`.** Zadání říká, že autobazar má jednu pobočku. |
| **Operace u tříd** jako běžná součást plné notace. | **Třída `Upozorneni`.** Drží se Q5, viz kap. 5. |
| | **Třídy `Uzivatel` a `Role`.** Oprávnění nejsou u části rolí potvrzená (OT1), viz kap. 5. |
| | **Implementační typy** (`Long`, `String`, `Decimal`, `Boolean`) a technická `id`. Model je analytický, ne návrh databáze. |

Co v #63 chybělo a **tento model unést musel**: **komisní prodej, komitent a protiúčet**. L4 žádá zobrazit vlastníka komisního vozidla ve veřejné nabídce a F6, F7 a F9 na těchto pojmech stojí. V modelu jsou jako třídy *Komisní prodej*, *Komitent*, *Plná moc* a *Protiúčet* s vazbami podle [UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) A19.1 a A19.3.

## 10. Vazby na ostatní artefakty

- **Diagram:** [`diagrams/trid-konsolidovany.puml`](../diagrams/trid-konsolidovany.puml), obrázek [`trid-konsolidovany.svg`](../diagrams/trid-konsolidovany.svg).
- **Navazuje na:** [doménový model](domenovy-model.md) a [`diagrams/trid-domenovy.puml`](../diagrams/trid-domenovy.puml), které zůstávají beze změny.
- **Slovník:** [slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md), kapitola 12 porovnává třídy s pojmy. Po K4 a K5 bude potřeba doplnit dvě třídy.
- **Požadavky:** [katalog požadavků](../03-pozadavky/katalog-pozadavku.md).
- **Scénáře:** [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md), [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md), [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC12 včetně UC29 a UC30](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), [UC19 a UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md).
- **Sekvence:** [UC01](../diagrams/seq-uc01-zalozit-vozidlo.svg), [UC10](../diagrams/seq-uc10-podrzet-vozidlo.svg), [UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg).
- **Změna, která model rozšířila:** [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), [odpovědi zákazníka](../06-zmeny/odpovedi-zakaznika-k-cr-01.md), [analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md).
