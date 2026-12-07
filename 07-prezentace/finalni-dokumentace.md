# Finální dokumentace analýzy — IS Autobazar (M3)

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.3 | 7. 12. 2026 | Jan Svoboda | Srovnáno s podklady doplněnými pro odevzdání na cv12 (#79): do mapy repozitáře i do přehledu artefaktů přibyl [rozcestník odevzdání](../ODEVZDANI.md), [kanban](../01-rizeni/kanban.md) a [přehled diagramů](../diagrams/README.md), odhad UCP je na 0.3 (ilustrativní převod na Kč) a kontrola před M1 na 0.3. Opraveno vlastní číslo verze v kap. 11.2, kde zůstalo 0.1. U nálezu N7 doplněno, že karta #60 byla zrušena. |
| 0.2 | 7. 12. 2026 | Jan Svoboda | Srovnán stav artefaktů v kap. 11.2 a 11.3 po opravě [#73](https://github.com/Svoby25/is_autobazar/issues/73): doménový model je v0.5, matice trasovatelnosti v0.2 a je bez mezer. Zbytek dokumentu se nemění. |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze ([#31](https://github.com/Svoby25/is_autobazar/issues/31)). Průvodce celou analýzou pro odevzdání na M3; pořadí kapitol 2 až 10 sleduje části [osnovy závěrečné prezentace](osnova-zaverecne-prezentace.md), viz kap. 1.3. Připraveno s pomocí AI. **Ověřeno takto:** každé číslo v textu je převzaté z tabulky v konkrétním dokumentu a je u něj uveden zdroj (požadavky z kap. 7 [katalogu](../03-pozadavky/katalog-pozadavku.md), otevřené otázky z kap. 6 katalogu, počty UC a tříd z kap. 6 [matice trasovatelnosti](../06-zmeny/matice-trasovatelnosti.md), odhad z kap. 7 [odhadu UCP](../01-rizeni/odhad-ucp.md)) — nic není spočítáno znovu ani z paměti. Všechny odkazy ověřeny skriptem proti souborům v repozitáři, žádný nevede do prázdna. Verze artefaktů v kap. 11 jsou odečtené z jejich tabulek verzí, ne odhadnuté. Dokument je psaný proti stavu `main` po sloučení pull requestů #66 až #76, tedy včetně [katalogu](../03-pozadavky/katalog-pozadavku.md) v0.9, který opravil jmenný seznam požadavků ve stavu *částečně*. |

## 1. Co se odevzdává a jak to číst

### 1.1 K čemu je tenhle dokument

Tohle je **průvodce odevzdanou analýzou**, ne shrnutí a ne náhrada artefaktů. Každá kapitola říká, co se v dané fázi dělalo, proč to tak dopadlo a **ve kterém souboru to je**. Čtenář, který repozitář nezná, by podle něj měl projít celou analýzu v tom pořadí, v jakém vznikala, a u každého rozhodnutí vidět, odkud plyne.

Předmět má jedno pravidlo, které drží celý dokument pohromadě: **výstup AI není potvrzený požadavek zákazníka.** Co zákazník neřekl, je v repozitáři vedeno jako otevřená otázka nebo předpoklad, ne jako fakt. Kapitola 9 to dává na jedno místo a kapitola 10 popisuje, jak se to ověřovalo.

Úkolem týmu nebylo systém naprogramovat, ale převést neúplné a místy rozporné zákaznické zadání do ověřené analýzy.

### 1.2 Mapa repozitáře

| Složka | Na co je | Hlavní soubory |
| --- | --- | --- |
| [`ODEVZDANI.md`](../ODEVZDANI.md) | **Vstupní bod odevzdání.** Povinný obsah finální sestavy, podklady k milníkům a příklad průchodu pro konzultaci. | [ODEVZDANI.md](../ODEVZDANI.md) |
| [`01-rizeni/`](../01-rizeni) | Jak tým pracoval: plány, kanban, rizika, vlastní kontrola, odhad rozsahu. | [plan-semestru.md](../01-rizeni/plan-semestru.md), [kanban.md](../01-rizeni/kanban.md), [plan-oprav-po-m1.md](../01-rizeni/plan-oprav-po-m1.md), [plan-do-m3.md](../01-rizeni/plan-do-m3.md), [registr-rizik.md](../01-rizeni/registr-rizik.md), [kontrola-pred-m1.md](../01-rizeni/kontrola-pred-m1.md), [odhad-ucp.md](../01-rizeni/odhad-ucp.md) |
| [`02-zadani/`](../02-zadani) | Co zákazník řekl a co z toho tým udělal. **Zdroj pravdy o zákazníkovi.** | [zadani-puvodni.md](../02-zadani/zadani-puvodni.md), [otazky-a-odpovedi.md](../02-zadani/otazky-a-odpovedi.md), [zadani-v1.0.md](../02-zadani/zadani-v1.0.md) |
| [`03-pozadavky/`](../03-pozadavky) | Požadavky s ID, prioritou, stavem a akceptačními kritérii; závazné pojmosloví. | [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md), [slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md), [vymezeni-rozsahu.md](../03-pozadavky/vymezeni-rozsahu.md) |
| [`04-pripady-uziti/`](../04-pripady-uziti) | Aktéři, seznam případů užití, výběr klíčových UC a jejich podrobné specifikace. | [akteri.md](../04-pripady-uziti/akteri.md), [pripady-uziti.md](../04-pripady-uziti/pripady-uziti.md), [vyber-klicovych-uc.md](../04-pripady-uziti/vyber-klicovych-uc.md), pět specifikací UC |
| [`05-modely/`](../05-modely) | Doprovodné texty k modelům: doménový model, konsolidovaný model tříd, stavová skica. | [domenovy-model.md](../05-modely/domenovy-model.md), [trid-konsolidovany.md](../05-modely/trid-konsolidovany.md), [stavova-skica.md](../05-modely/stavova-skica.md) |
| [`06-zmeny/`](../06-zmeny) | Změna zadání CR-01 celým cyklem a doklad konzistence. | [cr-01-…md](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), [analyza-dopadu-cr-01.md](../06-zmeny/analyza-dopadu-cr-01.md), [odpoved-zakaznikovi-cr-01.md](../06-zmeny/odpoved-zakaznikovi-cr-01.md), [odpovedi-zakaznika-k-cr-01.md](../06-zmeny/odpovedi-zakaznika-k-cr-01.md), [matice-trasovatelnosti.md](../06-zmeny/matice-trasovatelnosti.md) |
| [`07-prezentace/`](../07-prezentace) | Podklady k milníkům: podklad pro M2, osnova obhajoby, tenhle dokument, šablona záznamu předání. | [m2-zmena-a-konzistence.md](m2-zmena-a-konzistence.md), [osnova-zaverecne-prezentace.md](osnova-zaverecne-prezentace.md), tento soubor, [zaznam-predani.md](zaznam-predani.md) |
| [`diagrams/`](../diagrams) | Zdroje PlantUML (`.puml`) a vedle nich vygenerovaná SVG. Deset dvojic. | [README.md](../diagrams/README.md) s přehledem dvojic, [uc-diagram.svg](../diagrams/uc-diagram.svg), activity, sekvenční, stavové a třídní diagramy |

Pravidla týmu, workflow přes větve a pull requesty, verzování a **definice „hotovo“** jsou v [README](../README.md).

### 1.3 Jak tohle pořadí souvisí s obhajobou

Dokumentace vzniká **po** [osnově závěrečné prezentace](osnova-zaverecne-prezentace.md) a drží se jejího pořadí, protože podle osnovy se u obhajoby mluví a ukazuje.

| Kapitola zde | Část osnovy | Téma |
| --- | --- | --- |
| 2 | 1 | Problém zákazníka a rozsah |
| 3 | 2 | Z neúplného zadání k ověřeným požadavkům |
| 4 | 3 | Případy užití a scénáře |
| 5 | 4 | Výsledný model |
| 6 | 5 | Změna zadání CR-01 — jen dopad |
| 7 | 6 | Trasovatelnost |
| 8 | 8 (část) | Odhad rozsahu přes Use Case Points |
| 9 | 7 | Co tým neví |
| 10 | 8 (část) | Jak tým pracoval a jaký podíl měla AI |
| 11 | — | Stav odevzdání; podklad k odevzdání, u obhajoby se neprezentuje |

**Jediná odchylka od pořadí osnovy** je mezi kapitolami 8 a 9. V osnově je *Co tým neví* část 7 a odhad UCP patří do části 8. Tady je odhad napřed, protože na něj kapitola 9 odkazuje hned dvakrát — rozpočet zákazník neuvedl a dílčí odhad CR-01 se rozchází s analýzou dopadu. Při obhajobě se mluví v pořadí osnovy.

### 1.4 Co v odevzdání není

- **Žádný kód.** Předmět je o analýze; systém se neprogramuje.
- **Žádné osobní ani citlivé údaje.** Repozitář je veřejný. Jediné osobní údaje jsou jména členů týmu v [README](../README.md) a v tabulkách verzí — u školního projektu je to v pořádku a nutné pro autorství. Cílená kontrola na e-maily, telefony, rodná čísla, IČO a VIN nic dalšího nenašla ([kontrola před M1](../01-rizeni/kontrola-pred-m1.md) kap. 4).
- **Žádné právní posouzení.** Legislativní požadavky L1–L8 doplnil tým z veřejných zdrojů, L9 vznikl po změně zadání. Je to podklad k doptání, ne stanovisko.
- **Rozhodnutí zákazníka o CR-01.** Změna je zpracovaná a zapracovaná jako návrh; zákazník o jejím zapracování **dosud nerozhodl**.

## 2. Od zákazníkova textu k zadání v1.0

*Odpovídá části 1 osnovy.*

### 2.1 Odkud se začínalo

Výchozím bodem je [zadani-puvodni.md](../02-zadani/zadani-puvodni.md) — text zákazníka v podobě, v jaké tým dostal, a **záměrně neměněný**, aby se dalo trasovat zpět. Majitel autobazaru v něm formuluje potřebu jednou větou: *„Abychom věděli, které auto můžeme prodat a co jsme komu slíbili.“* Dnes má evidenci rozdělenou mezi tabulku, papírové složky a paměť obchodníků.

Text byl neúplný a na několika místech si odporoval. Nešlo z něj určit ani role a jejich oprávnění, ani co přesně znamená podržení vozidla, ani jak se platí.

### 2.2 Co tým udělal

Nedoplňoval chybějící místa domýšlením. Místo toho připravil **29 otázek** a položil je zákazníkovi; otázky i odpovědi jsou v [otazky-a-odpovedi.md](../02-zadani/otazky-a-odpovedi.md) a odkazuje se na ně zkratkami **O1 až O29**. Je to druhý zdroj pravdy o tom, co zákazník řekl, a stejně jako původní zadání se zpětně nemění.

Tentýž dokument končí kapitolou **Rozpory a nejasnosti zjištěné při zpracování** — čtyři místa, kde si odpovědi odporují navzájem nebo se zákonem. Dvě z nich jsou otevřená dodnes (viz kap. 9).

Z původního textu a odpovědí vzniklo [zadani-v1.0.md](../02-zadani/zadani-v1.0.md): role a jejich oprávnění (kap. 3), funkční požadavky F1–F35 (kap. 4), nefunkční N1–N9 (kap. 5), legislativní L1–L9 (kap. 6), **co je mimo rozsah** (kap. 7), harmonogram (kap. 8) a **otevřené body k potvrzení** (kap. 9).

### 2.3 Kde jsou hranice systému

Hranice jsou **výsledek rozhodnutí, ne opomenutí**, a mají vlastní dokument: [vymezeni-rozsahu.md](../03-pozadavky/vymezeni-rozsahu.md). Říká, co je uvnitř, co je mimo rozsah (inzerce na externí portály, online platby, přepis v registru vozidel, účetnictví) a kde systém končí vůči okolí. Podstatná hranice, která se nemění ani po změně zadání: **peníze systém eviduje, nevyplácí.**

**Co u toho ukázat:** porovnání [zadani-puvodni.md](../02-zadani/zadani-puvodni.md) a [zadani-v1.0.md](../02-zadani/zadani-v1.0.md) vedle sebe. Je na nich vidět celý mechanismus — co bylo v textu, co se doptalo a co zůstalo otevřené.

## 3. Požadavky

*Odpovídá části 2 osnovy.*

### 3.1 Systém ID, priorit a stavů

Požadavky žijí v [katalogu požadavků](../03-pozadavky/katalog-pozadavku.md). Pravidla jsou v jeho kapitole 1:

| Prvek | Co znamená |
| --- | --- |
| **ID** | **F** funkční, **N** nefunkční, **L** legislativní. Číslo je stabilní a **nemění se ani po přečíslování dokumentu** — kvůli trasovatelnosti. Zrušený požadavek si své ID ponechá. |
| **Priorita** | **M** = musí být v první verzi, **S** = až v kompletní verzi. |
| **Stav** | *potvrzeno* (zákazník to řekl), *částečně* (řekl část), *otevřeno* (neřekl, a dokud neodpoví, nenavrhuje se podle toho). |
| **Zdroj** | U každého požadavku odkaz na větu zadání nebo na odpověď O1–O29, případně CR-01/1–8. |

### 3.2 Čísla

Stav k 7. 12. 2026, převzatý z kapitoly 7 katalogu. Čísla jsou tam spočítaná z tabulek v kapitolách 2 až 4, ne odhadnutá.

| Typ | Počet | M | S | potvrzeno | částečně | otevřeno |
| --- | --- | --- | --- | --- | --- | --- |
| Funkční | 35 | 32 | 3 | 33 | 2 | 0 |
| Nefunkční | 9 | 9 | 0 | 8 | 1 | 0 |
| Legislativní | 9 | 9 | 0 | 7 | 1 | 1 |
| **Celkem** | **53** | **50** | **3** | **48** | **4** | **1** |

Sloupec *předpoklad*, který tabulka měla dřív, zmizel: po odpovědích zákazníka už v tomto stavu žádný požadavek není. Zbývající nejistota je jmenovitá. Ve stavu *částečně* jsou **F24** (rozpor ve způsobech platby), **F16** (označení rezervovaných vozidel ve veřejné nabídce navrhl tým, zákazník ho nepotvrdil), **N9** (rychlé zakládání vozidel při přechodu ze současné tabulky doplnil tým) a **L5** (délka záruční lhůty). Ve stavu *otevřeno* je jediný požadavek, **L9** (právní opora propadnutí zálohy).

Jména těchto požadavků katalog do verze 0.8 uváděl chybně — seznam jmenoval F33 a N5, zatímco sloupec *Stav* v kapitolách 2 až 4 měl jako *částečně* označené F16 a N9. Počty byly správné, chybná byla jen jména. Našlo se to při přípravě prezentace pro M2 a je to opravené v katalogu v0.9, kde je seznam nově ověřený skriptem proti sloupci *Stav*. Je to přesně ta třída chyby, kvůli které se [matice trasovatelnosti](../06-zmeny/matice-trasovatelnosti.md) generuje a nepíše ručně.

### 3.3 Akceptační kritéria

Kapitola 5 katalogu obsahuje akceptační kritéria ke všem požadavkům priority M. Pět požadavků kritérium **nemá, a je u nich napsáno proč** (kap. 5.9): F19, F20 a F28 mají prioritu S a zákazník u nich zatím neurčil podrobnosti; u L5 by kritérium muselo zvolit jednu ze dvou rozporných záručních lhůt; L9 je ve stavu *otevřeno*.

Je to přímé plnění bodu 4 definice „hotovo“ z [README](../README.md): **otevřená otázka místo domyšleného detailu.**

### 3.4 Slovník

[slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md) je pro ostatní artefakty závazný: jeden pojem = jedna definice, nové pojmy jdou nejdřív do něj. Jeho kapitola 11 drží **čtyři pojmy ve stavu *otevřeno*** (Nákupní vs. Výkupní cena, Zákazník vs. Zájemce, Technický průkaz, Záruka), podle kterých se zatím nenavrhuje, a kapitola 12 srovnává každý pojem s odpovídající třídou modelu.

**Dobrý konkrétní příklad.** Pojmy *podržení* a *rezervace* tým od týdne 4 vedl jako dvě různé věci (otevřená otázka OT12). Zákazník je v [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) zaměňoval a teprve jeho odpověď CR-01/8 — *„Podržení je jen na slovo bez zálohy“* — je sloučila do jednoho pojmu, který se liší pouze tím, zda je u něj zaplacená záloha. Změna je vidět ve slovníku, v katalogu i v modelu tříd, kde ubyla celá jedna třída.

### 3.5 Aktéři

[akteri.md](../04-pripady-uziti/akteri.md) popisuje role a jejich cíle. Je u něj poctivě uvedeno, že **oprávnění pracovníka přípravy a účetní jsou odvozená, ne potvrzená** (otevřená otázka OT1).

## 4. Případy užití a scénáře

*Odpovídá části 3 osnovy.*

### 4.1 Celek

Seznam všech **30 případů užití** a jejich vazba na požadavky je v [pripady-uziti.md](../04-pripady-uziti/pripady-uziti.md), obrázek v [uc-diagram.svg](../diagrams/uc-diagram.svg) (zdroj [uc-diagram.puml](../diagrams/uc-diagram.puml)). Čísla UC jsou stabilní stejně jako ID požadavků.

Funkční požadavky F1–F35 jsou pokryté všechny. Nefunkční N1–N4, N8 a legislativní L3 se do UC diagramu nekreslí — jsou to vlastnosti celého systému, ne jednotlivé interakce, a visely by u všech UC najednou.

### 4.2 Proč zrovna pět klíčových UC

Výběr a jeho zdůvodnění jsou v [vyber-klicovych-uc.md](../04-pripady-uziti/vyber-klicovych-uc.md). Kritérium nebyl počet ani abeceda, ale **riziko**: přednost dostaly situace, kde nesprávná nebo neúplná analýza vede ke dvojímu příslibu, k nabídnutí nepřipraveného vozidla nebo k předání bez podkladů.

| UC | Proč je mezi klíčovými | Specifikace |
| --- | --- | --- |
| UC05 Změnit stav vozidla | Určuje, které vozidlo lze vůbec ukázat a prodat. | [uc05-zmenit-stav-vozidla.md](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) |
| UC09 Zaevidovat zájemce a domluvu | Místo, kde v systému vzniká stopa po tom, co bylo komu slíbeno. | [uc09-zaevidovat-zajemce-a-domluvu.md](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) |
| UC10 Podržet vozidlo pro zájemce | **Hlavní riziko celého zadání** — aby jedno vozidlo nebylo slíbeno dvakrát (chybový scénář E1). | [uc10-podrzet-vozidlo.md](../04-pripady-uziti/uc10-podrzet-vozidlo.md) |
| UC19 Prodat vozidlo | Dokončení závazku, doklady, komise a protiúčet. | [uc19-uc23-prodej-a-predani.md](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) |
| UC23 Předat vozidlo | Kontrolní seznam před předáním; hranicí vůči UC19 je podepsaná smlouva a stav *Prodáno*. | [uc19-uc23-prodej-a-predani.md](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) |

Kapitola 4 téhož dokumentu vyjmenovává **23 UC, které se vědomě podrobně nespecifikují**, a u každého říká proč. Není to opomenutí a nevyřazuje to jejich požadavky z rozsahu.

### 4.3 Co přibylo po CR-01

Změna zadání přesunula těžiště jednoho rizika: co se stane po vypršení podržení, přestalo být jednou větou v požadavku F13 a stalo se rozhodovacím místem se dvěma větvemi, dvěma dalšími rolemi a nakládáním s cizími penězi.

Proto k pěti specifikacím pro M1 přibyla šestá, [UC12 Vyřídit vypršelé podržení](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), a v témže dokumentu dva nové případy užití **UC29 Rozhodnout o vypršelé rezervaci se zálohou** a **UC30 Vypořádat zálohu**. Výběr pěti klíčových UC pro M1 se tím zpětně nemění — byl to rozhodnutí pro M1.

**Podrobnou specifikaci má tedy osm případů užití v pěti dokumentech** (UC19 s UC23 a UC12 s UC29 a UC30 sdílejí dokument, protože na sebe přímo navazují).

### 4.4 Activity diagramy

| Diagram | Co ukazuje |
| --- | --- |
| [activity-rezervace.svg](../diagrams/activity-rezervace.svg) | Průběh rezervace včetně větve po vypršení, která se po CR-01 dělí podle zaplacené zálohy. |
| [activity-prodej.svg](../diagrams/activity-prodej.svg) | Průběh prodeje a předání včetně kontrolního seznamu. |

## 5. Modely

*Odpovídá části 4 osnovy.*

### 5.1 Model není překreslené zadání

Model vznikal z toho, co musí fungovat ve scénářích, a **scénáře ho opravily zpětně**. Nejlepší doklad: review sekvenčního diagramu UC10 ukázalo, že chybí druhé ověření platné rezervace při ukládání. Opravil se scénář, ne diagram ([#22](https://github.com/Svoby25/is_autobazar/issues/22), pull request [#65](https://github.com/Svoby25/is_autobazar/pull/65)).

| Diagram | Co na něm je |
| --- | --- |
| [seq-uc01-zalozit-vozidlo.svg](../diagrams/seq-uc01-zalozit-vozidlo.svg) | Základní tok při založení vozidla. |
| [seq-uc10-podrzet-vozidlo.svg](../diagrams/seq-uc10-podrzet-vozidlo.svg) | Ověření platné rezervace při ukládání — výsledek zmíněného review. |
| [seq-uc12-vyridit-vyprsele-podrzeni.svg](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) | Větev se zaplacenou zálohou po CR-01. |

### 5.2 Proč jsou modely tříd dva a oba zůstávají

Tohle je nejčastější dotaz nad odevzdanými soubory, proto je u něj vlastní odstavec. **Nejsou to dvě verze téhož. Jsou to dvě různé otázky.**

| | [Doménový model](../05-modely/domenovy-model.md) | [Konsolidovaný model](../05-modely/trid-konsolidovany.md) |
| --- | --- | --- |
| Odpovídá na otázku | Jaké pojmy a vztahy v problému existují? | Unese tahle struktura všechno, co po systému chtějí scénáře? |
| Pro koho | Zákazník, validace pojmů. | Tým, kontrola úplnosti analýzy. |
| Obsahuje | Pojmy, vztahy, odpovědnosti, otevřené otázky. Vědomě **bez** operací, typů a klíčů, aby se o něm dalo mluvit se zákazníkem. | Navíc datové typy, operace, výčtové typy, viditelnosti, názvy rolí a rozlišené typy vazeb. |
| Tříd | 20 | 22 |
| Diagram | [trid-domenovy.svg](../diagrams/trid-domenovy.svg) | [trid-konsolidovany.svg](../diagrams/trid-konsolidovany.svg) |

Konsolidovaný model doménový **nenahrazuje a neruší**. Kdyby zůstal jen on, přišel by tým o model, nad kterým lze mluvit se zákazníkem; kdyby zůstal jen doménový, nebylo by čím doložit, že struktura unese scénáře.

Rozdílů mezi nimi je **sedm (D1–D7)** a kapitola 3 konsolidovaného modelu u každého uvádí zdroj — odpověď zákazníka, požadavek nebo krok scénáře. Dvě třídy navíc jsou *Zkušební jízda* (vynucuje ji odpověď na OT7: řidičský průkaz se eviduje jen u zkušebních jízd) a *Položka kontrolního seznamu* (vynucuje ji F23/3: u každé položky musí být vidět, kdo ji potvrdil a kdy). Zbylých 20 tříd má stejný název i význam jako v doménovém modelu a ve slovníku.

Kapitola 4 konsolidovaného modelu **obhajuje každý použitý typ vazby** — devět kompozic, tři sdílené agregace, jednu dědičnost — a navíc místa, kde kompozice vědomě *není*.

### 5.3 Stavová skica

[stavova-skica.md](../05-modely/stavova-skica.md) obsahuje dva stavové diagramy, a to, že jsou dva, je samo o sobě obhajované rozhodnutí.

| | Vozidlo | Rezervace |
| --- | --- | --- |
| Stavy | Evidováno, V přípravě, Připraveno k prodeji, Rezervováno, Prodáno, Předáno, Staženo z prodeje | platná, k dořešení, ukončená |
| Odkud | kap. 4.1 zadání v1.0, potvrzeno odpovědí na OT11 | CR-01, požadavky F30, F32, F35 |
| Diagram | [stavy-vozidla.svg](../diagrams/stavy-vozidla.svg) | [stavy-rezervace.svg](../diagrams/stavy-rezervace.svg) |

Rozhodující je stav **k dořešení**: je to stav **rezervace, ne vozidla**. Vozidlo zůstává *Rezervováno*, takže se nemění ani veřejná nabídka, ani požadavek F16, ani [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md). Kdyby byly oba automaty v jednom diagramu, tenhle rozdíl se ztratí — *k dořešení* by vedle stavů vozidla vypadalo jako další stav vozidla. Ze samotného textu CR-01 se to nepozná; teprve skica to ukáže na jednom obrázku.

### 5.4 Diagramy a jejich zdroje

V [`diagrams/`](../diagrams) je **deset dvojic** `.puml` + `.svg`. Obrázek se nekreslí ručně; generuje se z PlantUML a [kontrola v CI](../.github/workflows/diagramy.yml) u každého pull requestu ověřuje, že SVG odpovídá svému zdroji. Je to opatření k riziku R11 v [registru rizik](../01-rizeni/registr-rizik.md), které se už jednou naplnilo.

## 6. Změna zadání CR-01

*Odpovídá části 5 osnovy. Celý rozbor změny je obsahem M2; tady je jen to, co z ní zbylo ve výsledku.*

Zákazník v týdnu 11 požádal, aby se **vypršelá rezervace se zaplacenou nevypořádanou zálohou nesměla automaticky ukončit**. Zaplacená záloha mění rezervaci z nezávazného příslibu na závazek, který nesmí zaniknout bez rozhodnutí člověka.

Tým z toho udělal celý cyklus, a každý krok má vlastní dokument:

| Krok | Dokument |
| --- | --- |
| Rozbor dopisu zákazníka, odvozené požadavky, co v dopise není | [cr-01-vyprseni-rezervace-se-zalohou.md](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) |
| Dopad na řešení, cenu a termín | [analyza-dopadu-cr-01.md](../06-zmeny/analyza-dopadu-cr-01.md) |
| Dopis zákazníkovi s osmi doplňujícími otázkami | [odpoved-zakaznikovi-cr-01.md](../06-zmeny/odpoved-zakaznikovi-cr-01.md) |
| Odpovědi zákazníka CR-01/1 až CR-01/8 | [odpovedi-zakaznika-k-cr-01.md](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) |

**Rozsah změny:** 6 nových funkčních požadavků (F30–F35), 1 legislativní (L9, zatím nepotvrzený), 2 nové případy užití (UC29, UC30), 2 nové třídy v modelu, 6 dotčených pojmů ve slovníku a zúžení jednoho požadavku (F13). Odhad pracnosti **17–28 člověkodnů** (kap. 4 analýzy dopadu) — je to odhad týmu, ne nabídka.

**Co je na tom pro M3 podstatné:** změna se nezapracovala jen do textu požadavků. Prošla slovníkem, katalogem, čtyřmi specifikacemi UC, modelem tříd i pěti diagramy, a je to dohledatelné v rozdílu jednoho pull requestu, ne jen tvrzené. Doklad je v kapitole 7.

**Zákazník o zapracování CR-01 dosud nerozhodl.** Artefakty na této větvi jsou návrh k odsouhlasení.

Podrobný rozbor změny je v podkladu pro M2: [m2-zmena-a-konzistence.md](m2-zmena-a-konzistence.md). Tenhle dokument ho neopakuje.

## 7. Čím je doložená konzistence

*Odpovídá části 6 osnovy.*

Tvrzení „analýza je konzistentní“ se nedá odprezentovat, dá se jen ukázat. K tomu slouží [matice trasovatelnosti](../06-zmeny/matice-trasovatelnosti.md).

### 7.1 Jak matice vznikla

Vazby **nejsou psané ručně.** Kapitoly 3 a 4 matice jsou vygenerované z tabulek v katalogu požadavků, v přehledu UC a v doménovém modelu, takže se s nimi nemohou rozejít. Ručně je dopsaný jen výklad. Trasuje se tam i zpět: požadavek → akceptační kritérium → UC → specifikace → diagram → třída, a stejně tak od třídy a od UC zpátky k požadavkům.

### 7.2 Co ukázala

1. **Celá změna CR-01 je protrasovaná až do modelu.** Požadavky F30–F35 mají kritéria, případ užití, specifikaci, sekvenční i stavový diagram a třídu. Žádný článek řetězu nechybí. U změny, která přišla v týdnu 11, je to hlavní doklad, že se zapracovala celá.
2. **Žádný případ užití a žádná třída nevznikly bez požadavku.** Zpětná trasa je úplná: 30 UC a 20 tříd, všechny doložené. Je to přímý doklad pravidla, že výstup AI není potvrzený požadavek zákazníka.
3. **Jediný skutečný nález jsou dvě chybějící vazby** u třídy Domluva: F14 (zkušební jízda) a F17 (termín prohlídky) tato třída věcně pokrývá, ale ve sloupci *Zdroj* uvedené nejsou. Je to **chybějící zápis, ne chyba v návrhu**, a vede se jako [#73](https://github.com/Svoby25/is_autobazar/issues/73), aby se matice opravovala generováním, ne ručně.
4. **Jediný požadavek ve stavu *otevřeno* je L9** a jediný s nerozhodnutým rozporem L5. Matice ukazuje, kam ta nejistota sahá: L9 se dotýká UC10 a UC30 a jejich diagramů, L5 se dotýká UC23 a UC25.

### 7.3 Prázdná místa, která jsou v pořádku

Matice prošla **všechna** prázdná pole a rozdělila je na zdůvodněná a na mezery:

| Prázdné místo | Počet | Stav |
| --- | --- | --- |
| Požadavky bez případu užití | 6 | všechny zdůvodněné (vlastnosti celého systému, archivace) |
| Požadavky bez akceptačního kritéria | 5 | všechny zdůvodněné v kap. 5.9 katalogu |
| Požadavky bez třídy v modelu | 24 | 22 zdůvodněných, **2 mezery** (F14, F17) |
| Požadavky bez diagramu | 32 | zdůvodněné rozsahem podrobné analýzy |

### 7.4 Vlastní kontrola před milníkem

Nezávisle na matici proběhla [kontrola artefaktů podle definice „hotovo“](../01-rizeni/kontrola-pred-m1.md): 16 dokumentů a 4 diagramy proti šesti bodům definice z [README](../README.md). Mechanické kontroly (odkazy, tabulky verzí, osobní údaje, soulad ID) provedl skript, obsahové posouzení proběhlo ručně.

Našla **dvanáct nálezů N1–N12**. Jedenáct je opravených a oprava je dohledatelná v tabulkách verzí dotčených dokumentů; stav je zapsaný v kapitole 7 kontroly. **Jediný otevřený nález je N7** — čtyři artefakty neprošly kontrolou dalšího člena týmu. Nejde opravit textem, viz kapitoly 9 a 11.

## 8. Odhad rozsahu

*Odpovídá části 8 osnovy, společně s kapitolou 10.*

[odhad-ucp.md](../01-rizeni/odhad-ucp.md) převádí rozsah analýzy na pracnost metodou **Use Case Points**. Je to **odhad týmu, ne nabídka zákazníkovi**, a neměří práci týmu na semestrální analýze — měří hypotetickou realizaci systému dodavatelem.

### 8.1 Výpočet

| Krok | Hodnota | Odkud |
| --- | --- | --- |
| UAW (váhy aktérů) | 22 | kap. 3 odhadu |
| UUCW (váhy případů užití) | 285 | kap. 4.3, 30 UC |
| UUCP = UAW + UUCW | 307 | kap. 4.4 |
| × TCF (technické faktory) | 0,985 | kap. 5 |
| × ECF (faktory prostředí) | 0,905 | kap. 6.1 |
| **UCP** | **273,7** | kap. 7.1 |
| × 20 hodin na UCP | **5 473 hodin** | kap. 7.2 |
| **Výsledek** | **684 člověkodnů ≈ 34 člověkoměsíců** | kap. 7.3 |

### 8.2 Proč zrovna tahle varianta

Faktory prostředí popisují **tým, který by systém realizoval**. Takový tým neexistuje — zakázka není zadaná a dodavatel není vybraný. Tým proto spočítal dvě varianty a 7. 12. 2026 rozhodl, že **hlavní je varianta dodavatele** (ECF 0,905):

> Odhad má odpovědět na otázku „co by stálo tenhle systém postavit“, ne „co by stálo, kdybychom ho stavěli my“. Zákazník si dodavatele vybere a náš tým mezi kandidáty není.

Varianta s naším studentským týmem (ECF 1,325) zůstává v dokumentu jako **kontrola** a je z ní vidět, jak velký kus odhadu na té volbě visí — rozdíl mezi variantami je 46 % výsledku.

Volba má ještě jeden důsledek. Na dodavatelských hodnotách dávají **obě vodítka metody stejné číslo, 20 hodin na UCP** — Karnerovo původní i pravidlo Schneidera a Winterse. U varianty s naším týmem se rozcházela a volba normativu byla sporná; tady sporná není.

**Kontrola zdravým rozumem:** 684 člověkodnů odpovídá zhruba tříčlennému týmu pracujícímu rok. Zadání slibuje náhledovou verzi do 6 měsíců a kompletní systém do 12 — to spolu sedí.

### 8.3 Kde je odhad slabý

Dokument to pojmenovává sám a je to podstatné pro obhajobu:

- **Z 285 bodů UUCW je 180 odhadnutých** a jen 105 doložených počtem kroků skutečné specifikace. Kdyby se nespecifikované UC ukázaly o kategorii složitější, odhad stoupne o 36 %. Je to největší jediná nejistota dokumentu.
- **Ze sedmi z osmi hodnot ECF jsou nedoložené předpoklady** o dodavateli, kterého nikdo nevybral (otevřená otázka U5). Jediný doložený faktor je E6, stabilita požadavků, a ta je nepříznivá.
- **Sazbu ani normativ zákazník neuvedl.** 20 h/UCP je hodnota z metody, ne ze zadání.

### 8.4 Rozchod s odhadem CR-01

Dílčí UCP za UC29 a UC30 vychází na **45 člověkodnů**, zatímco [analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md) odhaduje celou změnu po oblastech práce na **17–28 člověkodnů**. Je to **1,6 až 2,6násobek** a volba dodavatelského ECF rozchod zmenšila, ale neodstranila.

Tým ho vysvětluje vlastností metod, ne chybou: **UCP odhaduje projekt na zelené louce, odhad po oblastech odhaduje přírůstek k rozpracovanému řešení.** Váha případu užití v UCP je průměrný podíl UC na celém projektu včetně analýzy, integrace, testů a režie — a většinu té režie u přírůstku už nese to, co je hotové. Pro CR-01 proto tým bere jako platný odhad po oblastech; UCP bere jako kontrolu řádu u celého systému.

## 9. Co tým neví

*Odpovídá části 7 osnovy. Tahle kapitola není omluva na konec — je to samostatný bod a u obhajoby se nekrátí.*

Definice „hotovo“ v [README](../README.md) vyžaduje otevřené otázky místo domýšlení a pravidlo předmětu říká, že výstup AI není potvrzený požadavek zákazníka. Všechno, co následuje, je v repozitáři zapsané jako otevřené — není to objeveno teď.

Katalog eviduje **26 otevřených otázek OT1 až OT26**. Jednadvacet má odpověď; **pět jich zákazník nezodpověděl.**

### 9.1 Otázky, které blokují práci

Dokud na ně zákazník neodpoví, podle dotčených požadavků se **nenavrhuje**.

| ID | Co není jasné | Co blokuje |
| --- | --- | --- |
| **OT23** | Je propadnutí zálohy po 30 dnech automatický úkon systému, nebo ho musí zaznamenat seniorní obchodník? Odpověď CR-01/3 zní jako automatické propadnutí, ale text CR-01 žádá, aby vypořádání provedla oprávněná osoba. **Jediné místo, kde si odpověď a text změny odporují.** | F33, F35. Rozhoduje o tom, co systém po 30 dnech udělá sám, a o rozpětí odhadu u F35. |
| **OT24** | Na čem propadnutí zálohy stojí právně? Je lhůta 30 dní a propadnutí součástí ujednání, které zájemce podepíše? | L9, F35. Záloha je obecně vratná, pokud se strany nedohodnou jinak. Vede na požadavek **L9**, jediný ve stavu *otevřeno*. |
| **OT5** | Délka záruční lhůty. Odpověď zákazníka a legislativní požadavek **si odporují**. | L5. Bez rozhodnutí nejde napsat akceptační kritérium, protože by muselo jednu lhůtu zvolit. |

**L9 je požadavek, podle kterého se vědomě nenavrhuje.** Doplnil ho tým po odpovědi CR-01/3 a **není to právní posouzení — tým ho dělat nebude.** V modelu proto chybí záměrně, ne opomenutím; [konsolidovaný model](../05-modely/trid-konsolidovany.md) umí propadnutí zaznamenat, ale k právní opoře se nevyjadřuje.

### 9.2 Otázky, které jen upřesňují

Lze je doplnit později bez zásahu do jádra.

| ID | Co není jasné | Dotčené |
| --- | --- | --- |
| OT25 | Eviduje se u vypořádání zálohy důvod? Na tuto část otázky zákazník neodpověděl. | F33, F26 |
| OT26 | Znamená „vrátit může jen majitel“, že majitel vrácení sám provede, nebo že ho jen schválí? | F33, kap. 2.8 katalogu |
| OT14 | Jak dlouho se archivují údaje a doklady podle AML? Text L3 uvádí 2 roky, původní akceptační kritérium uvádělo 10 let. | L3, L8 |
| OT3 | Rozpor ve způsobech platby: odpověď O13 uvádí převod a kartu, odpověď O26 hotovost do 100 000 Kč. Zákazník odpověděl, rozpor u F24 ale zůstal. | F24 |
| OT10 | Platí priorita M pro všechny nefunkční a legislativní požadavky? Zákazník odpověděl jen tolik, že podpora na tablet nemusí být okamžitě. | N1–N9, L1–L8 |

### 9.3 Co zákazník nezodpověděl vůbec

Z kapitoly 9 [zadání v1.0](../02-zadani/zadani-v1.0.md) zůstávají nezaškrtnuté body, které nemají ani vlastní otevřenou otázku v katalogu:

| Otevřený bod | Proč na něm záleží |
| --- | --- |
| **Výše rozpočtu** | Zákazník uvádí dodržení rozpočtu jako svou prioritu, ale **jeho výši neuvedl**. [Odhad UCP](../01-rizeni/odhad-ucp.md) proto nejde s ničím porovnat a cenu CR-01 nelze vyčíslit. Zadání říká, že při hrozbě překročení se snižuje rozsah požadavků priority S — kandidáti jsou F19, F20 a F28. |
| **Podpora po dodání** | Kdo bude systém spravovat po dodání a jakou podporu zákazník požaduje. Není v odhadu a není v rozsahu. |
| **Četnost schůzek během vývoje** | Odpověď O23 (jednou ročně) neodpovídá plánu s náhledovou verzí za půl roku. |

### 9.4 Otázky, které tým otevřel sám

Nevznikly z mlčení zákazníka, ale z práce na modelech a odhadu. Jsou vedené odděleně, aby se nepletly s OT.

| Zdroj | Značení | Čeho se týkají |
| --- | --- | --- |
| [Konsolidovaný model](../05-modely/trid-konsolidovany.md) kap. 8.2 | K1–K6 | Jednotka marže, evidence historie změn, povinné údaje zájemce a komitenta, Zkušební jízda jako podtřída, nový pojem do slovníku, zda zálohu skládá zájemce nebo zákazník. Tým navrhuje doplnit K1–K3 do katalogu jako řádné otevřené otázky. |
| [Doménový model](../05-modely/domenovy-model.md) kap. 5.2 | Q1–Q5 | Pravidlo řazení pořadí zájemců, vztah Zájemce a Zákazníka, okamžik převodu u protiúčtu, kam patří doklady, zda se upozornění evidují. |
| [Odhad UCP](../01-rizeni/odhad-ucp.md) kap. 10 | U1, U2, U4, U5 | Sazba za hodinu, co se počítá do transakcí, zda odhad platí i pro požadavky priority S, nakolik předpoklady o dodavateli odpovídají realitě. U3 je rozhodnuto. |
| [Slovník](../03-pozadavky/slovnik-pojmu.md) kap. 11 | — | Tři pojmy ve stavu *otevřeno* (Nákupní vs. Výkupní cena, Zákazník vs. Zájemce, Technický průkaz) nemají v katalogu vlastní otevřenou otázku. Patří tam doplnit. |

### 9.5 Co tým ví, že má slabé

| Co | Stav |
| --- | --- |
| **Připomínky z M1** | Prezentace M1 proběhla 19. 11. 2026, ale **nejsou zapsané žádné připomínky** — ani v issue, ani jinde v repozitáři. Nedá se odlišit, jestli žádné nepadly, nebo jestli padly a nikdo si je nezapsal. Opravy se proto neodvozují od připomínek zvenčí, ale od vlastní kontroly; viz [plan-oprav-po-m1.md](../01-rizeni/plan-oprav-po-m1.md) kap. 1. |
| **Kontrola čtyř artefaktů** | Nález **N7**: slovník, vymezení rozsahu, aktéři a přehled UC byly sloučeny bez schválení druhým členem, tehdy ještě `main` nebyla chráněná. Blokuje bod 6 definice „hotovo“. **Textem to opravit nejde, potřebuje to druhého člověka** — vedeno jako #60. |
| **Dvě chybějící vazby v modelu** | F14 a F17 u třídy Domluva, viz kap. 7.2, bod 3. [#73](https://github.com/Svoby25/is_autobazar/issues/73). |
| **Předpoklady místo odpovědí** | Oprávnění pracovníka přípravy a účetní (OT1), rozsah údajů o zájemci a komitentovi (K3), umístění data přepisu (D6). Všude je u toho ve slovníku i v katalogu uvedený stav. |
| **Rozchod odhadů u CR-01** | 1,6 až 2,6násobek mezi UCP a odhadem po oblastech, viz kap. 8.4. Vysvětlený, ale neodstraněný. |
| **Rizika** | Co tým ví, že mu může ublížit, je v [registru rizik](../01-rizeni/registr-rizik.md) — zejména R1 (zákazník neodpoví včas), R5 (artefakty se rozejdou), R9 (výstup AI jako potvrzený fakt) a R15 (propadnutí zálohy bez právní opory). |

## 10. Jak vznikala tahle analýza a jaký podíl na ní měla AI

*Odpovídá části 8 osnovy, společně s kapitolou 8.*

### 10.1 Pravidlo

[README](../README.md) i pravidla předmětu říkají totéž: **AI je pomocný nástroj — na formulaci otázek, návrh struktury a hledání rozporů. Výstup AI není potvrzený požadavek zákazníka.** U rozhodnutí, na kterých se AI podílela, musí být uvedeno, že vznikla s pomocí AI a **jak byla ověřena**. Riziko, že se výstup AI dostane do dokumentace jako potvrzený fakt, je v registru vedeno jako R9.

### 10.2 Kde to je zapsané

Není to na jednom místě schválně: záznam patří **do tabulky verzí toho dokumentu, kterého se rozhodnutí týká**. Prakticky každý artefakt v repozitáři má v tabulce verzí větu „Připraveno s pomocí AI“ a za ní konkrétní způsob ověření.

### 10.3 Čím se ověřovalo

Způsoby se liší podle druhu artefaktu a jsou doložitelné:

| Způsob ověření | Kde se použil |
| --- | --- |
| **Každý krok scénáře proti konkrétnímu požadavku nebo odpovědi zákazníka**; co se ověřit nedalo, je vedeno jako otevřená otázka. | Všech pět specifikací UC ([UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md), [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md), [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), [UC19/UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md)). |
| **Každá úprava proti konkrétní větě dopisu zákazníka.** | [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), [doménový model](../05-modely/domenovy-model.md) v0.3 a v0.4, [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) v0.2, [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) v0.2. |
| **Generování z tabulek zdrojových dokumentů místo ručního psaní**, aby se výsledek nemohl rozejít se zdrojem. | [Matice trasovatelnosti](../06-zmeny/matice-trasovatelnosti.md) kap. 3 a 4. Ručně je jen výklad v kap. 2, 5 a 6. |
| **Vyhledání všech výskytů pojmu v repozitáři** místo odhadu seznamu dotčených míst. | [Analýza dopadu CR-01](../06-zmeny/analyza-dopadu-cr-01.md) kap. 3 — hledalo se *rezervace*, *podržení*, *záloha*. |
| **Každé číslo má uvedený zdroj**, u odhadnutých hodnot je to výslovně označeno jako odhad. | [Odhad UCP](../01-rizeni/odhad-ucp.md) — u UC se specifikací je zdrojem počet kroků hlavního scénáře, který si lze přepočítat. |
| **Ověření proti zdroji diagramu**, že každá uvedená operace a odvozený atribut v modelu skutečně jsou. | [Konsolidovaný model](../05-modely/trid-konsolidovany.md) v0.2 proti [`trid-konsolidovany.puml`](../diagrams/trid-konsolidovany.puml). |
| **Skript na mechanické kontroly** — odkazy, tabulky verzí, osobní údaje, soulad ID. Obsahové posouzení ručně. | [Kontrola před M1](../01-rizeni/kontrola-pred-m1.md). |
| **Automatická kontrola v CI** u každého pull requestu, že obrázek odpovídá svému zdroji. | [`.github/workflows/diagramy.yml`](../.github/workflows/diagramy.yml) pro všech deset diagramů. |
| **Kontrola dalším členem týmu** před sloučením pull requestu, podle šesti bodů definice „hotovo“. | Workflow v [README](../README.md); u čtyř artefaktů chybí, viz nález N7. |

### 10.4 Jak tým pracoval

Práce šla přes **issues, větve a pull requesty**, `main` je chráněná a nezapisuje se do ní přímo. Každý úkol má jednoho řešitele, nejvýše dva rozpracované úkoly na člena, a každý pull request má kontrolovat druhý člen. Plán po týdnech je v [plan-semestru.md](../01-rizeni/plan-semestru.md); rozdělení rolí v tabulce týmu v [README](../README.md).

**Co by tým udělal jinak** — to je zapsané v kapitole 4 [registru rizik](../01-rizeni/registr-rizik.md) jako rizika, která se skutečně naplnila:

- Část práce skončila jako přílohy v komentářích u issues, dva soubory dokonce v `.xlsx`. Postup musí být popsaný i pro toho, kdo git nezná — návod přibyl do README až potom.
- Pull request se strukturou repozitáře čekal na sloučení dva týdny a mezitím na něj navázalo pět dalších. Prázdný `main` je nejspíš důvod, proč lidé posílali práci do komentářů — neměli ji kam dát.
- Dva úkoly z týdnů 3 a 4 nebyly hotové v termínu. Rozdělení rolí bylo hotové až po termínu obou. Úkol bez řešitele se neudělá.

Jak se plán musel přepsat poté, co M2 i M3 padly na jeden čtvrtek 10. 12. 2026, je v [plan-do-m3.md](../01-rizeni/plan-do-m3.md): plán semestru počítal s M3 až 17. 12., takže ze zbývajících deseti dnů se staly tři.

## 11. Stav odevzdání

### 11.1 Pravidlo, podle kterého se rozhodovalo o verzích

Podle [README](../README.md) je **v0.x** pracovní verze a **v1.0** verze schválená týmem nebo odevzdaná na milník. Verze se nepíše do názvu souboru, historii drží Git.

Verze se **nezvyšovaly plošně**. Na v1.0 jde artefakt, který je uzavřený (nemá se v něm už co měnit), **nestojí na nezodpovězené otázce zákazníka** a prošel kontrolou. Pracovní zůstává všechno ostatní, a u každého je níže napsáno proč. Záznamy o stavu v čase — kontrola před M1, plán semestru, odpovědi zákazníka — se nezvyšují vůbec; nejsou to schvalované artefakty, ale doklady toho, co kdy platilo.

### 11.2 Artefakty

Sloupec *Kontrola* říká, zda artefakt prošel kontrolou dalšího člena týmu podle bodu 6 definice „hotovo“.

| Artefakt | Verze | Kontrola | Proč tahle verze |
| --- | --- | --- | --- |
| [README.md](../README.md) | — | — | Pravidla týmu, bez tabulky verzí. Tabulka týmu je vyplněná. |
| [ODEVZDANI.md](../ODEVZDANI.md) | 0.1 | **ne** | Rozcestník odevzdání, vznikl v den odevzdání. Kontrola dalšího člena čeká. Pracovní. |
| [01-rizeni/kanban.md](../01-rizeni/kanban.md) | 0.1 | **ne** | Čitelný export tabule k datu odevzdání. Stav se mění s každou kartou, proto zůstává pracovní. |
| [01-rizeni/plan-semestru.md](../01-rizeni/plan-semestru.md) | 0.2 | ano | Plán, ne schvalovaný artefakt. Zůstává pracovní. |
| [01-rizeni/registr-rizik.md](../01-rizeni/registr-rizik.md) | 0.4 | ano | Reviduje se průběžně podle kap. 5. Uzavřít ho verzí 1.0 by bylo nepravdivé. |
| [01-rizeni/plan-oprav-po-m1.md](../01-rizeni/plan-oprav-po-m1.md) | 0.1 | ano | Záznam stavu připomínek z M1 a plán oprav. Rozdělení řešitelů je návrh ke schválení. Pracovní. |
| [01-rizeni/plan-do-m3.md](../01-rizeni/plan-do-m3.md) | 0.1 | ano | Plán dokončení, rozdělení práce je návrh ke schválení koordinátorem. Pracovní. |
| [01-rizeni/kontrola-pred-m1.md](../01-rizeni/kontrola-pred-m1.md) | 0.3 | ano | Záznam o stavu ke dni kontroly. Nálezy se zpětně nemění. |
| [01-rizeni/odhad-ucp.md](../01-rizeni/odhad-ucp.md) | 0.3 | **ne** | Čtyři otevřené otázky U1, U2, U4, U5 a chybějící kontrola. Převod na Kč v kap. 7.5 stojí na předpokládané sazbě, ne na údaji zákazníka. Pracovní. |
| [02-zadani/zadani-puvodni.md](../02-zadani/zadani-puvodni.md) | — | ano | Text zákazníka, záměrně bez tabulky verzí a bez úprav. |
| [02-zadani/otazky-a-odpovedi.md](../02-zadani/otazky-a-odpovedi.md) | **1.0** | ano | Uzavřený záznam toho, co zákazník řekl. Nemění se. |
| [02-zadani/zadani-v1.0.md](../02-zadani/zadani-v1.0.md) | 1.3 | ano | Schválená řada v1.x; kap. 9 drží otevřené body jako nezaškrtnuté položky. |
| [03-pozadavky/katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md) | 0.9 | ano | **Zůstává pracovní:** požadavek L9 je ve stavu *otevřeno* a čeká na odpověď na OT24, L5 na OT5. |
| [03-pozadavky/slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md) | 0.6 | **ne (N7)** | **Zůstává pracovní** ze dvou důvodů: čtyři pojmy mají v kap. 11 stav *otevřeno* a chybí kontrola dalšího člena. |
| [03-pozadavky/vymezeni-rozsahu.md](../03-pozadavky/vymezeni-rozsahu.md) | 0.3 | **ne (N7)** | Chybí kontrola dalšího člena; kap. 4 drží otevřené otázky. Pracovní. |
| [04-pripady-uziti/akteri.md](../04-pripady-uziti/akteri.md) | 0.3 | **ne (N7)** | Chybí kontrola dalšího člena; oprávnění části rolí jsou odvozená (OT1). Pracovní. |
| [04-pripady-uziti/pripady-uziti.md](../04-pripady-uziti/pripady-uziti.md) | 0.5 | **ne (N7)** | Chybí kontrola dalšího člena; kap. *Otevřené body k diagramu*. Pracovní. |
| [04-pripady-uziti/vyber-klicovych-uc.md](../04-pripady-uziti/vyber-klicovych-uc.md) | **1.0** | ano | **Zvýšeno.** Uzavřené rozhodnutí o rozsahu podrobné analýzy pro M1, které se podle kap. 5 zpětně nemění, a nestojí na žádné otevřené otázce. |
| [04-pripady-uziti/uc05-zmenit-stav-vozidla.md](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) | 0.2 | ano | Kap. 7 drží otevřené otázky. Pracovní. |
| [04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) | 0.2 | ano | Kap. 7 drží otevřené otázky. Pracovní. |
| [04-pripady-uziti/uc10-podrzet-vozidlo.md](../04-pripady-uziti/uc10-podrzet-vozidlo.md) | 0.3 | ano | Kap. 8 drží otevřené otázky a předpoklady, dotýká se L9. Pracovní. |
| [04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | 0.3 | ano | Stojí přímo na blokujících OT23 a OT24. Pracovní. |
| [04-pripady-uziti/uc19-uc23-prodej-a-predani.md](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | 0.1 | ano | Kap. 9 drží otevřené otázky, mimo jiné záruku (OT5). Pracovní. |
| [05-modely/domenovy-model.md](../05-modely/domenovy-model.md) | 0.5 | ano | Otevřené otázky Q1–Q5. Pracovní. |
| [05-modely/trid-konsolidovany.md](../05-modely/trid-konsolidovany.md) | 0.2 | ano | Šest nových otevřených bodů K1–K6. Pracovní. |
| [05-modely/stavova-skica.md](../05-modely/stavova-skica.md) | 0.1 | **ne** | Kap. 6 drží nepotvrzené přechody a kontrola dalšího člena čeká. Pracovní. |
| [06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) | 0.1 | **ne** | Kontrola analytikem čeká; zákazník o zapracování změny nerozhodl. Pracovní. |
| [06-zmeny/analyza-dopadu-cr-01.md](../06-zmeny/analyza-dopadu-cr-01.md) | 0.1 | **ne** | Změna není schválena a odhad drží rozpětí kvůli OT23 a OT24. Pracovní. |
| [06-zmeny/odpoved-zakaznikovi-cr-01.md](../06-zmeny/odpoved-zakaznikovi-cr-01.md) | **1.0** | ano | **Zvýšeno.** Odeslaný dopis, na který zákazník odpověděl. Je to doklad toho, co mu bylo předloženo; obsah se nemění. |
| [06-zmeny/odpovedi-zakaznika-k-cr-01.md](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) | **1.0** | ano | Uzavřený záznam toho, co zákazník řekl. Nemění se. |
| [06-zmeny/matice-trasovatelnosti.md](../06-zmeny/matice-trasovatelnosti.md) | 0.2 | **ne** | Kontrola dalšího člena čeká. Mezery, které matice hlásila ve verzi 0.1, jsou opravené. Pracovní. |
| [07-prezentace/m2-zmena-a-konzistence.md](m2-zmena-a-konzistence.md) | 0.2 | **ne** | Podklad pro obhajobu M2, který proběhne 10. 12. Kontrola dalšího člena čeká. Pracovní. |
| [07-prezentace/osnova-zaverecne-prezentace.md](osnova-zaverecne-prezentace.md) | 0.2 | **ne** | Rozdělení částí na role je návrh ke schválení a rozpočet času není ověřený zkouškou. Pracovní. |
| [07-prezentace/zaznam-predani.md](zaznam-predani.md) | 0.1 | **ne** | Šablona k vyplnění během konzultace. Vyplní se až na M3. |
| 07-prezentace/finalni-dokumentace.md (tento soubor) | 0.3 | **ne** | Kontrola dalšího člena čeká. Pracovní. |
| [diagrams/README.md](../diagrams/README.md) | 0.1 | **ne** | Přehled dvojic zdroj–export a návod na přegenerování. Kontrola dalšího člena čeká. Pracovní. |
| [`diagrams/`](../diagrams) — 10× `.puml` + `.svg` | — | CI | Soulad obrázku se zdrojem hlídá [kontrola v CI](../.github/workflows/diagramy.yml) u každého pull requestu. |

**Shrnutí:** na **v1.0** jde v tomto odevzdání [výběr klíčových UC](../04-pripady-uziti/vyber-klicovych-uc.md) a [odpověď zákazníkovi k CR-01](../06-zmeny/odpoved-zakaznikovi-cr-01.md). Na v1.0 už byly [otázky a odpovědi](../02-zadani/otazky-a-odpovedi.md), [odpovědi zákazníka k CR-01](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) a [zadání](../02-zadani/zadani-v1.0.md) v řadě v1.x. Všechno ostatní zůstává pracovní z důvodů v tabulce.

### 11.3 Otevřené body odevzdání

1. **Nález N7 — chybějící kontrola dalšího člena u čtyř artefaktů** (karta #60, zrušena 7. 12. 2026; nález zůstává zapsaný v kap. 7 [kontroly před M1](../01-rizeni/kontrola-pred-m1.md)). Týká se slovníku, vymezení rozsahu, aktérů a přehledu UC. **Nejde to opravit textem a nejde to udělat autorem** — potřebuje to druhého člověka. Dokud se nestane, tyhle čtyři artefakty nemohou na v1.0, i kdyby byly obsahově hotové. Je to jediný otevřený nález z kontroly před M1 a zároveň jediný důvod, proč nejsou všechny dokumenty ve v1.0.
2. **Kontrola dalším členem týmu u artefaktů z posledních dvou týdnů.** Stavová skica, konsolidovaný model, matice trasovatelnosti, odhad UCP, podklad pro M2, osnova prezentace a tenhle dokument vznikly těsně před milníkem a kontrolu dalšího člena zatím nemají. Není to nález N7 — ten je o artefaktech sloučených bez schválení v době, kdy `main` nebyla chráněná — ale bodu 6 definice „hotovo“ to nevyhovuje stejně. Odkazy na ně se rozsvítí po sloučení; proto jsou v tomto dokumentu uvedené jménem, ne odkazem.
3. **Kontrola matice po opravě [#73](https://github.com/Svoby25/is_autobazar/issues/73).** F14 a F17 mají nově doloženou vazbu na třídu Domluva a matice je po přegenerování bez mezer. Zbývá, aby to po někom z týmu přečetl druhý člověk — platí pro ni bod 2 výše.
4. **Označení odevzdaného stavu tagem `M3`** podle pravidel verzování v [README](../README.md), až budou všechny pull requesty sloučené.

## 12. Vazby na ostatní artefakty

- **Pořadí a výběr artefaktů pro obhajobu:** [osnova-zaverecne-prezentace.md](osnova-zaverecne-prezentace.md). Tento dokument se drží jejího pořadí, viz kap. 1.3.
- **Zápis závěrů z konzultace:** [zaznam-predani.md](zaznam-predani.md), vyplňuje se přímo během hovoru.
- **Pravidla, workflow a definice „hotovo“:** [README](../README.md).
- **Pojmy:** [slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md) je závazný pro celý repozitář, tenhle dokument nevyjímaje.
