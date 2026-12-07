# Odpovědi zákazníka k CR-01

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 1.0 | 26. 11. 2026 | Jan Svoboda | Záznam odpovědí zákazníka na osm otázek z [návrhu odpovědi k CR-01](odpoved-zakaznikovi-cr-01.md). Odpovědi jsou zapsané tak, jak je zákazník řekl; výklad a z něj odvozené požadavky jsou oddělené do kapitoly 3. Připraveno s pomocí AI, každý odvozený požadavek ověřen proti konkrétní odpovědi; co odpověď neurčuje, je nová otevřená otázka v kapitole 4. |

Tento dokument má stejnou roli jako [otázky a odpovědi](../02-zadani/otazky-a-odpovedi.md) z úvodního rozhovoru: je **zdrojem pravdy o tom, co zákazník řekl**. Odkazuje se na něj zkratkou **CR-01/1** až **CR-01/8** podle čísla otázky.

## 1. Jak odpovědi přišly

| Položka | Hodnota |
| --- | --- |
| **Kdo** | Majitel autobazaru (zadavatel). |
| **Kdy** | 26. 11. 2026. |
| **Cestou** | Ústní konzultace, zapsal Jan Svoboda. |
| **Na co** | Osm otázek OT15–OT22 z [návrhu odpovědi k CR-01](odpoved-zakaznikovi-cr-01.md), kapitola 4. |

## 2. Odpovědi tak, jak zazněly

| # | Otázka (zkráceně) | Odpověď zákazníka | OT |
| --- | --- | --- | --- |
| 1 | Kdo smí vypořádat zálohu? | „seniorní obchodník“ | OT15 |
| 2 | Jak může vypořádání skončit? | „všechny tři varianty – vrátit může jen majitel – rozhodnout“ | OT16 |
| 3 | Jak dlouho smí případ zůstat nedořešený? | „30 dní – poté nutně vyřešit – 1× týdně notifikace – 30 dní maximálně – poté propadnutí a uvolnění auta do prodeje.“ | OT18 |
| 4 | Co se počítá jako zaplacená záloha? | „určitě potvrzení o přijetí platby – zálohová faktura“ | OT19 |
| 5 | Kdy se vozidlo uvolní dalšímu zájemci? | „hned“ | OT17 |
| 6 | Více záloh nebo částečné vypořádání? | „ne“ | OT20 |
| 7 | Mají se zájemci v pořadí dozvědět, že vozidlo je k dořešení? | „čekají dál“ | OT21 |
| 8 | Je podržení a rezervace totéž? | „Podržení je jen na slovo bez zálohy“ | OT22 |

## 3. Co z odpovědí plyne

| # | Výklad | Dopad na artefakty |
| --- | --- | --- |
| 1 | Zálohu vypořádává **seniorní obchodník**, ne účetní. Náš návrh (účetní a majitel) zákazník nepřijal. | Aktér UC30, nový řádek v tabulce oprávnění (kap. 3 zadání), F33. |
| 2 | Vypořádání může skončit **započtením do kupní ceny, vrácením zájemci, nebo propadnutím**. Vrácení je vyhrazené **majiteli**. | F33, oprávnění, UC30. |
| 3 | Případ k dořešení má **lhůtu 30 dní** od uplynutí platnosti. Po tu dobu systém připomíná **jednou týdně**. Po 30 dnech **záloha propadá a vozidlo se uvolní do prodeje**. | Nový požadavek **F35**, UC12, activity i sekvenční diagram. |
| 4 | Za zaplacenou se považuje záloha, u které je **zálohová faktura s potvrzením o přijetí platby**. Pouhý zápis obchodníka nestačí. | F34, vazba na účetní systém (F26). |
| 5 | Po zrušení rezervace se vozidlo uvolní **hned**, bez čekání na vypořádání zálohy. | Potvrzuje dosavadní předpoklad P12.2 v [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md); předpoklad se mění na potvrzené pravidlo. |
| 6 | U jedné rezervace je **nejvýše jedna záloha** a vypořádává se celá najednou. | Zjednodušuje F33 a F34; odpadá hraniční případ. |
| 7 | Zájemci v pořadí **čekají beze změny** a nic se jim nesděluje. | Potvrzuje náš návrh; F30 beze změny. |
| 8 | **Podržení a rezervace je jedna věc.** Podržení je rezervace sjednaná „jen na slovo“, tedy bez zaplacené zálohy. | **Uzavírá OT12**, která držela slovník i doménový model otevřené od týdne 4. Třída Podržení se slučuje do třídy Rezervace. |

Odpověď 8 je nejcennější. Zodpovídá otázku, kterou jsme od týdne 4 nesli jako OT12, a kterou předchozí odpověď („auta mají přiřazeného obchodního zástupce, ten to vše řeší“) neuzavřela. Pojmy *Podržení*, *Rezervace* a *Záloha* přestávají být ve slovníku otevřené.

## 4. Co odpovědi neurčují

Čtyři body, které z odpovědí vyplynuly a zákazník je neřekl. Vedeme je jako otevřené otázky OT23–OT26 v [katalogu](../03-pozadavky/katalog-pozadavku.md), kapitola 6.

| ID | Co je nejisté | Proč na tom záleží |
| --- | --- | --- |
| **OT23** | Je propadnutí zálohy po 30 dnech **automatický úkon systému**, nebo ho musí i tak zaznamenat seniorní obchodník? Odpověď 3 zní jako automatické propadnutí, ale [CR-01](cr-01-vyprseni-rezervace-se-zalohou.md) výslovně žádá, aby vypořádání provedla oprávněná osoba samostatně. | Rozhoduje o tom, co systém po 30 dnech udělá sám. Je to jediné místo, kde si odpovědi a původní zadání změny odporují. |
| **OT24** | Na čem propadnutí zálohy stojí právně? Je lhůta 30 dní a propadnutí uvedené ve smlouvě nebo v potvrzení o rezervaci, které zájemce podepíše? | Záloha je obecně vratná, pokud se strany nedohodnou jinak. Bez takového ujednání je propadnutí vůči spotřebiteli sporné. **Není to právní posouzení**, jen upozornění týmu — stejně jako u L4 a L5. |
| **OT25** | Eviduje se u vypořádání zálohy **důvod**? Na tuto část otázky 2 zákazník neodpověděl. | Co se u vypořádání ukládá a co se předává do Pohody. |
| **OT26** | Znamená „vrátit může jen majitel“, že vrácení **provede** majitel sám, nebo že ho **schválí** a provede seniorní obchodník? | Nastavení oprávnění u UC30. |

Z nich jsou pro další práci podstatné **OT23 a OT24**. OT25 a OT26 lze doplnit později bez zásahu do jádra.

## 5. Návrh doplňujících otázek k odeslání

Znění k odeslání zákazníkovi. Stejně jako u první dávky uvádíme vlastní návrh tam, kde ho máme.

**1. Má záloha po 30 dnech propadnout sama, nebo to má někdo potvrdit?**
V dopise jste psal, že vypořádání zálohy má udělat oprávněná osoba. U třicetidenní lhůty to zní, jako by záloha propadla sama. Potřebujeme vědět, která z těch dvou věcí platí.
*Náš návrh: systém po 30 dnech vozidlo uvolní, ale propadnutí zálohy potvrdí seniorní obchodník — aby u peněz vždy stál člověk.* (OT23)

**2. Má zájemce předem odsouhlasené, že mu záloha po 30 dnech propadne?**
Záloha je obecně vratná, pokud se strany nedohodnou jinak. Pokud propadnutí není v tom, co zájemce při složení zálohy podepíše, může být vůči spotřebiteli neúčinné. Doporučujeme nechat si to posoudit. **Není to právní stanovisko, jen upozornění.**
*Náš návrh: lhůtu i propadnutí uvést v potvrzení o rezervaci, které zájemce podepíše, a systém si k rezervaci uloží, co odsouhlasil.* (OT24, L9)

**3. Zapisuje se u vypořádání zálohy důvod?**
Na tuhle část otázky jste minule neodpověděl.
*Náš návrh: ano, krátkou poznámkou — hodí se, když se k případu někdo vrátí po měsících.* (OT25)

**4. Vrácení zálohy provedete vy sám, nebo ho jen schválíte?**
Rozdíl je v tom, kdo úkon v systému udělá.
*Náš návrh: schválíte vy, zapíše seniorní obchodník — stejně jako u schvalování cen.* (OT26)

Podstatné jsou první dvě. Třetí a čtvrtá se dají doplnit později.

## 6. Vazby na ostatní artefakty

- **Změna, které se odpovědi týkají:** [CR-01](cr-01-vyprseni-rezervace-se-zalohou.md).
- **Otázky, na které odpovídají:** [návrh odpovědi zákazníkovi](odpoved-zakaznikovi-cr-01.md), kapitola 4.
- **Dopad na rozsah a termín:** [analýza dopadu](analyza-dopadu-cr-01.md).
- **Kam se odpovědi zapsaly:** [katalog požadavků](../03-pozadavky/katalog-pozadavku.md) kap. 6, [zadání](../02-zadani/zadani-v1.0.md) kap. 3, 4.3, 6 a 9, [slovník](../03-pozadavky/slovnik-pojmu.md), [doménový model](../05-modely/domenovy-model.md), [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md).
