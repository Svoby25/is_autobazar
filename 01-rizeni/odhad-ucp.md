# Ruční odhad nákladů realizace — Use Case Points

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.3 | 7. 12. 2026 | Jan Svoboda | Doplněna kap. 7.5 — ilustrativní převod odhadu na cenu (#79). Povinný obsah finální sestavy žádá u přílohy cv12 osobohodiny i Kč. Sazbu zákazník neuvedl, přepočet proto stojí na **předpokladu týmu 1 500 Kč/h** s rozpětím 1 200–1 800 Kč a je výslovně označený jako ilustrace, ne nabídka. Otázka U1 zůstává otevřená a doplněn do ní odkaz na novou kapitolu. Vzniklo s pomocí AI, ověřeno přepočtem všech součinů v tabulce proti hodinám z kap. 7.3 a 9.1. |
| 0.2 | 7. 12. 2026 | Jan Svoboda | Rozhodnuta otázka U3: **hlavní variantou ECF je dodavatel** (0,905), ne náš tým. Přepočítány kapitoly 6 až 9 — UCP klesá z 400,7 na **273,7** a odhad z 1 002 na **684 člověkodnů**. Volba 20 h/UCP tím přestává být sporná: pravidlo Schneidera a Winterse dává na dodavatelských hodnotách stejné pásmo jako Karner. Varianta s naším týmem zůstává jako kontrola v kap. 6.2 a v citlivosti. Dílčí odhad CR-01 klesá z 65 na 45 člověkodnů, rozchod s analýzou dopadu se zmenšil z 2,3–3,8násobku na 1,6–2,6násobek, ale nezmizel. Přibyla otevřená otázka U5 (sedm z osmi hodnot ECF jsou nedoložené předpoklady o dodavateli). Rozhodnutí je volba týmu, ne údaj ze zadání. |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze odhadu podle metody Use Case Points. Vstupy převzaty z [aktérů](../04-pripady-uziti/akteri.md), [seznamu případů užití](../04-pripady-uziti/pripady-uziti.md), pěti specifikací klíčových UC a nefunkčních požadavků N1–N9 v [katalogu](../03-pozadavky/katalog-pozadavku.md). Připraveno s pomocí AI; **ověřeno tak, že každé číslo v tabulkách níže má uvedený zdroj** — u UC se skutečnou specifikací je to počet kroků hlavního scénáře, který si lze přepočítat v odkazovaném dokumentu, u ostatních UC je zařazení označeno jako **odhad**. Hodnoty faktorů prostředí (ECF) se doložit nedají a jsou vedeny jako odhad týmu. Dokument zatím nekontroloval další člen týmu. |

## 1. K čemu tenhle dokument je a k čemu není

Je to **odhad týmu, ne nabídka zákazníkovi.** Metoda Use Case Points převádí rozsah analýzy na pracnost podle počtu a složitosti případů užití. Dává řádovou představu o velikosti práce, ne cenu.

Zákazník v kapitole 8 [zadání v1.0](../02-zadani/zadani-v1.0.md) říká, že **prioritou je dodržení rozpočtu**, a termín pevný není. **Výši rozpočtu zatím neuvedl** — je to stále nezaškrtnutý otevřený bod v kapitole 9 zadání („☐ Výše rozpočtu“). Dokud ji neuvede, nelze odhad porovnat s ničím a nelze z něj udělat cenu. Totéž konstatuje kapitola 4 [analýzy dopadu CR-01](../06-zmeny/analyza-dopadu-cr-01.md).

Tento výstup vyplývá z plánu cvičení na týden 12 („ruční odhad nákladů realizace pomocí Use Case Points“). V [plánu semestru](plan-semestru.md) chyběl, proto k němu neexistuje issue.

### Co odhad nepokrývá

UCP měří **analýzu, návrh, vývoj a testy** dodávaného softwaru. Nepokrývá:

| Co není v odhadu | Proč je to podstatné |
| --- | --- |
| **Provoz a hosting** | Zadání nezmiňuje, kde systém poběží. N2 (výpadek nejvýše 1 pracovní den) a N3 (denní záloha) provozní nároky mají, ale v UCP se projeví jen jako technický faktor, ne jako hodiny. |
| **Migrace dat** z dnešní tabulky a papírových složek | Podle N9 data přepíší **zaměstnanci ručně**, tedy náklad nese zákazník, ne dodavatel. V odhadu je jen funkce pro rychlé zakládání vozidla (N9, UC01). |
| **Školení** | Zadání ho plánuje na měsíc 12 („zaškolení zaměstnanců“). Technický faktor T13 je v této metodě o školicích funkcích v systému, ne o kurzu pro 10 lidí. |
| **Podpora po dodání** | Kapitola 9 zadání to vede jako otevřený bod: „Kdo bude systém spravovat po dodání a jakou podporu od dodavatele klient požaduje?“ |
| **Licence a nákup hardwaru** | Zadání neurčuje. |
| **Práce mimo rozsah** | Inzerce na externí portály, online platby, přepis v registru vozidel a účetnictví jsou podle kapitoly 7 zadání mimo rozsah. |

Odhad také **neměří práci našeho týmu na semestrální analýze**. Měří hypotetickou realizaci systému dodavatelem.

## 2. Postup

Standardní postup metody, pět kroků:

1. **UAW** — součet vah aktérů (kapitola 3).
2. **UUCW** — součet vah případů užití (kapitola 4).
3. **UUCP = UAW + UUCW** — neupravené body.
4. **TCF a ECF** — technické faktory a faktory prostředí (kapitoly 5 a 6).
5. **UCP = UUCP × TCF × ECF**, přepočet na hodiny (kapitola 7).

Pojmy jsou ze [slovníku](../03-pozadavky/slovnik-pojmu.md). Stav analýzy odpovídá větvi se zpracovanou změnou [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), tedy včetně F30–F35, UC29 a UC30.

## 3. UAW — váhy aktérů

Pravidlo metody: aktér **jednoduchý** = jiný systém s definovaným rozhraním (váha 1), **střední** = jiný systém přes protokol nebo výměnu souborů (2), **složitý** = člověk pracující přes uživatelské rozhraní (3).

Aktéři jsou převzati z [akteri.md](../04-pripady-uziti/akteri.md), včetně těch nezvalidovaných.

| Aktér | Kategorie | Váha | Proč tato kategorie |
| --- | --- | --- | --- |
| Obchodník | složitý | 3 | Člověk pracující přes obrazovky systému. Spouští většinu UC. |
| Seniorní obchodník | složitý | 3 | Člověk. Specializace obchodníka s vlastními rozhodovacími obrazovkami (UC08, UC21, UC29, UC30). |
| Majitel | složitý | 3 | Člověk. Vlastní obrazovky přehledů (UC26), historie (UC27) a správy uživatelů (UC28). |
| Účetní | složitý | 3 | Člověk. Role **nezvalidována** (OT1) — viz citlivost v kap. 8. |
| Pracovník přípravy | složitý | 3 | Člověk. Role **nezvalidována** (OT1). |
| Zájemce | složitý | 3 | Člověk pracující přes veřejnou část webu (UC14, UC15). |
| Účetní systém (Pohoda) | střední | 2 | Jiný systém (F26, OT6: Pohoda, „na všechny faktury“). **Způsob napojení zákazník neuvedl** — kdyby šlo o publikované rozhraní, patřil by do kategorie jednoduchý (1). Střední je volba týmu, protože výměna dokladů bývá přes soubory nebo integrační službu. |
| Firemní e-mailová schránka | střední | 2 | Jiný systém, komunikace přes poštovní protokol (F20). Není to rozhraní navržené pro nás. |

| Kategorie | Počet | Váha | Mezisoučet |
| --- | --- | --- | --- |
| Jednoduchý | 0 | 1 | 0 |
| Střední | 2 | 2 | 4 |
| Složitý | 6 | 3 | 18 |
| **UAW** | **8** | | **22** |

*Čas* jako aktér se nezavádí — [akteri.md](../04-pripady-uziti/akteri.md) to říká výslovně a váže to na nezodpovězenou OT23. Viz kapitola 8.

## 4. UUCW — váhy případů užití

Pravidlo metody podle počtu kroků (transakcí) scénáře: **jednoduchý** ≤ 3 kroky (váha 5), **střední** 4–7 kroků (10), **složitý** více než 7 kroků (15).

**Použité pravidlo počítání:** počítáme **kroky hlavního scénáře**. Alternativní a chybové scénáře se do počtu nezapočítávají; jejich počet je v tabulce uveden jen jako informace o tom, nakolik je zařazení na hranici. Toto pravidlo volí tým, metoda jednoznačný návod nedává. Důsledek je, že UC s mnoha větvemi (UC05, UC12) jsou spíš podhodnocené — viz kapitola 8.

### 4.1 Případy užití se skutečnou specifikací

U těchto osmi je počet kroků **spočítaný ve specifikaci**, dá se v odkazovaném dokumentu přepočítat.

| UC | Název | Kroky hlavního scénáře | Zdroj | Alt. / chyb. scénáře | Kategorie | Váha |
| --- | --- | --- | --- | --- | --- | --- |
| UC05 | Změnit stav vozidla | 7 | [uc05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) kap. 3 | 3 / 5 | střední | 10 |
| UC09 | Zaevidovat zájemce a domluvu | 8 | [uc09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) kap. 3 | 6 / 5 | složitý | 15 |
| UC10 | Podržet vozidlo pro zájemce | 8 | [uc10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) kap. 3 | 6 / 6 | složitý | 15 |
| UC12 | Vyřídit vypršelé podržení | 8 | [uc12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) kap. 3 | 7 / 5 | složitý | 15 |
| UC19 | Prodat vozidlo | 10 | [uc19/uc23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) kap. 3 | 5 / 7 | složitý | 15 |
| UC23 | Předat vozidlo | 8 | [uc19/uc23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) kap. 7 | 2 / 4 | složitý | 15 |
| UC29 | Rozhodnout o vypršelé rezervaci se zálohou | 6 | [uc12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), oddíl UC29 | 0 / 3 | střední | 10 |
| UC30 | Vypořádat zálohu | 6 | [uc12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), oddíl UC30 | 0 / 1 | střední | 10 |

UC05 je na hranici: 7 kroků je horní hrana střední kategorie a UC má 8 větví. Kdyby se počítaly i větve, byl by složitý (15 místo 10, tedy +5 bodů).

### 4.2 Případy užití bez specifikace — zařazení je **odhad**

U zbývajících 22 UC specifikace neexistuje, hlavní scénář není napsaný. **Počet kroků je odhad týmu**, ne doložený údaj. Odhad vychází z textu požadavků v [katalogu](../03-pozadavky/katalog-pozadavku.md) a z poznámek v [seznamu UC](../04-pripady-uziti/pripady-uziti.md).

| UC | Název | Odhad kroků | Z čeho odhad vychází | Kategorie | Váha |
| --- | --- | --- | --- | --- | --- |
| UC01 | Založit vozidlo | ~6 | Formulář s VIN, cenou, stavem a fotografiemi (F1, F2, F6); N9 žádá rychlé zakládání. | střední | 10 |
| UC02 | Zadat údaje komisního prodeje | ~3 | `extend` UC01, doplnění komitenta, minimální ceny a plné moci (F8). | jednoduchý | 5 |
| UC03 | Upravit vozidlo a přiložit doklady | ~5 | Úprava údajů, příloha dokladů, záznam změny (F1, F3, F29). | střední | 10 |
| UC04 | Zapsat náklad na vozidlo | ~3 | Jeden záznam s částkou a popisem (F4). | jednoduchý | 5 |
| UC06 | Vyhledat vozidlo | ~3 | Zadání kritéria, výsledek, otevření detailu (F5, N5). | jednoduchý | 5 |
| UC07 | Sjednat výkupní cenu | ~4 | Návrh ceny a předání ke schválení (F7). | střední | 10 |
| UC08 | Schválit výkupní cenu nebo cenu protiúčtu | ~4 | Zobrazení návrhu, rozhodnutí, záznam autora a času (F7, F9). | střední | 10 |
| UC11 | Naplánovat zkušební jízdu | ~6 | Termín, vozidlo, `include` UC20 (identifikace z dokladu), zápis do kalendáře (F14). | střední | 10 |
| UC13 | Potvrdit termín prohlídky | ~3 | Navazuje na UC15, potvrzení termínu (F17). | jednoduchý | 5 |
| UC14 | Prohlížet veřejnou nabídku | ~5 | Výpis, filtr, detail, označení rezervovaného vozidla (F15, F16, F18, N7). | střední | 10 |
| UC15 | Poslat dotaz nebo domluvit prohlídku | ~4 | Formulář zájemce a jeho doručení obchodníkovi (F17). | střední | 10 |
| UC16 | Evidovat inzerci vozidla | ~3 | Zápis, kde je vozidlo inzerováno (F19). Priorita S. | jednoduchý | 5 |
| UC17 | Přiřadit e-mail k zákazníkovi a vozidlu | ~5 | Načtení ze schránky, výběr, přiřazení (F20). Priorita S. | střední | 10 |
| UC18 | Zobrazit historii zákazníka | ~3 | Výpis domluv, prodejů a kontaktů (F21). | jednoduchý | 5 |
| UC20 | Identifikovat zákazníka z dokladu | ~4 | Opis údajů z dokladu a jejich ověření (F14, L2, L8). | střední | 10 |
| UC21 | Poskytnout slevu | ~4 | Zadání výše, kontrola oprávnění, záznam autora a času (F25). | střední | 10 |
| UC22 | Přijmout vozidlo na protiúčet | ~5 | Ocenění, schválení (UC08) a založení nového vozidla (F9). | střední | 10 |
| UC24 | Zaevidovat platbu | ~6 | Zápis platby, kontrola limitu hotovosti (L1) a předání do Pohody (F26). | střední | 10 |
| UC25 | Zobrazit upozornění | ~3 | Výpis upozornění a otevření dotčeného případu (F13, F27, F31, F35). | jednoduchý | 5 |
| UC26 | Zobrazit přehledy prodejů a marží | ~4 | Výběr období, výpočet, zobrazení (F28). Priorita S. | střední | 10 |
| UC27 | Zobrazit historii změn vozidla | ~3 | Výpis záznamů o změnách (F29). | jednoduchý | 5 |
| UC28 | Spravovat uživatele a role | ~6 | Založení účtu, přidělení role, zablokování (N6, OT1). **Nezvalidováno.** | střední | 10 |

### 4.3 Součet UUCW

| Kategorie | Doloženo specifikací | Odhadnuto | Počet celkem | Váha | Mezisoučet |
| --- | --- | --- | --- | --- | --- |
| Jednoduchý | 0 | 8 | 8 | 5 | 40 |
| Střední | 3 | 14 | 17 | 10 | 170 |
| Složitý | 5 | 0 | 5 | 15 | 75 |
| **UUCW** | **8** | **22** | **30** | | **285** |

**Z 285 bodů je 105 doložených a 180 odhadnutých.** Necelé dvě třetiny váhy stojí na odhadu, ne na spočítaných krocích. Je to nejslabší místo celého výpočtu.

### 4.4 UUCP

| Složka | Hodnota |
| --- | --- |
| UAW (kap. 3) | 22 |
| UUCW (kap. 4.3) | 285 |
| **UUCP = UAW + UUCW** | **307** |

## 5. TCF — technické faktory

Hodnota 0–5 (0 = netýká se, 5 = zásadní), váhy jsou dané metodou. Vzorec: **TCF = 0,60 + 0,01 × Σ(hodnota × váha)**.

| ID | Faktor | Váha | Hodnota | Součin | Odkud hodnota je |
| --- | --- | --- | --- | --- | --- |
| T1 | Distribuovaný systém | 2,0 | 2 | 4,0 | N1: webová aplikace v prohlížeči. Klient–server, zpracování se po uzlech nerozkládá. |
| T2 | Nároky na odezvu a výkon | 1,0 | 2 | 2,0 | N5 dává na celý úkon 5 minut (OT9: počet kliknutí se neurčuje), N4 jen 300 vozidel a 30 prodejů měsíčně, N8 deset uživatelů. Nároky jsou nízké. |
| T3 | Efektivita práce koncového uživatele | 1,0 | 4 | 4,0 | N5 (5 minut i s potvrzením zákazníkovi), N9 (rychlé zakládání vozidel), N1/2 (ovládání na šířce telefonu). Zákazník to zmiňuje opakovaně. |
| T4 | Složité vnitřní zpracování | 1,0 | 3 | 3,0 | F12 (nejvýše jeden platný závazek, souběh v UC10 E1), stavy vozidla (UC05 kap. 4), F30 a F35 (stav *k dořešení*, lhůta 30 dní). Pravidla jsou netriviální, ale ne výpočetně náročná. |
| T5 | Znovupoužitelnost kódu | 1,0 | 2 | 2,0 | **Zadání nic takového nežádá.** Hodnota je odhad týmu — nízká, protože jde o systém pro jednoho zákazníka. |
| T6 | Snadnost instalace | 0,5 | 1 | 0,5 | N1/1: „aplikace je použitelná v běžném prohlížeči bez instalace dalšího softwaru“. Instaluje se jen na server. |
| T7 | Snadnost používání | 0,5 | 4 | 2,0 | Zákazník dnes eviduje v tabulce, papírech a paměti prodejců (kap. 2 zadání). N1 žádá použitelnost na telefonu, N5 rychlost. |
| T8 | Přenositelnost | 2,0 | 3 | 6,0 | N1: počítač, tablet i telefon. Tablet může být podle OT10 až později, proto ne 4 ani 5. |
| T9 | Snadnost změn | 1,0 | 3 | 3,0 | Kapitola 8 zadání počítá s dvoufázovou dodávkou (první a kompletní verze) a změna [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) přišla ještě ve fázi analýzy. Výše hodnoty je odhad týmu, zadání ji nepožaduje přímo. |
| T10 | Souběžný přístup | 1,0 | 4 | 4,0 | N8: 10 zaměstnanců současně. A hlavně UC10 E1 — dva obchodníci zakládající podržení téhož vozidla. **Řízení souběhu je jádro celého zadání** („neslíbit stejné vozidlo dvakrát“). |
| T11 | Zvláštní bezpečnostní požadavky | 1,0 | 4 | 4,0 | N6 (vlastní účet, okamžité zablokování), N7 (nákupní ceny, náklady a marže nevidí role, které nemají), L2 a L3 (identifikace a archivace podle AML), L8 (minimalizace osobních údajů, GDPR). |
| T12 | Přímý přístup pro třetí strany | 1,0 | 3 | 3,0 | F26 (Pohoda), F20 (firemní e-mailová schránka), veřejná nabídka pro zájemce (F15, F16). |
| T13 | Zvláštní školicí funkce v systému | 1,0 | 1 | 1,0 | Zadání žádné školicí funkce nežádá. Zaškolení je podle kapitoly 8 samostatná aktivita v měsíci 12, mimo tento odhad. |
| | **Σ (TFactor)** | | | **38,5** | |

**TCF = 0,60 + 0,01 × 38,5 = 0,985**

Technické prostředí tedy odhad prakticky nemění (0,985 ≈ 1). Dává smysl: nároky na výkon jsou nízké (sráží dolů), ale souběh, bezpečnost a přenositelnost jsou vysoké (táhnou nahoru).

## 6. ECF — faktory prostředí

Vzorec: **ECF = 1,40 − 0,03 × Σ(hodnota × váha)**. Záporné váhy u E7 a E8 jsou součástí metody. Čím nepříznivější prostředí, tím vyšší ECF a tím vyšší odhad.

Tyto faktory popisují **tým, který by systém realizoval**. Takový tým neexistuje — zakázka není zadaná a dodavatel není vybraný. Nabízejí se dvě varianty, obě tým počítá:

| Varianta | Co popisuje | Kde je |
| --- | --- | --- |
| **Dodavatel** — hlavní | Běžný dodavatel podnikového informačního systému, který by zakázku dostal. | kap. 6.1 |
| Náš tým — kontrolní | Náš studentský tým, jediný, který na projektu skutečně pracuje. | kap. 6.2 a kap. 8 |

**Tým zvolil 7. 12. 2026 jako hlavní variantu dodavatele** (otázka U3 v kap. 10). Důvod: odhad má odpovědět na otázku „co by stálo tenhle systém postavit“, ne „co by stálo, kdybychom ho stavěli my“. Zákazník si dodavatele vybere a náš tým mezi kandidáty není. Varianta s naším týmem zůstává v dokumentu jako kontrola a je z ní vidět, jak velký kus odhadu na téhle volbě visí.

**Je to volba týmu, ne údaj ze zadání**, a je to zároveň nejslabší místo celého výpočtu: z osmi faktorů je **doložený jediný** (E6), zbývajících sedm jsou předpoklady o dodavateli, kterého nikdo nevybral.

### 6.1 Hlavní varianta — dodavatel

| ID | Faktor | Váha | Hodnota | Součin | Odkud hodnota je |
| --- | --- | --- | --- | --- | --- |
| E1 | Znalost použitého vývojového procesu | 1,5 | 4 | 6,0 | **Předpoklad týmu.** Dodavatel podnikových IS má zavedený vývojový proces. Doložit nelze, dodavatel není vybraný. |
| E2 | Zkušenost s danou aplikační doménou | 0,5 | 3 | 1,5 | **Předpoklad týmu.** Evidenční a prodejní agendy jsou běžné, autobazar jako doména běžný není. Proto 3, ne 4. |
| E3 | Zkušenost s objektovým přístupem | 1,0 | 4 | 4,0 | **Předpoklad týmu.** U dodavatele webových informačních systémů běžná praxe. |
| E4 | Schopnost vedoucího analytika | 0,5 | 4 | 2,0 | **Předpoklad týmu.** Profesionální analytik se zkušeností z více zakázek. |
| E5 | Motivace týmu | 1,0 | 4 | 4,0 | **Předpoklad týmu.** Placená zakázka. Ne 5 — nic nenasvědčuje, že by šlo o prestižní projekt. |
| E6 | Stabilita požadavků | 2,0 | 1 | 2,0 | **Jediný doložený faktor, a proti variantě s naším týmem se nemění** — nestabilita je na straně zákazníka, výběrem dodavatele nezmizí. V [katalogu](../03-pozadavky/katalog-pozadavku.md) je evidováno 26 otevřených otázek OT1–OT26, z nichž pět dosud nemá odpověď (OT14 a OT23–OT26); OT23 a OT24 jsou podle [analýzy dopadu](../06-zmeny/analyza-dopadu-cr-01.md) blokující. Změna [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) přišla v týdnu 11 a **zákazník o jejím zapracování dosud nerozhodl**. |
| E7 | Podíl lidí na částečný úvazek | −1,0 | 1 | −1,0 | **Předpoklad týmu.** Dodavatelský tým pracuje na zakázce na plný úvazek. |
| E8 | Obtížnost programovacího jazyka | −1,0 | 2 | −2,0 | **Předpoklad týmu.** Technologie **není zvolena** — N1 žádá jen webovou aplikaci. Předpokládáme běžný webový zásobník, se kterým dodavatel umí. |
| | **Σ (EFactor)** | | | **16,5** | |

**ECF = 1,40 − 0,03 × 16,5 = 0,905**

Prostředí odhad snižuje o 9,5 %. Příznivé faktory (zkušenost, plný úvazek) převažují nad jediným nepříznivým, kterým je nestabilita požadavků.

### 6.2 Kontrolní varianta — náš tým

Stejné faktory, hodnoty popisující náš studentský tým. Z osmi je doložený jeden (E6), dva částečně (E4 podle rolí v [README](../README.md), E7 podle pravidla nejvýše 2 rozpracovaných úkolů na člena) a pět je čistý odhad týmu.

| ID | Faktor | Váha | Hodnota | Součin | Proč tato hodnota |
| --- | --- | --- | --- | --- | --- |
| E1 | Znalost použitého vývojového procesu | 1,5 | 1 | 1,5 | Tým se metodu učí v tomto semestru, je to jeho první projekt tohoto druhu. |
| E2 | Zkušenost s danou aplikační doménou | 0,5 | 1 | 0,5 | Nikdo z týmu v autobazaru nepracoval. |
| E3 | Zkušenost s objektovým přístupem | 1,0 | 2 | 2,0 | Objektová analýza a UML jsou obsahem předmětu, tedy základní úroveň. |
| E4 | Schopnost vedoucího analytika | 0,5 | 3 | 1,5 | Role analytika a vedoucí týmu jsou přidělené jmenovitě; hodnota je odhad, nemáme s čím srovnávat. |
| E5 | Motivace týmu | 1,0 | 3 | 3,0 | Hodnocený semestrální projekt, tým pracuje průběžně. Nadprůměrnou motivaci si tvrdit nemůžeme. |
| E6 | Stabilita požadavků | 2,0 | 1 | 2,0 | Beze změny, viz kap. 6.1. |
| E7 | Podíl lidí na částečný úvazek | −1,0 | 5 | −5,0 | Nikdo nepracuje na plný úvazek. |
| E8 | Obtížnost programovacího jazyka | −1,0 | 3 | −3,0 | Technologie není zvolena, střední hodnota je zástupná. |
| | **Σ (EFactor)** | | | **2,5** | |

**ECF = 1,40 − 0,03 × 2,5 = 1,325**

Rozdíl mezi variantami je **0,905 proti 1,325**, tedy 46 % na výsledném odhadu. Dopad je v kapitole 8.

## 7. UCP a přepočet na člověkohodiny

### 7.1 Use Case Points

| Krok | Výpočet | Výsledek |
| --- | --- | --- |
| UUCP | 22 + 285 | 307 |
| × TCF | 307 × 0,985 | 302,4 |
| × ECF (dodavatel) | 302,4 × 0,905 | **273,7 UCP** |

### 7.2 Kolik hodin na jeden UCP

Metoda nabízí dvě vodítka:

- **Karner (původní):** 20 hodin na UCP.
- **Schneider a Winters:** spočítá se, kolik faktorů E1–E6 má hodnotu pod 3 a kolik faktorů E7–E8 má hodnotu nad 3. Součet do 2 → 20 h/UCP, 3–4 → 28 h/UCP, 5 a více → projekt je rizikový, 36 h/UCP a doporučení přeplánovat.

Při hodnotách dodavatele z kapitoly 6.1 je pod 3 jediný faktor — **E6 (1)**, nestabilita požadavků. Nad 3 není žádný. **Součet 1**, tedy pásmo **20 h/UCP**.

**Obě vodítka dávají stejné číslo, 20 h/UCP.** Tím volba normativu přestává být sporná; u varianty s naším týmem jí sporná byla (viz kap. 8). Pásmo 28 h/UCP uvádíme v kapitole 7.3 jen jako rezervu pro případ, že se potvrdí horší hodnoty E1–E5, než předpokládáme.

**Sazbu ani normativ zákazník neuvedl**, 20 h/UCP je hodnota z metody, ne ze zadání.

### 7.3 Výsledek

Člověkoden = 8 hodin, člověkoměsíc = 20 člověkodnů.

| Varianta | h/UCP | Hodiny | Člověkodny | Člověkoměsíce |
| --- | --- | --- | --- | --- |
| **Hlavní — dodavatel, obě vodítka** | 20 | **5 473** | **684** | **34** |
| Rezerva, kdyby zkušenost dodavatele byla nižší | 28 | 7 663 | 958 | 48 |

### 7.4 Kontrola zdravým rozumem

Zadání v kapitole 8 slibuje náhledovou verzi do 6 měsíců a kompletní systém do 12 měsíců. Při 250 pracovních dnech v roce odpovídá **684 člověkodnů zhruba tříčlennému týmu pracujícímu rok**, případně čtyřčlennému s rezervou. To je pro systém tohoto rozsahu věrohodné a s harmonogramem zadání to sedí.

### 7.5 Ilustrativní převod na cenu

**Sazbu zákazník neuvedl** — ani rozpočet, ani hodinovou sazbu (otázka **U1**, kap. 10). Čísla níže proto nejsou cena ani nabídka. Je to ukázka, co by z odhadu vyšlo při sazbě, kterou si tým **zvolil jako předpoklad**, aby bylo vidět řádovou velikost.

**Předpoklad týmu:** 1 500 Kč za člověkohodinu bez DPH, rozpětí 1 200 až 1 800 Kč. Rozpětí je tu schválně — ukazuje, že volba sazby mění výsledek o miliony, a dokud ji zákazník neurčí, je každé jednotlivé číslo falešně přesné.

| Varianta | Hodiny | 1 200 Kč/h | **1 500 Kč/h** | 1 800 Kč/h |
| --- | --- | --- | --- | --- |
| **Hlavní — dodavatel, 20 h/UCP** | 5 473 | 6 568 tis. Kč | **8 210 tis. Kč** | 9 851 tis. Kč |
| Rezerva, 28 h/UCP | 7 663 | 9 196 tis. Kč | 11 495 tis. Kč | 13 793 tis. Kč |
| Kontrolní varianta — náš tým (kap. 6.2) | 8 013 | 9 616 tis. Kč | 12 020 tis. Kč | 14 423 tis. Kč |
| Samotná změna CR-01 (kap. 9.1) | 357 | 428 tis. Kč | 536 tis. Kč | 643 tis. Kč |

Při hlavní variantě a 1 500 Kč/h vychází **zhruba 30 000 Kč na jeden Use Case Point**. To je jen jiné vyjádření téhož čísla, ale dá se s ním rychle počítat: každý nově přidaný střední případ užití (10 bodů UUCW) stojí po přepočtu přes TCF a ECF kolem **270 tis. Kč**.

**Co z toho plyne pro zadání:** rozsah priority S (F19, F20, F28) je podle otázky U4 asi 8 % odhadu, tedy při této sazbě kolem **650 tis. Kč**. Je to první místo, kde by se při napjatém rozpočtu škrtalo — a zároveň otázka, kterou zákazník ještě nezodpověděl.

## 8. Co by s odhadem udělalo, kdyby se vstupy ukázaly jinak

Řazeno podle velikosti dopadu. Všechna porovnání jsou proti hlavní variantě **273,7 UCP / 684 člověkodnů**.

| Nejistý vstup | Kdyby se ukázalo jinak | Dopad na odhad |
| --- | --- | --- |
| **180 z 285 bodů UUCW je odhadnutých** (kap. 4.2) | Kdyby se po napsání specifikací ukázalo, že průměrný nespecifikovaný UC je o kategorii složitější, přibude 22 × 5 = 110 bodů. | UUCP 417 → UCP **371,7**, tedy **+36 %**. Opačným směrem (o kategorii jednodušší) by to bylo −110 bodů, UCP **175,6**. Po volbě dodavatelského ECF je to **největší jediná nejistota dokumentu**. |
| **ECF popisuje dodavatele, kterého nikdo nevybral** (kap. 6) | Kdyby systém stavěl tým srovnatelný s naším (kap. 6.2), ECF = 1,325. | UCP vzroste na **400,7**, tedy **8 013 hodin ≈ 1 002 člověkodnů** a **+46 %**. A pravidlo Schneidera a Winterse by u takového týmu dalo pásmo 36 h/UCP a doporučení přeplánovat — při důsledném uplatnění **14 424 hodin ≈ 1 803 člověkodnů**, tedy 2,6násobek hlavní varianty. Sedm z osmi hodnot ECF je předpoklad, takže tohle rozpětí je reálné riziko, ne řečnické cvičení. |
| **OT23 — kdo provede propadnutí zálohy** | Varianta A (systém po 30 dnech propadnutí provede sám): přibývá časem řízený proces. Jako aktér se podle [akteri.md](../04-pripady-uziti/akteri.md) *Čas* nezavádí, takže by se zvedly nejvýš technické faktory T4 a T10 o stupeň. Varianta B (propadnutí zaznamená seniorní obchodník): je to krok 3 v UC30, který už je započítaný. | Rozdíl mezi variantami je **zhruba 2 % UCP** (5,5 UCP, tedy ~110 hodin). **UCP tenhle rozdíl v podstatě nevidí** — a to je samo o sobě nález, protože [analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md) na témž bodě drží rozpětí 2 dnů. Viz kapitola 9. |
| **OT24 — právní opora propadnutí zálohy** | Kdyby propadnutí vyžadovalo doložený souhlas zájemce (L9), přibude krok do UC10 (co zájemce při sjednání zálohy odsouhlasí) a doklad k tisku. | Zvedne UC10 už tak složitý a přidá spíš práci na dokumentech než nový UC. V UCP **beze změny kategorie**, odhad se nezmění. Další místo, kde je metoda hrubší než skutečnost. |
| **OT1 — role účetní a pracovník přípravy** | Kdyby se zákazník rozhodl, že tyto role do systému nevstupují, ubydou dva složití aktéři a UC28 by se zjednodušil. | UAW 22 → 16, UUCW −5. UCP klesne na **263,9**, tedy **−3,6 %**. |
| **Pravidlo počítání kroků** (kap. 4) | Kdyby se do transakcí počítaly i alternativní a chybové scénáře, UC05 by byl složitý místo středního a zřejmě i několik odhadnutých UC. | Jen u UC05 je to +5 bodů → UCP +4,5. Při přepočtu všech UC by to byl posun v řádu desítek procent nahoru. |
| **OT6 — způsob napojení na Pohodu** | Kdyby šlo o publikované rozhraní, aktér je jednoduchý (1) místo středního (2). | UAW 22 → 21. UCP klesne o 0,9, tedy **pod 0,5 %**. Zanedbatelné. |

## 9. Srovnání s odhadem pracnosti změny CR-01

[Analýza dopadu CR-01](../06-zmeny/analyza-dopadu-cr-01.md) odhaduje pracnost **samotné změny** na **17–28 člověkodnů**. Vznikla jinou cestou: shora dolů po oblastech práce (datový model, vyhodnocení vypršení, upozornění, rozhodnutí, vypořádání, lhůta, testy).

Celý UCP odhad se s ním porovnat nedá — ten je na celý systém. Porovnat jde **dílčí UCP za UC29 a UC30**, které změna přidala.

### 9.1 Dílčí výpočet

Noví aktéři nepřibývají: UC29 i UC30 spouští seniorní obchodník, případně majitel, a oba už v UAW jsou. Přírůstek je tedy jen v UUCW.

| Složka | Hodnota | Zdroj |
| --- | --- | --- |
| UC29 Rozhodnout o vypršelé rezervaci se zálohou | 10 | kap. 4.1, 6 kroků = střední |
| UC30 Vypořádat zálohu | 10 | kap. 4.1, 6 kroků = střední |
| ΔUAW | 0 | Žádný nový aktér (kap. 3) |
| **ΔUUCP** | **20** | |
| × TCF 0,985 | 19,7 | |
| × ECF 0,905 | **17,8 UCP** | |
| × 20 h/UCP | **357 hodin** | |
| **Přepočet na člověkodny (8 h)** | **45 člověkodnů** | |

V kontrolní variantě s naším týmem (ECF 1,325) vyjde 26,1 UCP = 522 hodin = **65 člověkodnů**.

### 9.2 Rozchod

| Zdroj odhadu | Pracnost CR-01 |
| --- | --- |
| [Analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md) kap. 4, po oblastech práce | **17–28 člověkodnů** |
| **UCP za UC29 + UC30, hlavní varianta (dodavatel)** | **45 člověkodnů** |
| UCP za UC29 + UC30, kontrolní varianta (náš tým) | 65 člověkodnů |

**Hlavní varianta dává 1,6 až 2,6násobek** odhadu po oblastech, podle toho, se kterou krajní hodnotou se porovnává. V absolutních číslech je rozdíl **17 až 28 člověkodnů**. Kontrolní varianta rozchod zvětšuje na 2,3 až 3,8násobek.

Volba dodavatelského ECF rozchod zmenšila, ale **neodstranila** — i při nejpříznivějších předpokladech o dodavateli vychází UCP výš.

### 9.3 Proč si myslíme, že to tak je

Pět důvodů, seřazených podle váhy. První čtyři vysvětlují, proč UCP dává víc; pátý jde proti nim.

1. **Váha UC v metodě není cena té jedné obrazovky.** Je to *průměrný podíl* případu užití na celém projektu — včetně analýzy, návrhu, integrace, testů a režie. Když se do existujícího systému přidá jeden UC, většinu té režie už nese to, co je hotové. UCP neumí rozlišit „první UC v projektu“ a „třicátý první“.

2. **UCP nevidí, co se dá znovu použít.** UC29 a UC30 stojí na věcech, které v systému už budou: dělená oprávnění rolí (F7, F9, F25 — schvalování cen a slev seniorním obchodníkem), zobrazování upozornění (UC25, F27) a záznam autora a času u každé změny (F29). Odhad po oblastech s tím počítá, UCP ne.

3. **Odhad v analýze dopadu je přírůstkový, dílčí UCP není.** Analýza dopadu počítá, co se v již navrženém řešení *změní*. Dílčí UCP implicitně počítá cenu dvou případů užití postavených od nuly včetně jejich podílu na infrastruktuře.

4. **Oba dílčí UC jsou zařazené jako střední (10), ač mají jen 6 kroků.** Při 4–7 krocích je to korektní, ale jsou spíš u spodní hranice kategorie. Metoda nemá jemnější dělení.

5. **Proti tomu: dílčí UCP naopak rozsah CR-01 podceňuje.** Změna není jen UC29 a UC30. Mění i UC12 (F30, F31, F34, F35), UC05, UC10, UC24 a UC25, přidává dvě třídy do modelu a slučuje třídu Podržení do Rezervace — viz kapitola 3 analýzy dopadu. Kdyby se UC12 započítal jako nový složitý UC (vlastní specifikaci dostal až kvůli CR-01), byla by Δ 35 bodů → 31,2 UCP → **78 člověkodnů**, tedy rozchod ještě větší. **Dvě chyby jdou tedy proti sobě:** váha za UC je nadhodnocená, ale záběr změny podhodnocený.

Pátý důvod z verze 0.1 — že se ECF aplikuje na změnu celý včetně nepříznivých faktorů — po přechodu na dodavatelské ECF odpadl. Dodavatelské ECF 0,905 dílčí odhad naopak snižuje, a rozchod přesto zůstává.

### 9.4 Co z rozchodu plyne pro obhajobu

- **Odhad po oblastech práce bereme pro CR-01 jako platný**, protože zná konkrétní dotčené artefakty a ví, co už je hotové. UCP bereme jako **kontrolu řádu u celého systému**, ne jako nástroj na ocenění jedné změny.
- Rozchod není chyba v jednom ani druhém odhadu. Je to vlastnost metod: **UCP odhaduje projekt na zelené louce, odhad po oblastech odhaduje přírůstek k rozpracovanému řešení.** Použít UCP na přírůstek znamená zaplatit režii, která už je zaplacená.
- **Volba ECF rozchod nevysvětluje.** Přechod na příznivější dodavatelské hodnoty ho zmenšil z 2,3–3,8násobku na 1,6–2,6násobek, ale nezrušil. Zbytek jde na vrub tomu, jak metoda rozpočítává režii.
- Kdyby zákazník CR-01 **zařadil až do kompletní verze** (měsíce 7–11, jedna z možností v kap. 4 analýzy dopadu), byly by si odhady blíž — protože v tu chvíli by šlo o práci navíc nad hotovou první verzí, jen s tím, že by se přepisovala už napsaná logika vypršení.
- Nejvíc nás překvapilo, že **UCP nerozliší OT23** (kapitola 8). Odhad po oblastech na tom bodě drží rozpětí 2 dnů u F35, UCP se o to změní o zhruba 2 %. Pro obhajobu je to konkrétní ukázka, kde je metoda hrubší než ruční rozbor.

## 10. Otevřené otázky k tomuto odhadu

| ID | Otázka | Stav | Dopad |
| --- | --- | --- | --- |
| U1 | Jakou sazbu za člověkohodinu má tým použít, aby z odhadu vznikla cena? Zákazník neuvedl ani rozpočet, ani sazbu. Kap. 7.5 počítá s **předpokladem týmu 1 500 Kč/h** a rozpětím 1 200–1 800 Kč, aby byla vidět řádová velikost; dokud zákazník sazbu neurčí, zůstává otázka otevřená. | otevřeno | Kap. 7.5, celý převod na cenu |
| U2 | Počítat do transakcí jen hlavní scénář, nebo i alternativní a chybové scénáře? Tým zvolil první variantu; metoda jednoznačná není. | otevřeno | Kap. 4, UC05 a UC12 |
| U3 | ~~Má se ECF počítat podle našeho týmu, nebo podle hypotetického dodavatele?~~ | **rozhodnuto 7. 12. 2026** — hlavní variantou je **dodavatel** (ECF 0,905). Varianta s naším týmem zůstává jako kontrola v kap. 6.2 a 8. Je to rozhodnutí týmu, ne údaj ze zadání. | Kap. 6, 7, 8, 9 |
| U4 | Platí odhad i pro požadavky priority S (F19, F20, F28)? Dokument je započítává, protože jsou v seznamu UC. Kdyby se podle kap. 8 zadání vypustily kvůli rozpočtu, ubude UC16, UC17 a UC26 = 25 bodů → UCP **251,4**, tedy −8 %. | otevřeno | Kap. 4, rozsah první verze |
| U5 | Odpovídají předpoklady o dodavateli (E1–E5, E7, E8) tomu, koho by zákazník vybral? Sedm z osmi hodnot ECF je nedoložených. | otevřeno | Kap. 6.1, rozpětí 684–1 002 člověkodnů |

## 11. Vazby na ostatní artefakty

- **Vstupy:** [akteri.md](../04-pripady-uziti/akteri.md), [pripady-uziti.md](../04-pripady-uziti/pripady-uziti.md), specifikace [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md), [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md), [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) a [UC19/UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md), [katalog požadavků](../03-pozadavky/katalog-pozadavku.md) kap. 3 a 6, [zadání v1.0](../02-zadani/zadani-v1.0.md) kap. 8 a 9.
- **Srovnávaný odhad:** [analýza dopadu CR-01](../06-zmeny/analyza-dopadu-cr-01.md) kap. 4.
- **Pojmy:** [slovník pojmů](../03-pozadavky/slovnik-pojmu.md).
- **Rizika:** [registr rizik](registr-rizik.md). Nestabilita požadavků (E6) a nezodpovězené OT23 a OT24 jsou v registru vedeny.
