# CR-01 Vypršení rezervace se zaplacenou zálohou

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 26. 11. 2026 | Jan Svoboda | První verze change requestu podle šablony [change-request.yml](../.github/ISSUE_TEMPLATE/change-request.yml). Obsah je rozborem dopisu zákazníka ze dne 26. 11. 2026; citace jsou označené. Připraveno s pomocí AI, každý odvozený požadavek ověřen proti konkrétní větě dopisu, proti [katalogu požadavků](../03-pozadavky/katalog-pozadavku.md) v0.4 a proti odpovědím O6, O7 a OT12. Co v dopise není, je vedeno jako otevřená otázka v kapitole 5. Podle [plánu semestru](../01-rizeni/plan-semestru.md) patří change request analytikovi, který ho zkontroluje. |

Dopad změny na dosavadní řešení, cenu a termín je v samostatném dokumentu [analyza-dopadu-cr-01.md](analyza-dopadu-cr-01.md). O zapracování změny zákazník zatím **nerozhodl** — žádá nejprve vyhodnocení.

## 1. Odkud změna přišla

| Položka | Hodnota |
| --- | --- |
| **Zdroj** | Písemné sdělení zákazníka označené „ZMĚNA ZADÁNÍ / CR-01 — Vypršení rezervace se zaplacenou zálohou“. |
| **Kdo ji sdělil** | Majitel autobazaru (zadavatel). |
| **Kdy** | 26. 11. 2026, týden 10 semestru. |
| **Komu** | Tým SRMSS jako dodavatel (společnost XY). |
| **Stav** | Zákazník žádá posouzení dopadu na řešení, cenu a termín. O zapracování rozhodne až potom. |

Dopis je zdrojem typu **CR-01**. V katalogu požadavků a ve slovníku se na něj odkazuje stejně jako na odpovědi O1–O29.

## 2. Co zákazník chce

Zákazník rozděluje dosavadní jednotný postup po vypršení rezervace na dvě větve podle toho, zda je u rezervace zaplacená záloha.

**Rezervace bez zaplacené zálohy** — beze změny. Platí dosavadní F13: systém upozorní obchodníka a vozidlo nabídne dalšímu zájemci v pořadí. Zákazník to říká výslovně: „U rezervací bez zaplacené zálohy necháme dosavadní postup.“ Důvodem je, že nezávazné podržení nemá zbytečně blokovat prodej.

**Rezervace se zaplacenou, dosud nevypořádanou zálohou** — nový postup:

1. Po uplynutí sjednané doby systém **rezervaci neukončí sám**. Vozidlo se automaticky neuvolní a nenabídne dalšímu zájemci jako dostupné.
2. Systém na takový případ **upozorní obchodníka** a případ je **viditelný k dořešení**, dokud se nerozhodne.
3. O **prodloužení nebo zrušení** takové rezervace rozhoduje **majitel nebo seniorní obchodník**, ne obchodník, který rezervaci sjednal.
4. Při zrušení rezervace proběhne **vypořádání zálohy samostatně**, oprávněnou osobou. Systém zálohu nevrací automaticky a **nemění ani neztrácí původní údaje o úhradě**.

**Co zůstává v platnosti:** vozidlo smí mít jen jednu platnou rezervaci a pořadí ostatních zájemců se zachovává. Zákazník obojí v dopise potvrzuje, takže F12 se nemění.

### Proč to zákazník chce

Zákazník uvádí dvě věci. Zákazník, který už složil zálohu, se někdy opozdí o jeden den; automatické vypršení by vedlo k tomu, že se vozidlo slíbí jinému zájemci a vznikne spor o peníze nebo o rezervaci. U nezávazného podržení naopak nechce prodej blokovat. Změna tedy není o lhůtách, ale o tom, že **zaplacená záloha mění rezervaci z nezávazného příslibu na závazek, který nesmí zaniknout bez rozhodnutí člověka**.

## 3. Dotčené požadavky

ID se podle pravidel katalogu nemění. Nové požadavky navazují na poslední použité ID F29.

### 3.1 Nové požadavky

| ID | Požadavek | Pri. | Z čeho plyne |
| --- | --- | --- | --- |
| F30 | Vyprší-li sjednaná doba rezervace, u které je zaevidována zaplacená a dosud nevypořádaná záloha, systém rezervaci neukončí, vozidlo neuvolní a nenabídne ho dalšímu zájemci jako dostupné. Rezervace přejde do stavu *k dořešení* a vozidlo zůstává ve stavu *Rezervováno*. | M | „systém má upozornit obchodníka a vozidlo nesmí automaticky uvolnit ani nabídnout dalšímu zájemci jako dostupné“ |
| F31 | Systém upozorní obchodníka, který rezervaci sjednal, a vede rezervaci ve stavu *k dořešení* v přehledu případů k dořešení, dokud o ní není rozhodnuto podle F32. | M | „systém má upozornit obchodníka“; „Takový případ musí být viditelný k dořešení.“ |
| F32 | O prodloužení nebo zrušení rezervace ve stavu *k dořešení* rozhoduje majitel nebo seniorní obchodník. Rozhodnutí se zaznamená včetně druhu, autora a času. | M | „O prodloužení nebo zrušení takové rezervace má rozhodnout majitel nebo seniorní obchodník.“ |
| F33 | Zrušení rezervace zálohu nevrací ani nemění. Vypořádání zálohy je samostatný úkon oprávněné osoby; původní údaje o úhradě zůstávají zachovány a u vypořádání je vidět, kdo ho provedl, kdy a jakým způsobem. | M | „vypořádání zálohy musí proběhnout samostatně oprávněnou osobou. Nechci automatické vracení peněz ani ztrátu původních údajů o úhradě.“ |
| F34 | U zálohy systém eviduje, zda je zaplacená a zda už byla vypořádaná, a její vazbu na konkrétní rezervaci. Podle toho rozpozná rezervaci se zaplacenou nevypořádanou zálohou. | M | „k rezervaci je zaevidována zaplacená, dosud nevypořádaná záloha“ — bez evidence tohoto stavu nelze F30 vyhodnotit |

F34 zákazník nežádá výslovně. Je to **nutná podmínka** pro F30 až F33: bez evidovaného stavu zálohy a její vazby na rezervaci systém nemá podle čeho větvit. Proto je uveden jako požadavek, ne jako domyšlený detail.

**Požadavek F35 v této tabulce není.** Vznikl až z odpovědí zákazníka na otázky z kapitoly 5 — lhůta 30 dní, připomínka jednou týdně a propadnutí zálohy (CR-01/3). Tento dokument zachycuje dopis tak, jak přišel, takže F35 je zapsaný v [odpovědích k CR-01](odpovedi-zakaznika-k-cr-01.md) a v [katalogu](../03-pozadavky/katalog-pozadavku.md), ne tady. Pro rezervaci se zaplacenou zálohou proto platí F30–F33 **a F35**.

### 3.2 Měněné požadavky

| ID | Co se mění | Dosavadní znění | Po změně |
| --- | --- | --- | --- |
| F13 | Postup po vypršení přestává platit univerzálně. | „Po vypršení podržení systém upozorní obchodníka a nabídne vozidlo dalšímu zájemci v pořadí.“ | Totéž, ale jen u rezervace **bez** zaplacené nevypořádané zálohy. Pro rezervaci se zálohou platí F30–F33. |
| F24 | Evidence zálohy se rozšiřuje o její stav a vypořádání. | „Eviduje se platba převodem, kartou, hotovostí a úvěrem včetně zálohy.“ | Beze změny v textu; navazuje na něj F34 (stav zálohy) a F33 (vypořádání). |
| F27 | Seznam upozornění se rozšiřuje. | Upozornění na končící rezervace, doklady, přepis, dlouho neprodaná vozidla. | Doplňuje ho F31 (vypršelá rezervace se zálohou k dořešení). |
| kap. 3 zadání | Tabulka oprávnění dostává nový řádek. | — | „Rozhoduje o prodloužení nebo zrušení vypršelé rezervace se zálohou“: majitel ano, seniorní obchodník ano, ostatní ne. |

### 3.3 Požadavky, které se nemění, ale změna se jich dotýká

| ID | Proč je uveden |
| --- | --- |
| F10 | Záloha zůstává druhem domluvy. Přibývá jen její stav (F34). |
| F11 | Individuálně sjednaná doba platnosti platí dál. Změna se týká toho, co se stane po jejím uplynutí. |
| F12 | Zákazník výslovně potvrzuje jedinou platnou rezervaci a zachování pořadí. Nemění se. Rezervace ve stavu *k dořešení* blokuje vozidlo stejně jako platná rezervace — to je nově odvozené pravidlo, viz F30. |
| F16 | Vozidlo zůstává ve stavu *Rezervováno*, takže ve veřejné nabídce zůstává označené jako rezervované. Nový stav vozidla se nezavádí. |
| F29 | Rozhodnutí podle F32 a vypořádání podle F33 jsou změny, které spadají pod dohledatelnost autora a času. |

### 3.4 Nic nezaniká

Žádný požadavek se změnou neruší. F13 se zužuje, nikoli maže.

## 4. Dopad na případy užití

| UC | Dopad |
| --- | --- |
| UC12 Vyřídit vypršelé podržení | **Těžiště změny.** Dostává větvení podle zálohy a vlastní podrobnou specifikaci, kterou dosud neměl: [uc12-vyridit-vyprsele-podrzeni.md](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md). |
| UC29 Rozhodnout o vypršelé rezervaci se zálohou | **Nový UC.** Aktér seniorní obchodník (a majitel děděním). Rozšiřuje UC12, podmínka: rezervace má zaplacenou nevypořádanou zálohu. |
| UC30 Vypořádat zálohu | **Nový UC.** Samostatný úkon oprávněné osoby. Kdo jí je, zákazník neurčil (OT15). |
| UC10 Podržet vozidlo pro zájemce | Alternativa A6 (vypršení) se dělí na dvě větve. Otázka P3 (co se stane se zálohou při zrušení) je částečně zodpovězena: záloha se nevrací automaticky. |
| UC05 Změnit stav vozidla | Přechod *Rezervováno → Připraveno k prodeji* nově nenastává automaticky, pokud je u rezervace nevypořádaná záloha. |
| UC24 Zaevidovat platbu | Hranice vůči UC30: UC24 zálohu přijme a zaeviduje, UC30 ji vypořádá. |
| UC25 Zobrazit upozornění | Přibývá upozornění podle F31. |

## 5. Co zákazník neřekl

Následující body si tým **nedomýšlel** a vedl je jako otevřené otázky OT15–OT22. Zákazník je **26. 11. 2026 zodpověděl** — viz [odpovědi k CR-01](odpovedi-zakaznika-k-cr-01.md). Tabulka níže zachycuje, co bylo otevřené v okamžiku přijetí změny; co z odpovědí vyplynulo, je v OT23–OT26.

| ID | Otázka | Proč na tom záleží |
| --- | --- | --- |
| OT15 | Kdo je „oprávněná osoba“, která smí vypořádat zálohu? Účetní, majitel, seniorní obchodník, nebo obchodník? | Bez odpovědi nelze doplnit řádek do tabulky oprávnění ani určit aktéra UC30. |
| OT16 | Jak může vypořádání zálohy skončit — započtení do kupní ceny, vrácení zájemci, propadnutí — a eviduje se důvod? | Určuje, co se u vypořádání eviduje a co se předává do účetního systému (F26). |
| OT17 | Uvolní se vozidlo dalšímu zájemci hned po zrušení rezervace, nebo až po vypořádání zálohy? | Zákazník obojí odděluje, ale pořadí kroků neurčuje. Tým zatím předpokládá uvolnění hned po zrušení. |
| OT18 | Jak dlouho smí rezervace zůstat ve stavu *k dořešení* a co se stane, když nikdo nerozhodne? | Bez lhůty může vozidlo zůstat zablokované neomezeně — přesný opak toho, co zákazník chce u podržení bez zálohy. |
| OT19 | Co se považuje za „zaplacenou“ zálohu? Stačí zaevidovaná domluva typu záloha, nebo se vyžaduje doklad o přijetí platby? | Rozhoduje o tom, kdy se spustí nový postup místo dosavadního. |
| OT20 | Platí postup i tehdy, je-li u rezervace více záloh, nebo je-li záloha vypořádaná jen částečně? | Dopis mluví o jedné záloze v jednom stavu. |
| OT21 | Mají se zájemci v pořadí dozvědět, že vozidlo je k dořešení, nebo čekají beze změny? | Zákazník žádá zachování pořadí, o informování nemluví. |
| OT22 | Používá zákazník pojmy *podržení* a *rezervace* pro jednu věc? V dopise je zaměňuje a případy rozlišuje jen podle zaplacené zálohy. | Odpověď by uzavřela OT12, která blokuje slovník i doménový model od týdne 4. |

OT22 je z hlediska analýzy nejcennější. Dopis sám o sobě není odpovědí na OT12, ale je první zprávou od zákazníka, ze které plyne, že **rozdíl, na kterém mu záleží, není podržení versus rezervace, nýbrž záloha versus bez zálohy**.

## 6. Rozpory s dosavadním zadáním

| Čeho se týká | Co zákazník řekl dřív | Co říká teď | Hodnocení |
| --- | --- | --- | --- |
| Vypršení rezervace | O7: „Po vypršení se auto nabídne dalšímu zájemci v pořadí.“ | Platí jen u rezervace bez zaplacené zálohy. | **Vědomá změna, ne rozpor.** Zákazník ji sám označuje za úpravu postupu a starou variantu výslovně ponechává pro případ bez zálohy. |
| Vztah zálohy a rezervace | OT12: „Auta mají přiřazeného obchodního zástupce, ten to vše řeší.“ | Záloha je evidovaná **k rezervaci** a její stav určuje chování systému. | **Doplnění, ne rozpor.** Dosavadní odpověď určovala odpovědnou osobu, nová určuje chování systému. Vazba Záloha–Rezervace přestává být nevyjasněná; vztah Podržení–Rezervace zůstává otevřený (OT22). |
| Kdo rozhoduje o rezervaci | Kap. 3 zadání v1.0: rezervace spravuje obchodník. | O vypršelé rezervaci se zálohou rozhoduje majitel nebo seniorní obchodník. | **Zúžení oprávnění, ne rozpor.** Běžné rezervace spravuje obchodník dál. |
| Rychlost N5 | N5/1: od otevření detailu po uložení podržení a potvrzení zákazníkovi nejvýše 5 minut. | Nový postup přidává krok rozhodnutí jiné role. | **Bez rozporu.** N5 se týká zakládání rezervace, ne jejího dořešení. Pro dořešení zákazník žádnou lhůtu neuvádí (OT18). |

Žádný bod změny neodporuje legislativním požadavkům L1–L8. Naopak F33 (zachování původních údajů o úhradě) jde stejným směrem jako L3 a F29.

## 7. Vazby na ostatní artefakty

- **Analýza dopadu:** [analyza-dopadu-cr-01.md](analyza-dopadu-cr-01.md) — rozsah práce, cena, termín a doporučení.
- **Odpověď zákazníkovi:** [odpoved-zakaznikovi-cr-01.md](odpoved-zakaznikovi-cr-01.md) — dopis s vyhodnocením a osmi otázkami.
- **Odpovědi zákazníka:** [odpovedi-zakaznika-k-cr-01.md](odpovedi-zakaznika-k-cr-01.md) — co na těch osm otázek odpověděl 26. 11. 2026. Odpověď CR-01/8 zároveň uzavřela OT12.
- **Zadání:** [zadani-v1.0.md](../02-zadani/zadani-v1.0.md) v1.1, kapitoly 3, 4.3 a 9.
- **Katalog požadavků:** [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md) v0.5, kapitoly 2.3, 5.3 a 6.
- **Slovník pojmů:** [slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md) v0.3, kapitoly 4 a 11.
- **Případy užití:** [pripady-uziti.md](../04-pripady-uziti/pripady-uziti.md) v0.3, [uc12-vyridit-vyprsele-podrzeni.md](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), [uc10-podrzet-vozidlo.md](../04-pripady-uziti/uc10-podrzet-vozidlo.md) v0.2, [uc05-zmenit-stav-vozidla.md](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) v0.2.
- **Model:** [domenovy-model.md](../05-modely/domenovy-model.md) v0.4 a [`diagrams/trid-domenovy.puml`](../diagrams/trid-domenovy.puml).
