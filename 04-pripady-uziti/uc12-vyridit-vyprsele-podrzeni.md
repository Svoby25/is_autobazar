# UC12 Vyřídit vypršelé podržení

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.3 | 7. 12. 2026 | Jan Svoboda | Sladěno s opravami S1 a S2 z [#22](https://github.com/Svoby25/is_autobazar/pull/65): nové podržení pro dalšího zájemce prochází celým UC10 (F13/3) a zánik závazku mění stav vozidla hned v kroku 3, ne až u prázdného pořadí. Dosavadní text si v tomto bodě odporoval s krokem 7. |
| 0.2 | 26. 11. 2026 | Jan Svoboda | Zapracovány [odpovědi zákazníka k CR-01](../06-zmeny/odpovedi-zakaznika-k-cr-01.md): lhůta 30 dní s týdenní připomínkou a propadnutím (nová alternativa A12.7, F35), tři způsoby vypořádání a role u nich (UC30), potvrzený předpoklad P12.2 a dořešená terminologie — podržení je rezervace bez zaplacené zálohy. Šest otázek z kapitoly 8 je zodpovězeno, přibyly čtyři nové (OT23–OT26). |
| 0.1 | 26. 11. 2026 | Jan Svoboda | První verze specifikace. Vznikla kvůli změně zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), která vypršení rezervace dělí na dvě větve podle zaplacené zálohy; do té doby stačil UC12 jako návaznost UC10. Obsahuje i návazné UC29 a UC30, které CR-01 nově vyžaduje. Scénáře odvozeny z F12, F13, F27, F29 a z nových F30–F34; každý krok ověřen proti konkrétní větě dopisu zákazníka nebo proti požadavku. Připraveno s pomocí AI; co se ověřit nedalo, je vedeno jako předpoklad nebo otevřená otázka v kapitole 8. **Zákazník o zapracování CR-01 zatím nerozhodl.** |

Tento UC je **těžiště změny CR-01**. Jeho jádrem je jediná otázka: *co se stane, když uplyne sjednaná doba, na kterou bylo vozidlo podrženo?* Zákazník na ni nově odpovídá dvojí odpovědí podle toho, zda u rezervace leží zaplacená a dosud nevypořádaná záloha.

## 1. Identifikace

| Položka | Hodnota |
| --- | --- |
| **ID a název** | UC12 Vyřídit vypršelé podržení |
| **Primární aktér** | Obchodník |
| **Další zúčastnění** | Seniorní obchodník nebo majitel (rozhoduje podle UC29), seniorní obchodník u vypořádání zálohy; vrácení zálohy smí provést jen majitel (UC30, CR-01/1, CR-01/2) |
| **Spouštěč** | Uplynula sjednaná doba platnosti podržení (rezervace) u vozidla. |
| **Vstupní podmínka** | Uživatel je přihlášen (N6). Vozidlo je ve stavu *Rezervováno* a má rezervaci, jejíž sjednaná doba platnosti uplynula (F11). |
| **Výstupní podmínka — úspěch, bez zálohy** | Rezervace je ukončená, vozidlo už není rezervované a bylo nabídnuto dalšímu zájemci v pořadí, pokud nějaký čeká (F13). |
| **Výstupní podmínka — úspěch, se zálohou** | Rezervace je ve stavu *k dořešení*, vozidlo zůstává ve stavu *Rezervováno*, obchodník je upozorněn a případ je vidět v přehledu k dořešení, dokud o něm nerozhodne majitel nebo seniorní obchodník (F30, F31). |
| **Výstupní podmínka — neúspěch** | Rezervace se nemění, vozidlo zůstává v dosavadním stavu a uživatel vidí aktuální stav. |

## 2. Pokryté požadavky

| Požadavek | Jak se v UC projevuje |
| --- | --- |
| F12 | Vozidlo má i po vypršení nejvýše jeden závazek; rezervace *k dořešení* brání vzniku jiné. |
| F13 | Dosavadní postup u rezervace **bez** zaplacené nevypořádané zálohy: upozornění a nabídnutí dalšímu zájemci. |
| F27 | Upozornění na končící a vypršelé rezervace. |
| F29 | Rozhodnutí i vypořádání se zaznamenávají s autorem a časem. |
| F30 | Rezervace se zálohou se automaticky neukončí a vozidlo se neuvolní. |
| F31 | Upozornění obchodníka a vedení případu v přehledu k dořešení. |
| F32 | Rozhodnutí o prodloužení nebo zrušení přísluší majiteli nebo seniornímu obchodníkovi. |
| F33 | Zrušení zálohu nevrací; vypořádání je samostatný úkon. |
| F34 | Rozpoznání zálohy podle jejího stavu a vazby na rezervaci. |
| F35 | Týdenní připomínka, lhůta 30 dní a propadnutí zálohy s uvolněním vozidla. |

## 3. Hlavní scénář — vypršení rezervace bez zaplacené zálohy

Jde o dosavadní postup podle F13, který zákazník v CR-01 výslovně ponechává: „U rezervací bez zaplacené zálohy necháme dosavadní postup.“ Právě takové rezervaci zákazník říká **podržení** — „jen na slovo bez zálohy“ (CR-01/8).

1. Uplyne sjednaná doba platnosti rezervace u vozidla.
2. Systém zjistí, že k rezervaci **není** zaevidována zaplacená a dosud nevypořádaná záloha (F34).
3. Systém ukončí platnost rezervace a převede vozidlo do stavu *Připraveno k prodeji* — vozidlo přestává být rezervované ([UC05](uc05-zmenit-stav-vozidla.md), F13/2). Nový závazek stav vrátí zpět, ale až průchodem UC10.
4. Systém upozorní obchodníka, který rezervaci sjednal (F13/1).
5. Systém zjistí, zda u vozidla čeká další zájemce v pořadí.
6. Čeká-li, systém vozidlo nabídne dalšímu zájemci v pořadí. **Nová rezervace nevzniká automaticky** — nové podržení prochází znovu [UC10](uc10-podrzet-vozidlo.md) (F13/3).
7. Nečeká-li nikdo, vozidlo zůstává ve stavu *Připraveno k prodeji* podle kroku 3 a je dál ve veřejné nabídce.
8. Systém zobrazí aktuální stav vozidla a pořadí zájemců.

Kontakt na dalšího zájemce řeší přiřazený obchodník; podle odpovědi na OT13 může v minimální verzi probíhat mimo systém.

## 4. Alternativní scénáře

**A12.1 — Vypršelá rezervace se zaplacenou nevypořádanou zálohou.** Toto je nový průběh podle [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md). V kroku 2 systém zjistí, že k rezervaci je zaevidovaná zaplacená a dosud nevypořádaná záloha. Scénář se větví a pokračuje takto:

1. Systém rezervaci **neukončí**. Rezervace přejde do stavu *k dořešení* (F30/1).
2. Vozidlo zůstává ve stavu *Rezervováno*. Systém ho nenabídne dalšímu zájemci v pořadí ani ho neoznačí jako dostupné (F30/2). Pořadí zájemců zůstává zachované.
3. Systém upozorní obchodníka, který rezervaci sjednal (F31/1).
4. Systém vede případ v přehledu případů k dořešení, a to včetně vozidla, zájemce, data uplynutí platnosti a částky nevypořádané zálohy (F31/2, F31/3).
5. Systém případ **připomíná jednou týdně** a u každého ukazuje, kolik dní z třicetidenní lhůty zbývá (F35/1, F35/2).
6. Případ zůstává v přehledu, dokud o něm majitel nebo seniorní obchodník nerozhodne podle [UC29](#uc29-rozhodnout-o-vypršelé-rezervaci-se-zálohou), nejdéle však 30 dní od uplynutí platnosti.
7. Podle rozhodnutí pokračuje scénář alternativou A12.2 (prodloužení), nebo A12.3 (zrušení). Pokud nikdo nerozhodne, pokračuje scénář alternativou A12.7.

Po celou dobu platí F12: rezervace ve stavu *k dořešení* brání vzniku jiné rezervace téhož vozidla stejně jako platná rezervace (F30/3, P12.1).

**A12.2 — Rozhodnuto o prodloužení.** Majitel nebo seniorní obchodník v UC29 zvolí prodloužení a zadá novou sjednanou dobu platnosti. Systém ověří, že zadaná platnost končí v budoucnosti (stejná kontrola jako v [UC10](uc10-podrzet-vozidlo.md) E3), uloží novou platnost a rezervaci vrátí do stavu *platná* (F32/4). Vozidlo zůstává ve stavu *Rezervováno*. Záloha zůstává beze změny. Případ mizí z přehledu k dořešení.

**A12.3 — Rozhodnuto o zrušení.** Majitel nebo seniorní obchodník v UC29 zvolí zrušení. Systém rezervaci ukončí a zaznamená rozhodnutí s druhem, autorem a časem (F32/3). **Záloha se nevrací ani nemění; její stav zůstává *nevypořádaná*** (F33/1) a údaje o původní úhradě zůstávají beze změny (F33/2). Vozidlo se uvolní a scénář pokračuje krokem 5 hlavního scénáře, tedy nabídnutím dalšímu zájemci v pořadí (P12.2, potvrzeno odpovědí CR-01/5). Vypořádání zálohy probíhá samostatně podle [UC30](#uc30-vypořádat-zálohu).

**A12.4 — Pořadí zájemců je prázdné.** V kroku 5 hlavního scénáře u vozidla nečeká žádný další zájemce. Vozidlo je už uvolněné podle kroku 3 a zůstává ve stavu *Připraveno k prodeji* (krok 7). Je-li u vozidla nevypořádaná záloha po zrušené rezervaci, zůstává vedená u zálohy, nikoli u vozidla — uvolnění vozidla ji neruší.

**A12.5 — Další zájemce nabídku odmítne.** Zájemce, kterému bylo vozidlo nabídnuto, o ně už nemá zájem. Obchodník ho z pořadí odebere a postup opakuje pro dalšího v pořadí, nebo vozidlo uvolní podle A12.4. Nová rezervace nevzniká automaticky.

**A12.6 — Prodloužení dohodnuté ještě před uplynutím doby.** Obchodník se se zájemcem domluví na delší platnosti dříve, než doba uplyne. Jde o změnu platnosti podle [UC10](uc10-podrzet-vozidlo.md) A3, ne o tento UC. Tento UC se nespustí, protože rezervace nevyprší. Zda smí takto prodloužit i obchodník u rezervace se zálohou, zadání neurčuje (Q12.4).

**A12.7 — Marné uplynutí třicetidenní lhůty.** O případu k dořešení nikdo nerozhodl do 30 dní od uplynutí platnosti rezervace. **Záloha propadá** a vozidlo se uvolní do prodeje (F35/3). Rezervace se ukončí a dál se postupuje podle kroku 5 hlavního scénáře, tedy nabídnutím dalšímu zájemci v pořadí. Zákazník lhůtu i následek potvrdil: „30 dní maximálně – poté propadnutí a uvolnění auta do prodeje“ (CR-01/3).

Dvě věci tato alternativa **neurčuje**, protože je zákazník neřekl:

- **Kdo propadnutí provede.** Odpověď zní jako automatický úkon systému, ale [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) výslovně žádá, aby vypořádání provedla oprávněná osoba samostatně. Je to jediné místo, kde si odpověď a text změny odporují (Q12.1, OT23). Dokud se nevyjasní, popisuje scénář jen **výsledný stav**, ne akci.
- **Na čem propadnutí stojí právně.** Záloha je obecně vratná, pokud se strany nedohodnou jinak. Zda má zájemce lhůtu a propadnutí předem odsouhlasené, zákazník neřekl (Q12.2, OT24, L9). Není to právní posouzení, jen upozornění.

## 5. Chybové scénáře

**E12.1 — Rezervace mezitím vypršet přestala.** V kroku 2 systém zjistí, že rezervace byla mezitím prodloužena nebo zrušena a už není vypršelá. Systém nic nemění a zobrazí aktuální stav rezervace a vozidla.

**E12.2 — Rozhodnutí se pokusí učinit uživatel bez oprávnění.** Obchodník bez role majitele nebo seniorního obchodníka otevře případ z přehledu k dořešení. Systém mu možnost prodloužení ani zrušení nenabídne (F32/2). Případ vidí, aby věděl, že vozidlo je zablokované, ale rozhodnout o něm nemůže.

**E12.3 — Pokus vypořádat zálohu spolu se zrušením rezervace.** V alternativě A12.3 uživatel očekává, že se zrušením rezervace systém zálohu rovnou vrátí nebo odepíše. Systém to **neprovede**: vypořádání zálohy je samostatný úkon podle UC30 (F33/3). Zákazník to v CR-01 žádá výslovně: „Nechci automatické vracení peněz ani ztrátu původních údajů o úhradě.“

**E12.4 — Záloha je zaevidovaná, ale není zaplacená.** V kroku 2 je u rezervace zaevidovaná domluva typu *záloha*, ke které ale není zálohová faktura s potvrzením o přijetí platby. Taková záloha se za zaplacenou nepovažuje (F34/4, CR-01/4), takže se případ řídí hlavním scénářem podle F13. Systém to uživateli u případu ukáže, aby bylo zřejmé, proč se vozidlo uvolnilo navzdory zapsané domluvě o záloze.

**E12.5 — Souběžná změna rezervace.** Při ukládání rozhodnutí systém zjistí, že rezervaci mezitím změnil jiný uživatel. Rozhodnutí neuloží, zobrazí aktuální stav a vyzve k zopakování. Tím se chrání pravidlo F12 o jediném závazku, stejně jako v [UC05](uc05-zmenit-stav-vozidla.md) E4.

## UC29 Rozhodnout o vypršelé rezervaci se zálohou

Nový případ užití ze změny CR-01. Existuje proto, že zákazník rozhodnutí vědomě odebírá obchodníkovi: „O prodloužení nebo zrušení takové rezervace má rozhodnout majitel nebo seniorní obchodník.“

| Položka | Hodnota |
| --- | --- |
| **ID a název** | UC29 Rozhodnout o vypršelé rezervaci se zálohou |
| **Primární aktér** | Seniorní obchodník; majitel děděním rolí |
| **Vztah** | `extend` UC12, podmínka: rezervace má zaplacenou nevypořádanou zálohu |
| **Spouštěč** | V přehledu případů k dořešení je rezervace ve stavu *k dořešení*. |
| **Vstupní podmínka** | Uživatel je přihlášen a má roli majitele nebo seniorního obchodníka (F32/1). Rezervace je ve stavu *k dořešení*. |
| **Výstupní podmínka — úspěch** | Rezervace je buď prodloužená s novou dobou platnosti a ve stavu *platná*, nebo zrušená. Rozhodnutí je zaznamenáno s druhem, autorem a časem. |
| **Výstupní podmínka — neúspěch** | Rezervace zůstává ve stavu *k dořešení* a případ je dál v přehledu. |

**Hlavní scénář**

1. Majitel nebo seniorní obchodník otevře případ z přehledu k dořešení.
2. Systém zobrazí vozidlo, zájemce, datum uplynutí platnosti, částku a stav zálohy a pořadí dalších zájemců.
3. Uživatel zvolí prodloužení, nebo zrušení.
4. Při prodloužení zadá novou sjednanou dobu platnosti; systém ověří, že končí v budoucnosti.
5. Systém rozhodnutí uloží a zaznamená jeho druh, autora a čas (F32/3, F29).
6. Systém promítne výsledek podle A12.2, nebo A12.3, a případ odebere z přehledu k dořešení.

**Chybové scénáře**

- *E29.1 — Nedostatečné oprávnění.* Shodné s E12.2: uživatel bez role rozhodnutí neprovede.
- *E29.2 — Nová platnost v minulosti.* Systém prodloužení neuloží a rezervace zůstane ve stavu *k dořešení*.
- *E29.3 — O případu už bylo rozhodnuto.* Rezervace už není ve stavu *k dořešení*. Systém rozhodnutí neuloží a zobrazí, kdo a kdy rozhodl.

## UC30 Vypořádat zálohu

Nový případ užití ze změny CR-01: „Pokud se rezervace zruší, vypořádání zálohy musí proběhnout samostatně oprávněnou osobou.“

| Položka | Hodnota |
| --- | --- |
| **ID a název** | UC30 Vypořádat zálohu |
| **Primární aktér** | Seniorní obchodník (CR-01/1). **Vrácení zálohy zájemci smí provést jen majitel** (CR-01/2); zda ho provede sám, nebo jen schválí, zákazník neřekl (Q12.5, OT26). |
| **Spouštěč** | U zálohy je potřeba rozhodnout o jejím vypořádání — typicky po zrušení rezervace podle A12.3, nebo po marném uplynutí lhůty podle A12.7. |
| **Vstupní podmínka** | Uživatel je přihlášen. Záloha je ve stavu *zaplacená, nevypořádaná*. |
| **Výstupní podmínka — úspěch** | Záloha je ve stavu *vypořádaná*. U vypořádání je vidět, kdo ho provedl, kdy a jakým způsobem. Původní údaje o úhradě jsou beze změny. |
| **Výstupní podmínka — neúspěch** | Záloha zůstává nevypořádaná a je dál vidět jako otevřený případ. |

**Hlavní scénář**

1. Oprávněná osoba otevře nevypořádanou zálohu.
2. Systém zobrazí částku, datum a způsob úhrady, zájemce, vozidlo a rezervaci, ke které záloha patří (F34/2).
3. Seniorní obchodník zvolí způsob vypořádání: **započtení do kupní ceny**, **vrácení zájemci**, nebo **propadnutí** (F33/5).
4. Je-li zvoleno vrácení, systém úkon umožní jen majiteli; seniornímu obchodníkovi nabídne pouze započtení a propadnutí (F33/6).
5. Systém uloží vypořádání s autorem, časem a způsobem a změní stav zálohy na *vypořádaná* (F33/4).
6. Údaje o původní úhradě zůstávají beze změny (F33/2).

**Co tento UC neurčuje**

- **Zda se u vypořádání eviduje důvod.** Na tuto část otázky zákazník neodpověděl (Q12.3, OT25).
- **Zda majitel vrácení sám provede, nebo ho jen schválí.** Q12.5, OT26.
- **Zda se vypořádání předává do účetního systému.** Napojení řeší F26 a UC24; rozsah předávaných údajů u vypořádání zálohy není určen. U zálohové faktury podle F34 je vazba na Pohodu pravděpodobná.
- **Samotný pohyb peněz.** Systém eviduje, nevyplácí. To odpovídá hranici systému podle kap. 7 zadání (online platby jsou mimo rozsah).

**Chybový scénář E30.1 — vrácení bez oprávnění.** Seniorní obchodník zvolí vrácení zálohy zájemci. Systém úkon neprovede a odkáže na majitele (F33/6).

## 6. Co tento UC vědomě neřeší

- **Vznik podržení a rezervace.** Řeší [UC10](uc10-podrzet-vozidlo.md), a to i v případě, že se vozidlo po vypršení nabídne dalšímu zájemci — nová rezervace vzniká znovu přes UC10.
- **Evidenci přijetí zálohy.** Řeší UC24 (F24). Tento UC pracuje se zálohou, která už je zaevidovaná.
- **Změnu stavu vozidla.** Vlastní přechod provádí [UC05](uc05-zmenit-stav-vozidla.md); tady je jen jeho důvod.
- **Kontaktování dalšího zájemce.** Podle odpovědi na OT13 je na přiřazeném obchodníkovi a v minimální verzi může probíhat mimo systém.
- **Prodej.** Pokud se zájemce po prodloužení rozhodne koupit, pokračuje se [UC19](uc19-uc23-prodej-a-predani.md).

## 7. Předpoklady týmu

| ID | Předpoklad | Z čeho vychází |
| --- | --- | --- |
| P12.1 | Rezervace ve stavu *k dořešení* brání vzniku jiné rezervace téhož vozidla stejně jako platná rezervace. | Zákazník říká, že vozidlo se nesmí uvolnit ani nabídnout jako dostupné. Že to zároveň blokuje vznik nové rezervace přes UC10, je odvození z F12. |
| P12.2 | ~~Předpoklad~~ **potvrzeno.** Po zrušení rezervace se vozidlo uvolní a pokračuje dosavadní postup, i když záloha ještě není vypořádaná. | Zákazník na otázku odpověděl „hned“ (CR-01/5). Přestává být předpokladem. |
| P12.3 | Stav *k dořešení* je stav **rezervace**, ne vozidla. Nový stav vozidla se nezavádí. | Zákazník žádný nový stav vozidla nežádá a trvá na tom, že vozidlo zůstává držené. Zavedení nového stavu vozidla by změnilo F16 a UC05. |
| P12.4 | Upozornění podle F31 dostává obchodník, který rezervaci sjednal — stejně jako u F13/1. | Zákazník píše jen „upozornit obchodníka“. Volba téhož adresáta jako u F13 drží oba postupy konzistentní. |

## 8. Otevřené otázky

Ve verzi 0.1 jich bylo osm. Šest z nich zákazník [zodpověděl](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) a promítly se do scénářů výše; zůstávají dvě a přibyly tři nové.

| ID | Co je nejisté | Otázka v katalogu | Dopad |
| --- | --- | --- | --- |
| Q12.1 | Je propadnutí zálohy po 30 dnech automatický úkon systému, nebo ho musí zaznamenat seniorní obchodník? Odpověď CR-01/3 a text CR-01 si v tomto bodě odporují. | OT23 | A12.7, F35/3 |
| Q12.2 | Na čem propadnutí zálohy stojí právně a má ho zájemce předem odsouhlasené? | OT24, L9 | A12.7 |
| Q12.3 | Eviduje se u vypořádání zálohy důvod? | OT25 | UC30 krok 5 |
| Q12.4 | Smí obchodník prodloužit rezervaci se zálohou ještě před jejím vypršením, nebo už i to přísluší majiteli a seniornímu obchodníkovi? | — | A12.6, hranice vůči [UC10](uc10-podrzet-vozidlo.md) A3 |
| Q12.5 | Znamená „vrátit může jen majitel“, že majitel vrácení sám provede, nebo ho jen schválí? | OT26 | UC30 krok 4, E30.1 |

**Zodpovězeno ve verzi 0.2:** kdo vypořádává zálohu (OT15 — seniorní obchodník), jak vypořádání může skončit (OT16 — tři způsoby, vrácení jen majitel), kdy se vozidlo uvolní (OT17 — hned), lhůta pro dořešení (OT18 — 30 dní, F35), co je zaplacená záloha (OT19 — zálohová faktura) a hraniční případy s více zálohami (OT20 — nenastávají).

Q12.4 nemá v katalogu vlastní otevřenou otázku, protože se netýká přímo textu CR-01, ale hranice mezi tímto UC a [UC10](uc10-podrzet-vozidlo.md) A3. Je potřeba ji tam doplnit.

## 9. Vazby na ostatní artefakty

- **Změna, ze které UC vychází:** [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), [analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md).
- **Předchozí UC:** [UC10](uc10-podrzet-vozidlo.md) (vznik podržení), UC24 (evidence zálohy).
- **Navazující UC:** [UC05](uc05-zmenit-stav-vozidla.md) (změna stavu vozidla), [UC10](uc10-podrzet-vozidlo.md) (nové podržení pro dalšího zájemce), UC25 (zobrazení upozornění), [UC19](uc19-uc23-prodej-a-predani.md) (prodej po prodloužení).
- **Diagramy:** [activity diagram rezervace](../diagrams/activity-rezervace.svg), [sekvenční diagram UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), [diagram případů užití](../diagrams/uc-diagram.svg).
- **Model tříd:** třídy Rezervace, Záloha, Vypořádání zálohy a Rozhodnutí o rezervaci v [doménovém modelu](../05-modely/domenovy-model.md).
