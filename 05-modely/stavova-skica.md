# Stavová skica — vozidlo a rezervace

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze. Dva stavové diagramy: [stavy vozidla](../diagrams/stavy-vozidla.svg) podle kap. 4.1 [zadání v1.0](../02-zadani/zadani-v1.0.md) a tabulky přechodů v [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) kap. 4, a [stavy rezervace](../diagrams/stavy-rezervace.svg) podle požadavků F30, F32 a F35 ze změny zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) a [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md). Připraveno s pomocí AI; každý přechod je odvozen z konkrétního požadavku nebo kapitoly zadání a má u sebe uvedený zdroj. Přechody, které z požadavků přímo neplynou, jsou označené jako **nepotvrzené** a jsou v kapitole 6. Kontrola dalším členem týmu čeká. |

## 1. K čemu skica je

Plán cvičení na týden 12 žádá „dokončení modelu, stavovou skicu a ruční odhad nákladů“. Tohle je ta stavová skica. Ukazuje, jakými stavy prochází vozidlo a jakými rezervace, a čím je každý přechod podložený.

Je to **skica**, ne hotový stavový automat. Záměrně obsahuje jen to, co se dá doložit požadavkem, kapitolou zadání nebo odpovědí zákazníka. Chybějící pravidla nedomýšlíme — jsou v kapitole 6 jako otevřené otázky. To odpovídá definici „hotovo“ v [README](../README.md), která žádá otevřené otázky místo domýšlení nepodložených detailů.

Skica navazuje na [activity diagram rezervace](../diagrams/activity-rezervace.svg), který popisuje **průběh** vyřízení vypršelé rezervace. Stavový pohled odpovídá na jinou otázku: v jakém stavu věc je a co ji z něj dostane ven.

## 2. Proč jsou diagramy dva

Po změně zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) drží stav **dvě různé věci** a je důležité je nesplést:

| | Vozidlo | Rezervace |
| --- | --- | --- |
| **Stavy** | Evidováno, V přípravě, Připraveno k prodeji, Rezervováno, Prodáno, Předáno, Staženo z prodeje | platná, k dořešení, ukončená |
| **Odkud pocházejí** | kap. 4.1 [zadání v1.0](../02-zadani/zadani-v1.0.md), zákazník potvrdil v odpovědi na OT11 | CR-01, požadavky F30, F32, F35 |
| **Co znamenají** | zda vozidlo lze ukázat, zda je ve veřejné nabídce (F16) | zda závazek vůči zájemci platí, čeká na rozhodnutí, nebo skončil |
| **Diagram** | [stavy-vozidla.svg](../diagrams/stavy-vozidla.svg) | [stavy-rezervace.svg](../diagrams/stavy-rezervace.svg) |
| **Třída v modelu** | atribut `stav` třídy Vozidlo | atribut `stav` třídy Rezervace |

Rozhodující je stav **k dořešení**. Je to stav **rezervace, ne vozidla** — předpoklad P12.3 v [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md). Zákazník žádný nový stav vozidla nežádá a trvá na tom, že vozidlo zůstává držené; nový stav vozidla by změnil F16 i [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md). Totéž potvrzuje poznámka u F30 v [katalogu](../03-pozadavky/katalog-pozadavku.md): „Stav *k dořešení* je stav rezervace, ne vozidla. Nový stav vozidla se nezavádí.“

Kdyby obojí bylo v jednom diagramu, tenhle rozdíl se ztratí — vedle stavů vozidla by stav *k dořešení* vypadal jako další stav vozidla. Proto dva diagramy.

Vazba mezi nimi: dokud je rezervace *platná* nebo *k dořešení*, vozidlo je ve stavu *Rezervováno*. Jakmile rezervace přejde do stavu *ukončená*, vozidlo se vrací do stavu *Připraveno k prodeji*.

## 3. Přechody vozidla

Zdroje jsou v [katalogu požadavků](../03-pozadavky/katalog-pozadavku.md); kritéria tvaru F13/2 jsou akceptační kritéria v jeho kapitole 5.

| Z | Do | Událost nebo podmínka | Zdroj | Doloženo |
| --- | --- | --- | --- | --- |
| *(počátek)* | Evidováno | Vozidlo je založeno v systému, i před fyzickým přivezením. | F1, F2 | ano |
| Evidováno | V přípravě | Vozidlo bylo přivezeno na plochu. | kap. 4.1 | **ne** (Q5.2) |
| V přípravě | Připraveno k prodeji | Příprava je dokončena a vozidlo lze ukázat, [výkupní cena je schválena]. | kap. 4.1, F7/4 | podmínka ceny ano, zbytek Q5.2 |
| Připraveno k prodeji | Rezervováno | Vzniklo platné podržení pro zájemce ([UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md)). | F12 | ano |
| Rezervováno | Připraveno k prodeji | Uplynula sjednaná doba platnosti nebo závazek zanikl zrušením, **[u rezervace není zaplacená nevypořádaná záloha]**. | F13/2, F34/4 | ano |
| Rezervováno | Připraveno k prodeji | Majitel nebo seniorní obchodník zrušil rezervaci ve stavu *k dořešení* ([UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.3). | F32/3, CR-01/5 | ano |
| Rezervováno | Připraveno k prodeji | Uplynulo 30 dní, aniž kdo rozhodl; záloha propadá a vozidlo se uvolní ([UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.7). | F35/3 | ano |
| Rezervováno | Prodáno | Byla zaevidována podepsaná kupní smlouva ([UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md)). | F22 | ano |
| Připraveno k prodeji | Prodáno | Zákazník koupil bez předchozí rezervace. | odvozeno z F16 | **ne** (Q5.2) |
| Prodáno | Předáno | Všechny položky kontrolního seznamu jsou splněné ([UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md)). | F23/1 | ano |
| Evidováno, V přípravě, Připraveno k prodeji | Staženo z prodeje | Vozidlo se přestalo nabízet, například ho stáhl komitent. | kap. 4.1 | **ne** |

### Co se v diagramu vědomě nenachází

- **Přechod *Prodáno* zpět do nabídky.** Odstoupení od smlouvy ani storno prodeje zadání neřeší (Q5.3 v UC05).
- **Přechod *Prodáno → Předáno* bez splněného kontrolního seznamu.** Zakazuje ho F23/1.
- **Návrat ze stavu *Staženo z prodeje*.** Zadání ho neurčuje.
- **Přechod do *Připraveno k prodeji* u vozidla s neschválenou výkupní cenou.** Zakazuje ho F7/2 a F7/4. Výjimku pro majitele uvádí poznámka u F7 v katalogu; diagram ji nekreslí, protože jde o oprávnění, ne o jiný přechod.

### Klíčová podmínka ze změny CR-01

Přechod *Rezervováno → Připraveno k prodeji* je místo, kam změna CR-01 zasáhla nejvíc. **Uplynutí platnosti samo nestačí.** Je-li u rezervace zaplacená nevypořádaná záloha, vozidlo zůstává ve stavu *Rezervováno* a rezervace přejde do stavu *k dořešení* (F30/1, F30/2). Vozidlo se uvolní teprve tehdy, když rezervaci někdo zruší (F32/3), nebo když marně uplyne třicetidenní lhůta (F35/3).

Diagram to ukazuje tím, že z *Rezervováno* do *Připraveno k prodeji* vedou **tři** samostatné přechody s různými podmínkami, ne jeden.

## 4. Přechody rezervace

| Z | Do | Událost nebo podmínka | Zdroj | Doloženo |
| --- | --- | --- | --- | --- |
| *(počátek)* | platná | Obchodník sjednal podržení a zadal individuálně sjednanou dobu platnosti ([UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md)). | F10, F11 | ano |
| platná | ukončená | Uplynula sjednaná doba platnosti, **[u rezervace není zaplacená nevypořádaná záloha]**. Systém upozorní obchodníka a vozidlo nabídne dalšímu v pořadí. | F13/1, F13/2 | ano |
| platná | k dořešení | Uplynula sjednaná doba platnosti, **[u rezervace je zaplacená nevypořádaná záloha]**. Systém rezervaci neukončí, upozorní obchodníka a vozidlo neuvolní. | F30/1, F31/1, F34/3 | ano |
| platná | ukončená | Závazek zrušil zájemce nebo obchodník ještě před uplynutím platnosti. | UC05 kap. 4 | **ne** (P2) |
| k dořešení | platná | Majitel nebo seniorní obchodník rozhodl o prodloužení a zadal novou dobu platnosti ([UC29](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md#uc29-rozhodnout-o-vypršelé-rezervaci-se-zálohou)). | F32/1, F32/4 | ano |
| k dořešení | ukončená | Majitel nebo seniorní obchodník rozhodl o zrušení. Záloha se nevrací ani nemění. | F32/3, F33/1 | ano |
| k dořešení | ukončená | Uplynulo 30 dní bez rozhodnutí; záloha propadá a vozidlo se uvolní do prodeje ([UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.7). | F35/3 | ano |

### Co stav *k dořešení* znamená

Není to čekárna bez pravidel. Z požadavků plyne, že po celou dobu, kdy je rezervace *k dořešení*:

- vozidlo zůstává ve stavu *Rezervováno* a systém ho nenabídne dalšímu zájemci jako dostupné (F30/2),
- rezervace brání vzniku jiné rezervace téhož vozidla stejně jako platná (F30/3),
- případ je vidět v přehledu případů k dořešení včetně vozidla, zájemce, data uplynutí platnosti a částky zálohy (F31/2, F31/3),
- systém případ připomíná jednou týdně a ukazuje, kolik dní z třicetidenní lhůty zbývá (F35/1, F35/2),
- zájemci v pořadí čekají beze změny a systém je o stavu *k dořešení* neinformuje (F30, CR-01/7).

### Co stav *ukončená* nespouští

**Ukončením rezervace se záloha nevypořádá.** Vypořádání je samostatný úkon seniorního obchodníka podle [UC30](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md#uc30-vypořádat-zálohu) a může skončit započtením do kupní ceny, vrácením zájemci, nebo propadnutím; vrátit zálohu smí jen majitel (F33/3, F33/5, F33/6). Záloha má proto vlastní stav (*zaplacená*, *vypořádaná*), který tato skica nekreslí — je to třetí věc se stavem a do skici na týden 12 ji tým nezařadil. Viz kapitola 6.

## 5. Jak se diagramy generují

Zdroje jsou [stavy-vozidla.puml](../diagrams/stavy-vozidla.puml) a [stavy-rezervace.puml](../diagrams/stavy-rezervace.puml). Obrázky se generují příkazem `./diagrams/render.sh` a commitují se vedle zdroje; kontrola v CI hlídá, že spolu souhlasí.

V obou diagramech platí stejné značení:

- **plná modrá šipka** = přechod, který plyne přímo z požadavku nebo z kapitoly zadání,
- **oranžová čárkovaná šipka** = přechod, který odvodil tým a zákazník ho nepotvrdil,
- **žlutá poznámka** = otevřená otázka nebo předpoklad.

## 6. Otevřené otázky

Zákazník potvrdil **seznam** stavů vozidla, ne podmínky přechodů mezi nimi. Otevřená otázka **OT11** v [katalogu](../03-pozadavky/katalog-pozadavku.md) zní přesně „Odpovídají stavy vozidla a přechody mezi nimi praxi autobazaru? Kdy se vozidlo stahuje z prodeje?“ a zákazník na ni odpověděl jen „Stačí jak to je viz. F16.“ Ta odpověď pokrývá seznam stavů a jejich zobrazení ve veřejné nabídce; na podmínky přechodů ani na stažení z prodeje neodpovídá. Proto jsou níže uvedené body dál otevřené.

| ID | Co je nejisté | Souvisí s | Projev v diagramu |
| --- | --- | --- | --- |
| OT11 / Q5.2 | Odpovídají podmínky jednotlivých přechodů praxi autobazaru? Zákazník potvrdil seznam stavů, ne podmínky. | kap. 2.1 katalogu, F16, [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) kap. 4 | Celá kapitola 3; čárkované přechody *Evidováno → V přípravě* a *Připraveno k prodeji → Prodáno* |
| OT11 | Kdy přesně se vozidlo stahuje z prodeje a může se do nabídky vrátit? | kap. 4.1 zadání | Čárkované přechody do stavu *Staženo z prodeje*, poznámka u něj |
| Q5.5 | Jak se stahuje z prodeje vozidlo, které má platný závazek vůči zájemci? | [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) E3 | Chybějící přechod *Rezervováno → Staženo z prodeje* |
| Q5.6 | Smí se stáhnout z prodeje vozidlo, jehož rezervace je *k dořešení* se zaplacenou zálohou? CR-01 mluví o prodloužení a zrušení, o stažení ne. | [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) | Totéž |
| Q5.3 | Co se stane se stavem vozidla při odstoupení od smlouvy nebo stornu prodeje? | [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) kap. 4 | Chybějící přechod z *Prodáno* zpět |
| P2 | Ukončí se rezervace zrušením ze strany zájemce, a uvolní se tím vozidlo? Tým to navrhl, zákazník nepotvrdil. | [activity diagram rezervace](../diagrams/activity-rezervace.svg) | Čárkovaný přechod *platná → ukončená* |
| OT23 / Q12.1 | Je propadnutí zálohy po 30 dnech automatický úkon systému, nebo ho zaznamená seniorní obchodník? Odpověď CR-01/3 a text CR-01 si odporují. | F35/3, [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.7 | Přechod *k dořešení → ukončená* po 30 dnech popisuje jen výsledný stav, ne akci |
| OT24 / L9 | Na čem propadnutí zálohy stojí právně a má ho zájemce předem odsouhlasené? | [katalog](../03-pozadavky/katalog-pozadavku.md), L9 | Poznámka u téhož přechodu |
| — | Co se stane s rezervací v okamžiku prodeje vozidla? Zadání neurčuje, zda se ukončí, nebo zůstává jako historie. | F22, [UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | Přechod z *platná* při prodeji diagram nezavádí |
| — | Má mít vlastní stavový diagram i **záloha** (*zaplacená* → *vypořádaná*)? Stavy má podle F34, ale tým je do skici na týden 12 nezařadil. | F33, F34 | Není v žádném diagramu |

Poslední dvě otázky nemají v katalogu vlastní ID. Patří tam doplnit; Q12.4 v UC12 upozorňuje na stejný nedostatek u hranice mezi UC10 a UC12.

## 7. Vazby na ostatní artefakty

- **Požadavky:** [katalog požadavků](../03-pozadavky/katalog-pozadavku.md) — F7, F12, F13, F16, F22, F23, F27, F29, F30 až F35.
- **Pojmy:** [slovník pojmů](../03-pozadavky/slovnik-pojmu.md), kap. 4 (Rezervace, Rezervace k dořešení, Záloha) a kap. 9 (Stavy vozidla). Názvy stavů jsou převzaté doslova.
- **Případy užití:** [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) (tabulka přechodů v kap. 4), [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) (vznik rezervace), [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) včetně UC29 a UC30, [UC19 a UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md).
- **Změna zadání:** [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), [odpovědi zákazníka k CR-01](../06-zmeny/odpovedi-zakaznika-k-cr-01.md), [analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md).
- **Model tříd:** atributy `stav` tříd Vozidlo a Rezervace v [doménovém modelu](domenovy-model.md).
- **Ostatní diagramy:** [activity diagram rezervace](../diagrams/activity-rezervace.svg) (průběh), [sekvenční diagram UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg).
