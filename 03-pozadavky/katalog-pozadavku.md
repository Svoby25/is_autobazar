# Katalog požadavků

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 15. 10. 2026 | Jan Svoboda | První verze převzatá ze zadání v1.0. Doplněny zdroje a stav validace u každého požadavku. Připraveno s pomocí AI, zdroje ověřeny ručně proti [otázkám a odpovědím](../02-zadani/otazky-a-odpovedi.md). |
| 0.2 | 22. 10. 2026 | Jan Svoboda | Doplněna kapitola 5 s akceptačními kritérii ke všem M požadavkům (#5). U šesti požadavků kritérium nejde napsat, dokud zákazník neodpoví — shrnuto v kap. 5.9. Připraveno s pomocí AI, odvozeno z požadavků a odpovědí zákazníka. Podle plánu úkol patří testerovi, který kritéria zkontroluje. |
| 0.3 | 22. 10. 2026 | Martin Špaňúr | Vyřešeny nezodpovězené otázky díky komunikaci se zákazníkem. Požadavky podle toho upraveny. |
| 0.4 | 29. 10. 2026 | Martin Špaňúr | Dodáno navíc odpovědi na otázky přímo do souboru. |
| 0.5 | 12. 11. 2026 | Jan Svoboda | Doplněna a opravena akceptační kritéria podle scénářů klíčových UC (#14). Kapitola 5.9 zkrácena na jediný požadavek — u F18, F24, N5, L1 a L4 šlo kritérium napsat po odpovědích zákazníka na OT3, OT4 a OT9. Zapsán nový rozpor OT14 u archivační lhůty L3. Připraveno s pomocí AI, každé kritérium odvozeno z konkrétního scénáře a ověřeno proti odpovědi zákazníka. |
| 0.6 | 26. 11. 2026 | Jan Svoboda | Zapracována změna zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md): nové požadavky F30–F34 v kap. 2.3, sedmnáct nových akceptačních kritérií v kap. 5.3, zúžení F13 a osm nových otevřených otázek OT15–OT22 v kap. 6. U OT12 doplněno, co z CR-01 plyne a co dál zůstává otevřené. **Zákazník o zapracování změny zatím nerozhodl** (viz [analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md)). Připraveno s pomocí AI, každý požadavek i kritérium odvozeno z konkrétní věty dopisu zákazníka. |
| 0.7 | 26. 11. 2026 | Jan Svoboda | Zapracovány [odpovědi zákazníka k CR-01](../06-zmeny/odpovedi-zakaznika-k-cr-01.md). Zodpovězeno OT15–OT22; **OT12 je tím uzavřena** — podržení je rezervace bez zaplacené zálohy. Přibyl požadavek F35 (lhůta 30 dní, týdenní připomínka, propadnutí) a legislativní L9 (právní opora propadnutí, stav *otevřeno*). Upřesněny F13, F33 a F34, doplněno šest akceptačních kritérií a zapsány nové otázky OT23–OT26. Připraveno s pomocí AI, každá změna odvozena z konkrétní odpovědi zákazníka. |
| 0.9 | 7. 12. 2026 | Jan Svoboda | Opraven jmenný seznam v kap. 7: uváděl F33 a N5, zatímco ve stavu *částečně* jsou podle sloupce *Stav* v kap. 2 až 4 požadavky **F16 a N9**. Počty v souhrnné tabulce byly správné, chybná byla jen jména. Nalezeno při přípravě [prezentace pro M2](../07-prezentace/m2-zmena-a-konzistence.md) ([#29](https://github.com/Svoby25/is_autobazar/issues/29)); seznam je nově ověřený skriptem proti sloupci *Stav*, stejně jako počty. |
| 0.8 | 7. 12. 2026 | Jan Svoboda | Opraveny nálezy z [kontroly před M1](../01-rizeni/kontrola-pred-m1.md): přepočítána a znovu zavedena souhrnná tabulka v kap. 7 ([#57](https://github.com/Svoby25/is_autobazar/issues/57)), srovnána tabulka verzí — čísla 0.2 byla dvě ([#58](https://github.com/Svoby25/is_autobazar/issues/58)) — a srovnána zastaralá tvrzení o otevřených otázkách u OT2 a u kap. 2.2 ([#56](https://github.com/Svoby25/is_autobazar/issues/56)). Požadavky ani kritéria se nemění. |

## 1. Účel a pravidla

Katalog je jediné místo, kde jsou všechny požadavky na informační systém autobazaru pohromadě. Navazují na něj případy užití, scénáře, sekvenční diagramy a model tříd, proto se z něj trasuje dál.

- **ID** jsou převzatá ze [zadání v1.0](../02-zadani/zadani-v1.0.md): F (funkční), N (nefunkční), L (legislativní). ID se nemění ani po přečíslování dokumentu. Zrušený požadavek zůstane v katalogu se stavem *zrušeno*, jeho ID se znovu nepoužije.
- **Priorita:** M = nutné pro první verzi, S = žádoucí, do kompletní verze. Nefunkční a legislativní požadavky nemají v zadání prioritu uvedenou. V katalogu jsou vedeny jako M, protože bez nich nelze první verzi provozovat (předpoklad týmu, viz OT10).
- **Zdroj** odkazuje na místo, odkud požadavek pochází:
  - *PZ* = [původní zadání](../02-zadani/zadani-puvodni.md),
  - *O1–O29* = odpověď zákazníka se stejným číslem v [otázkách a odpovědích](../02-zadani/otazky-a-odpovedi.md),
  - *CR-01* = změna zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) ze dne 26. 11. 2026,
  - *CR-01/1–CR-01/8* = [odpověď zákazníka](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) se stejným číslem na doplňující otázky k CR-01,
  - *Tým* = doplnil tým (legislativa, odvození).
- **Stav** říká, nakolik je požadavek ověřený:
  - **potvrzeno** – zákazník to řekl nebo napsal,
  - **částečně** – jádro potvrdil zákazník, některé detaily doplnil tým (v poznámce je napsáno které),
  - **předpoklad** – odvodil tým, zákazník to zatím nepotvrdil,
  - **otevřeno** – je v rozporu s odpovědí zákazníka nebo chybí rozhodnutí. Do vyřešení otevřené otázky (OT) se podle něj nenavrhuje.

Akceptační kritéria k M požadavkům jsou v kapitole 5. Pojmy jsou ve [slovníku pojmů](slovnik-pojmu.md) (#6).

## 2. Funkční požadavky

### 2.1 Evidence vozidel

| ID | Požadavek | Pri. | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- | --- |
| F1 | Vozidlo se jednoznačně identifikuje VIN, eviduje se i SPZ (pokud ji má), výkupní cena a hrubý technický stav. | M | PZ, O3, O4 | potvrzeno | |
| F2 | Vozidlo lze založit ještě před fyzickým přivezením, včetně fotografií. | M | PZ | potvrzeno | „něco máme nafocené dřív, než to vůbec přivezeme“ |
| F3 | Ke každému vozidlu lze přiložit doklady a fotografie (technický průkaz, smlouvy, protokol STK). | M | PZ, O12, O28 | potvrzeno | |
| F4 | K vozidlu se evidují náklady (opravy, převoz, příprava) a systém počítá skutečnou pořizovací cenu a marži. | M | PZ, O2 | potvrzeno | Způsob výpočtu marže u komisního prodeje zatím nepopsán. |
| F5 | Vozidla lze vyhledávat a filtrovat podle stavu, typu prodeje, značky, ceny a doby na ploše. | M | PZ, Tým | potvrzeno | |

**Stavy vozidla** (Evidováno → V přípravě → Připraveno k prodeji → Rezervováno → Prodáno → Předáno, mimo to Staženo z prodeje) jsou podle kap. 4.1 zadání v1.0. Rozlišení „na ploše / nelze ukázat / lze ukázat“ vychází z PZ. Stav *Staženo z prodeje* a přesné přechody mezi stavy navrhl tým. Zákazník je v odpovědi na OT11 přijal („stačí, jak to je, viz F16“), takže už nejde o nepotvrzený předpoklad. Přechody popisuje specifikace [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) a [activity diagram rezervace](../diagrams/activity-rezervace.svg).

### 2.2 Typy prodeje

| ID | Požadavek | Pri. | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- | --- |
| F6 | Systém rozlišuje vlastní vozidlo, komisní prodej a vozidlo na protiúčet. | M | PZ, O5 | potvrzeno | |
| F7 | Výkupní cenu sjednává obchodník nebo majitel, schvaluje ji majitel nebo seniorní obchodník. Dokud není schválena, nelze vozidlo nabídnout. | M | O3 | potvrzeno | Platí jak řečeno, kromě majitele který může vše - tedy i nabídnout vozidlo s neschválenou cenou. |
| F8 | U komisního prodeje se eviduje komitent, minimální prodejní cena a marže a plná moc. Systém nedovolí prodej pod minimální cenou. | M | O3, O5, O12 | potvrzeno | |
| F9 | Cenu protiúčtu schvaluje majitel nebo seniorní obchodník. Vozidlo z protiúčtu se zakládá jako nové vozidlo napojené na původní prodej. | M | PZ, O5 | potvrzeno | |

### 2.3 Zájemci, rezervace a zkušební jízdy

| ID | Požadavek | Pri. | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- | --- |
| F10 | U vozidla se evidují zájemci a domluvy: prohlídka, zkušební jízda, podržení, záloha, podpis dokumentu. U každé domluvy je vidět, kdo ji sjednal a kdy. | M | PZ, O6 | potvrzeno | |
| F11 | Podržení má individuálně sjednanou dobu platnosti. | M | O6 | potvrzeno | |
| F12 | Vozidlo může mít více zájemců v pořadí. Platnou rezervaci má vždy jen jeden, takže dva obchodníci nemohou slíbit stejné vozidlo. | M | PZ, O7 | potvrzeno | Vztah mezi podržením, zálohou a rezervací řeší přiřazený obchodník (zákazník mu říká obchodní zástupce, viz slovník). |
| F13 | Po vypršení **podržení**, tedy rezervace bez zaplacené zálohy, systém upozorní obchodníka a nabídne vozidlo dalšímu zájemci v pořadí. | M | O7, CR-01, CR-01/8 | potvrzeno | Přiřazený obchodník další upozornění řeší. Zúženo změnou CR-01. Podle odpovědi CR-01/8 je *podržení* rezervace sjednaná „jen na slovo“, tedy bez zálohy; pro rezervaci se zaplacenou nevypořádanou zálohou platí F30–F33 a F35. |
| F14 | Zkušební jízda eviduje datum, čas, vozidlo a údaje z osobního dokladu zákazníka: jméno, příjmení, číslo dokladu. Také nutno evidovat kontakt na zákazníka. Jízdy jsou vidět v kalendáři. | M | O8, O14 | potvrzeno | |
| F30 | Vyprší-li sjednaná doba rezervace, u které je zaevidována zaplacená a dosud nevypořádaná záloha, systém rezervaci neukončí, vozidlo neuvolní a nenabídne ho dalšímu zájemci jako dostupné. Rezervace přejde do stavu *k dořešení*, vozidlo zůstává ve stavu *Rezervováno*. Zájemci v pořadí čekají beze změny a systém je o stavu k dořešení neinformuje. | M | CR-01, CR-01/7 | potvrzeno | Stav *k dořešení* je stav rezervace, ne vozidla. Nový stav vozidla se nezavádí. Doba, po kterou smí rezervace v tomto stavu zůstat, je v F35. |
| F31 | Systém upozorní obchodníka, který rezervaci sjednal, a vede rezervaci ve stavu *k dořešení* v přehledu případů k dořešení, dokud o ní není rozhodnuto podle F32. | M | CR-01 | potvrzeno | Připomínání a lhůtu pro dořešení určuje F35. |
| F32 | O prodloužení nebo zrušení rezervace ve stavu *k dořešení* rozhoduje majitel nebo seniorní obchodník. Rozhodnutí se zaznamená včetně druhu, autora a času. | M | CR-01 | potvrzeno | Záznam autora a času plyne z F29. |
| F33 | Zrušení rezervace zálohu nevrací ani nemění. Vypořádání zálohy je samostatný úkon **seniorního obchodníka** a může skončit započtením do kupní ceny, vrácením zájemci, nebo propadnutím; **vrácení smí provést jen majitel**. Původní údaje o úhradě zůstávají zachovány a u vypořádání je vidět, kdo ho provedl, kdy a jakým způsobem. | M | CR-01, CR-01/1, CR-01/2 | potvrzeno | Zda se u vypořádání eviduje důvod (OT25) a zda majitel vrácení provede, nebo jen schválí (OT26), zákazník neuvedl. |
| F34 | U zálohy se eviduje, zda je zaplacená a zda už byla vypořádaná, a její vazba na konkrétní rezervaci. Za **zaplacenou** se považuje záloha, ke které je zaevidovaná zálohová faktura s potvrzením o přijetí platby. U jedné rezervace je nejvýše jedna záloha. | M | CR-01, CR-01/4, CR-01/6, Tým | potvrzeno | Požadavek vznikl jako nutná podmínka pro F30–F33; podmínku „zaplacená“ i jedinou zálohu u rezervace zákazník potvrdil. Zálohová faktura je účetní doklad, navazuje proto na F26. |
| F35 | Rezervace ve stavu *k dořešení* se připomíná jednou týdně. Nejpozději do 30 dní od uplynutí platnosti musí být vyřešena; po marném uplynutí lhůty záloha propadá a vozidlo se uvolní do prodeje. | M | CR-01/3 | potvrzeno | Zda propadnutí provede systém sám, nebo ho zaznamená seniorní obchodník, zákazník neurčil (OT23). Právní oporu propadnutí je nutné ověřit (OT24, L9). |

Požadavky **F30–F34** pocházejí ze změny zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), o jejímž zapracování zákazník zatím nerozhodl. Zapsány jsou proto, že [README](../README.md) určuje zpracovat změnu v jedné větvi a rozdíl v jejím pull requestu použít jako podklad pro [analýzu dopadu](../06-zmeny/analyza-dopadu-cr-01.md). Stav *potvrzeno* u F30–F32 znamená, že zákazník tak formuloval svůj požadavek, nikoli že změnu schválil k realizaci.

### 2.4 Inzerce a veřejná nabídka

| ID | Požadavek | Pri. | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- | --- |
| F15 | Systém obsahuje veřejnou webovou nabídku s cenou, popisem, technickým stavem a fotografiemi. | M | O10 | potvrzeno | |
| F16 | Ve veřejné nabídce jsou jen vozidla připravená k prodeji. Rezervovaná vozidla jsou označena a prodaná se automaticky skryjí. | M | PZ, O10 | částečně | Skrytí prodaných vychází z PZ. Označení rezervovaných navrhl tým. |
| F17 | Zákazník může přes web poslat dotaz nebo si domluvit prohlídku. Obchodník termín potvrzuje. | M | O10 | potvrzeno | |
| F18 | U komisních vozidel nabídka uvádí, že jde o komisní prodej. | M | Tým (L4) | potvrzeno | Zákazník je informován už při nabídce na webu. |
| F19 | U vozidla je přehled, kde všude je inzerováno (web, noviny, plakáty) a od kdy, včetně připomínky ke stažení inzerátu po prodeji. | S | PZ, O9 | potvrzeno | |

### 2.5 Komunikace se zákazníky

| ID | Požadavek | Pri. | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- | --- |
| F20 | Systém zobrazuje e-maily z firemní schránky a umožňuje je přiřadit k zákazníkovi a vozidlu. | S | O11 | potvrzeno | |
| F21 | U zákazníka je vidět celá historie: zájem, domluvy, nákup, doklady a poprodejní kontakty. | M | PZ, O14 | potvrzeno | Zákazníci mají kontakty co jim předá jejich konkrétní obchodník a také mají přístup ke kontaktům na firmu ze stránek. |

### 2.6 Prodej, doklady a platby

| ID | Požadavek | Pri. | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- | --- |
| F22 | Systém generuje kupní smlouvu a předávací protokol z údajů o vozidle a zákazníkovi. | M | PZ, O12 | potvrzeno | |
| F23 | Před předáním systém zkontroluje kontrolní seznam: podepsaná smlouva, technický průkaz, plná moc u komise, zaplaceno, identifikace zákazníka. Bez splnění nelze vozidlo označit jako předané. | M | PZ, O12 | potvrzeno | |
| F24 | Eviduje se platba převodem, kartou, hotovostí a úvěrem včetně zálohy. | M | O6, O13, O26 | částečně | Možná je platba vším zmíněným. Toto je vždy pravda nad jiné rozporné informace. (asi třeba ještě vyčistit požadavky od sporných informací) Stav zálohy a její vypořádání řeší F34 a F33. |
| F25 | Slevu může zadat jen seniorní obchodník nebo majitel. Každá sleva se zaznamená. | M | PZ, O2, O16 | potvrzeno | Limit výše slevy zákazník neuvedl. |
| F26 | Systém je napojen na účetní systém klienta. | M | O13 | potvrzeno | Ano. Systém Pohoda. |

### 2.7 Upozornění, přehledy a historie

| ID | Požadavek | Pri. | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- | --- |
| F27 | Upozornění na končící rezervace, nevyřízené doklady před předáním, neprovedený přepis a dlouho neprodaná vozidla. | M | O15 | potvrzeno | Kdy je vozidlo „dlouho neprodané“, zákazník neurčil. Upozornění na vypršelou rezervaci se zálohou k dořešení přidává F31. |
| F28 | Přehledy prodejů, marží a výkonu obchodníků. | S | O15 | potvrzeno | |
| F29 | Systém zaznamenává, kdo a kdy změnil údaje u vozidla (zejména cenu, stav a slevu). | M | O16 | potvrzeno | |

### 2.8 Oprávnění rolí

Oprávnění jednotlivých rolí jsou v tabulce v kap. 3 zadání v1.0 a v katalogu nemají vlastní ID. Promítají se do F7, F8, F9, F25, N6 a N7.

- Majitel, seniorní obchodník a obchodník: **potvrzeno** (O1, O2, O3, O5).
- Účetní, pracovník přípravy a správa uživatelů: **předpoklad** (OT1).
- Jak se zaměstnanec stane seniorním obchodníkem: zodpovězeno, rozhoduje majitel (OT2).
- Vypořádání zálohy podle F33: vypořádává **seniorní obchodník**, vrácení zálohy smí provést jen **majitel** (CR-01/1, CR-01/2). Zda majitel vrácení provede, nebo jen schválí, je **otevřeno** (OT26).

## 3. Nefunkční požadavky

| ID | Oblast | Požadavek | Pri. | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- | --- | --- |
| N1 | Platforma | Webová aplikace dostupná odkudkoli přes prohlížeč, použitelná na počítači, tabletu i telefonu. | M | O17 | potvrzeno | Tablet může být hotov později. Optimalizace vzhledu mohou být později. |
| N2 | Dostupnost | Výpadek v pracovní době nejvýše 1 pracovní den. | M | O18 | potvrzeno | |
| N3 | Zálohování | Denní záloha dat, ztráta dat nejvýše za 1 den. | M | O18, Tým | potvrzeno | |
| N4 | Objem dat | Systém zvládne alespoň 300 vozidel v nabídce, 30 prodejů měsíčně a růst bez nutnosti přestavby. | M | O19 | potvrzeno | |
| N5 | Rychlost | Zjištění, zda je vozidlo volné, a založení rezervace zvládne obchodník během 5 minut i s potvrzením pro zákazníka. | M | PZ | potvrzeno | Potvrzení rezervace pro zákazníka do 5 minut. Není ovšem třeba specifikovat počet kliknutí. |
| N6 | Přihlášení | Každý zaměstnanec má vlastní účet (e-mail a heslo). Po odchodu zaměstnance lze účet okamžitě zablokovat. | M | O20 | potvrzeno | |
| N7 | Oprávnění | Nákupní ceny, náklady a marže nejsou dostupné rolím ani veřejné nabídce, které je vidět nemají. | M | PZ, O2 | potvrzeno | |
| N8 | Uživatelé | Současný provoz 10 zaměstnanců, s rezervou pro růst. | M | O1, O19 | potvrzeno | |
| N9 | Přechod | Data ze současné tabulky přepíší zaměstnanci ručně, systém k tomu musí nabízet rychlé zakládání vozidel. | M | O25 | částečně | Rychlé zakládání doplnil tým. |

## 4. Legislativní požadavky

Legislativní požadavky doplnil tým z veřejných zdrojů uvedených v kap. 6 zadání v1.0. Zákazník je zatím nepotvrdil a nejde o právní posouzení.

| ID | Oblast | Požadavek | Pri. | Zdroj | Stav | Poznámka |
| --- | --- | --- | --- | --- | --- | --- |
| L1 | Platby v hotovosti | Klient přijímá hotovost do 100 000 Kč. Systém nedovolí zaevidovat hotovostní platbu nad tento interní limit (zákonný limit je 270 000 Kč za den). | M | O26, Tým | potvrzeno | Limit potvrdil zákazník. Rozpor není. Druhy plateb podle F24. |
| L2 | AML – identifikace | Klient zprostředkovává úvěry, je tedy povinnou osobou podle AML zákona. U prodeje na úvěr a u podezřelých obchodů systém vyžaduje identifikaci zákazníka z dokladu totožnosti, jinak prodej nelze dokončit. Jako podezřelý obchod se bere jakýkoli prvotní obchod, který není prověřen obchodníkem nebo majitelem. | M | O26, Tým | potvrzeno | |
| L3 | AML – archivace | Údaje a doklady o identifikovaných zákaznících a obchodech se uchovávají 2 let a nelze je předčasně smazat. | M | Tým | potvrzeno | Původně předpoklad na 10 let. |
| L4 | Komisní prodej | Informace o komisním prodeji a vlastníkovi vozidla musí být uvedena v nabídce a na vozidle, ne až při prohlídce. Systém ji zobrazí ve veřejné nabídce i na tisknutelném štítku za sklo. | M | O27, Tým | potvrzeno | V rozporu s O27 (OT4) již není. |
| L5 | Záruka | Klient uvedl záruku 2 měsíce na ojetá vozidla. Spotřebitel má ze zákona právo z vad 24 měsíců, u použitého zboží lze smluvně zkrátit nejvýše na 12 měsíců. Systém eviduje záruční lhůtu u každého prodeje a hlídá její konec. Navíc 1 měsíc na motor a karoserii a půl roku na skryté vady. | M | O28, Tým | částečně | V rozporu s O28 (OT5). Lhůtu 12 měsíců ověřit v občanském zákoníku. |
| L6 | Stav vozidla | Předávací protokol obsahuje technický stav, stav tachometru a odkaz na doklad z STK. | M | O28, Tým | potvrzeno | |
| L7 | Přepis | Přepis v registru vozidel musí proběhnout do 10 pracovních dnů. Přepis vyřizují zaměstnanci klienta, systém hlídá termín a upozorní na neprovedený přepis. | M | O15, O29, Tým | potvrzeno | |
| L8 | Ochrana osobních údajů | Ukládají se jen nezbytné údaje (jméno, adresa, údaje z dokladu). Po uplynutí doby uchování systém umožní údaje anonymizovat, s výjimkou údajů podle L3. Zodpovědnou osobou za GDPR je pověřený zaměstnanec klienta. Doby uchování se řídí zákonými dobami legitimate use a GDPR. | M | O14, O20, Tým | potvrzeno | |
| L9 | Propadnutí zálohy | Propadnutí zálohy po marném uplynutí lhůty podle F35 musí mít oporu v ujednání se zájemcem. Systém u rezervace eviduje, na základě čeho může záloha propadnout, a uchovává doklad, který zájemce odsouhlasil. | M | Tým | **otevřeno** | Doplnil tým po odpovědi CR-01/3, nejde o právní posouzení. Záloha je obecně vratná, pokud se strany nedohodnou jinak; vůči spotřebiteli je propadnutí bez takového ujednání sporné. Dokud se nevyjasní OT24, podle tohoto požadavku se nenavrhuje. |

## 5. Akceptační kritéria

Kritéria jsou ke všem požadavkům s prioritou **M**. Požadavky s prioritou S (F19, F20, F28) je dostanou, až se rozhodne, které z nich se budou dělat.

Pravidla:

- Kritérium je napsané tak, aby podle něj šlo rozhodnout **ano, nebo ne**. Formulace jako „rychle“ nebo „přehledně“ se nepoužívají.
- Kritérium nedomýšlí, co zákazník neřekl. Tam, kde by muselo, je místo něj otevřená otázka — viz kapitola 5.9.
- Odkazuje se na ně ve tvaru `F1/2`, tedy druhé kritérium požadavku F1.
- Po sepsání scénářů případů užití se kritéria doplňují podle toho, co ze scénářů vyplynulo (#14).

Ve verzi 0.5 přibyla tato kritéria přímo ze scénářů klíčových UC. Slouží i jako podklad pro matici trasovatelnosti (#28):

| Kritérium | Scénář, ze kterého vyplynulo |
| --- | --- |
| F7/4 | [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) E2 — přechod do nabídky s neschválenou cenou |
| F16/4, F29/4 | [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md) kap. 4 — přechody stavů a jejich záznam |
| F10/4 | [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) E2 — domluva bez druhu |
| F14/4 | [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md) E3 — jízda bez údajů z dokladu |
| F11/3 | [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) E3 — platnost v minulosti |
| F12/4 | [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) E1 — souběžný pokus dvou obchodníků |
| F13/3 | [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) A5 — další zájemce v pořadí |
| F8/4, F9/3, F22/3 | [UC19](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) E19.2, E19.3, E19.6 |
| F23/4 | [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) E23.3 — nedoložená platba |

Ve verzi 0.6 přibyla kritéria ke změně [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md):

| Kritérium | Scénář, ze kterého vyplynulo |
| --- | --- |
| F13/2 (upraveno), F30/1–3 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) hlavní scénář a A12.1 — větvení podle zálohy |
| F31/1–3 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) A12.1 kroky 3 a 4 — upozornění a přehled k dořešení |
| F32/1–4 | [UC29](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) a A12.2, A12.3 — rozhodnutí o prodloužení nebo zrušení |
| F33/1–4 | [UC30](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) a E12.3 — samostatné vypořádání zálohy |
| F34/1–3 | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) hlavní scénář krok 2 a E12.4 — rozpoznání nevypořádané zálohy |

### 5.1 Evidence vozidel

| ID | # | Akceptační kritérium |
| --- | --- | --- |
| F1 | 1 | Vozidlo nelze uložit bez vyplněného VIN. |
| F1 | 2 | Vozidlo s VIN, které už v evidenci existuje, systém odmítne uložit. |
| F1 | 3 | Vozidlo lze uložit i bez SPZ. |
| F1 | 4 | U vozidla lze zaznamenat výkupní cenu a hrubý technický stav. |
| F2 | 1 | Vozidlo lze uložit ve stavu Evidováno, aniž by bylo na ploše. |
| F2 | 2 | K vozidlu ve stavu Evidováno lze nahrát fotografie. |
| F3 | 1 | K vozidlu lze přiložit soubor a určit jeho typ: technický průkaz, smlouva, protokol STK. |
| F3 | 2 | Přiložený soubor lze otevřít a stáhnout. |
| F4 | 1 | K vozidlu lze přidat náklad s částkou, datem a druhem (oprava, převoz, příprava). |
| F4 | 2 | Po přidání nákladu se pořizovací cena přepočítá na součet výkupní ceny a všech nákladů. |
| F4 | 3 | U vozidla s prodejní cenou systém zobrazí marži. |
| F5 | 1 | Seznam vozidel lze filtrovat podle stavu, typu prodeje, značky, ceny a doby na ploše. |
| F5 | 2 | Filtry lze kombinovat a výsledek odpovídá všem zvoleným podmínkám zároveň. |

Způsob výpočtu marže u komisního prodeje není popsán (viz poznámka u F4), proto k F4 zatím není kritérium pro komisní vozidla. Filtry u F5 navrhl tým, zákazník je nepotvrdil.

### 5.2 Typy prodeje

| ID | # | Akceptační kritérium |
| --- | --- | --- |
| F6 | 1 | U vozidla je povinný typ prodeje: vlastní, komisní, nebo protiúčet. |
| F6 | 2 | Typ prodeje je vidět v seznamu vozidel bez nutnosti otevřít detail. |
| F7 | 1 | Výkupní cenu může zadat obchodník nebo majitel. |
| F7 | 2 | Vozidlo s neschválenou výkupní cenou nelze zveřejnit ve veřejné nabídce. |
| F7 | 3 | U schválení výkupní ceny je vidět, kdo ji schválil a kdy. |
| F7 | 4 | Přechod vozidla do stavu *Připraveno k prodeji* systém odmítne, dokud není výkupní cena schválena. |
| F8 | 1 | U komisního vozidla jsou povinné komitent a minimální prodejní cena. |
| F8 | 2 | Prodej komisního vozidla za cenu nižší než minimální prodejní cena systém odmítne. |
| F8 | 3 | Ke komisnímu vozidlu lze přiložit plnou moc. |
| F9 | 1 | Cenu vozidla přijatého na protiúčet lze uložit až po schválení majitelem nebo seniorním obchodníkem. |
| F8 | 4 | Prodej komisního vozidla nelze dokončit, dokud u vozidla není přiložena plná moc. |
| F9 | 2 | Vozidlo přijaté na protiúčet vznikne jako nové vozidlo s odkazem na prodej, při kterém bylo přijato. |
| F9 | 3 | Vozidlo přijaté na protiúčet nelze založit, dokud není jeho cena schválena majitelem nebo seniorním obchodníkem. |

Pravidlo u F7/2 a blokaci u F8/2 odvodil tým, zákazník je nepotvrdil. Napojení podle F9/2 je rovněž návrh týmu.

### 5.3 Zájemci, rezervace a zkušební jízdy

| ID | # | Akceptační kritérium |
| --- | --- | --- |
| F10 | 1 | K vozidlu lze přidat zájemce. |
| F10 | 2 | K zájemci lze zapsat domluvu typu prohlídka, zkušební jízda, podržení, záloha nebo podpis dokumentu. |
| F10 | 3 | U každé domluvy je vidět, kdo ji sjednal a kdy. |
| F10 | 4 | Domluvu nelze uložit bez zvoleného druhu. |
| F11 | 1 | Při vytvoření podržení se zadává doba jeho platnosti. |
| F11 | 2 | Doba platnosti se nastavuje pro každé podržení zvlášť, není pevně daná. |
| F11 | 3 | Podržení s dobou platnosti, která už uplynula, systém odmítne uložit. |
| F12 | 1 | Vytvoření druhé platné rezervace téhož vozidla systém odmítne. |
| F12 | 2 | K rezervovanému vozidlu lze přidat dalšího zájemce do pořadí. |
| F12 | 3 | Pořadí zájemců je vidět u vozidla včetně toho, kdo je na řadě. |
| F12 | 4 | Při souběžném pokusu dvou obchodníků o podržení téhož vozidla uspěje nejvýše jeden z nich; druhý dostane zprávu o konfliktu a aktuální stav vozidla. |
| F13 | 1 | Po uplynutí doby podržení systém upozorní obchodníka, který ho sjednal. |
| F13 | 2 | Po uplynutí doby podržení, u kterého není zaplacená nevypořádaná záloha, přestane být vozidlo rezervované a je nabídnuto dalšímu zájemci v pořadí. |
| F13 | 3 | Nabídnutím vozidla dalšímu zájemci v pořadí nevzniká nová rezervace automaticky; vzniká až novým podržením podle F11. |
| F14 | 1 | U zkušební jízdy jsou povinné datum, čas a vozidlo. |
| F14 | 2 | U zkušební jízdy se evidují údaje z osobního dokladu zákazníka. |
| F14 | 3 | Naplánované zkušební jízdy jsou vidět v kalendáři. |
| F14 | 4 | Zkušební jízdu nelze uložit bez data, času a údajů z osobního dokladu. |
| F30 | 1 | Po uplynutí platnosti rezervace, u které je zaevidovaná zaplacená a dosud nevypořádaná záloha, systém rezervaci sám neukončí a vozidlo ponechá ve stavu *Rezervováno*. |
| F30 | 2 | Takové vozidlo systém nenabídne dalšímu zájemci v pořadí a ve veřejné nabídce ho neoznačí jako dostupné. |
| F30 | 3 | Rezervace ve stavu *k dořešení* brání vzniku jiné rezervace téhož vozidla stejně jako platná rezervace. |
| F31 | 1 | Při uplynutí platnosti rezervace se zaplacenou nevypořádanou zálohou systém upozorní obchodníka, který rezervaci sjednal. |
| F31 | 2 | Rezervace ve stavu *k dořešení* je vidět v přehledu případů k dořešení, dokud o ní není rozhodnuto podle F32. |
| F31 | 3 | U každého případu v přehledu je vidět vozidlo, zájemce, datum uplynutí platnosti a částka nevypořádané zálohy. |
| F32 | 1 | Prodloužit nebo zrušit rezervaci ve stavu *k dořešení* může jen majitel nebo seniorní obchodník. |
| F32 | 2 | Uživateli bez těchto rolí systém možnost prodloužení ani zrušení nenabídne. |
| F32 | 3 | U rozhodnutí je vidět, kdo ho učinil, kdy a zda šlo o prodloužení, nebo o zrušení. |
| F32 | 4 | Po prodloužení má rezervace novou sjednanou dobu platnosti a vrací se do stavu *platná*. |
| F33 | 1 | Zrušením rezervace se záloha nevrací ani nemění; její stav zůstává *nevypořádaná*. |
| F33 | 2 | Částka, datum a způsob úhrady zálohy zůstávají po zrušení rezervace beze změny. |
| F33 | 3 | Vypořádání zálohy je samostatný úkon; systém ho neprovede spolu se zrušením rezervace. |
| F33 | 4 | U vypořádané zálohy je vidět, kdo ji vypořádal, kdy a jakým způsobem. |
| F33 | 5 | Vypořádání lze zaznamenat jako započtení do kupní ceny, vrácení zájemci, nebo propadnutí. |
| F33 | 6 | Vrácení zálohy zájemci může zaznamenat jen majitel; seniorní obchodník má dostupné jen započtení a propadnutí. |
| F34 | 1 | U zálohy je vidět, zda je zaplacená a zda už byla vypořádaná. |
| F34 | 2 | Záloha je vedená u konkrétní rezervace, vozidla a zájemce. |
| F34 | 3 | Systém u vozidla rozpozná rezervaci se zaplacenou nevypořádanou zálohou bez ručního dohledávání. |
| F34 | 4 | Záloha bez zaevidované zálohové faktury s potvrzením o přijetí platby se nepovažuje za zaplacenou; rezervace se po vypršení řídí F13. |
| F35 | 1 | Dokud je rezervace ve stavu *k dořešení*, systém případ připomíná jednou týdně. |
| F35 | 2 | U případu k dořešení je vidět, kolik dní z třicetidenní lhůty zbývá. |
| F35 | 3 | Po marném uplynutí 30 dní od uplynutí platnosti rezervace je záloha vedena jako propadlá a vozidlo se uvolní do prodeje. |

Kritéria **F30–F35** pocházejí ze změny [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), z [odpovědí zákazníka](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) a ze scénářů [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md). Po odpovědích šlo doplnit to, co ve verzi 0.5 chybělo: způsoby vypořádání a oprávnění k nim (F33/5, F33/6), podmínku zaplacené zálohy (F34/4) a lhůtu s připomínáním (F35/1–3). Otevřené zůstává jediné: **F35/3 neurčuje, kdo propadnutí provede** — zda systém sám, nebo seniorní obchodník (OT23) — a kritérium je proto psané jako výsledný stav, ne jako akce. Prodloužení podle F32/4 nemá určenou délku, protože ji zákazník nechává na dohodě. Legislativní **L9 kritérium nemá**, viz kapitola 5.9.

Odpověď na OT12 určuje, že vztah podržení, zálohy a rezervace řeší přiřazený obchodník — zákazník mu v odpovědi říká „obchodní zástupce“, kap. 3 zadání takovou roli nemá a slovník ji proto nezavádí. Je to odpověď o odpovědnosti osoby, ne o chování systému, proto kritéria F12 a F13 popisují jen to, co zákazník potvrdil, a pracují s pojmem jediného platného závazku. Kritéria F11/3, F12/4 a F13/3 vyplynula ze scénářů [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md); F12/4 pokrývá hlavní riziko dvojího příslibu. Rozsah údajů podle F14/2 upřesnila odpověď na OT7: číslo řidičského průkazu se eviduje jen u zkušebních jízd. Kalendář podle F14/3 navrhl tým.

### 5.4 Inzerce a veřejná nabídka

| ID | # | Akceptační kritérium |
| --- | --- | --- |
| F15 | 1 | Vozidlo ve veřejné nabídce zobrazuje cenu, popis, technický stav a alespoň jednu fotografii. |
| F15 | 2 | Veřejná nabídka je dostupná bez přihlášení. |
| F16 | 1 | Ve veřejné nabídce jsou jen vozidla ve stavu Připraveno k prodeji a Rezervováno. |
| F16 | 2 | Rezervované vozidlo je ve veřejné nabídce označené jako rezervované. |
| F16 | 3 | Vozidlo ve stavu Prodáno se ve veřejné nabídce nezobrazí. |
| F16 | 4 | Vozidlo ve stavu Staženo z prodeje se ve veřejné nabídce nezobrazí. |
| F17 | 1 | Zákazník může z veřejné nabídky odeslat dotaz ke konkrétnímu vozidlu bez přihlášení. |
| F17 | 2 | Zákazník může požádat o termín prohlídky. |
| F17 | 3 | Žádost o prohlídku se zobrazí obchodníkovi, který ji potvrdí nebo odmítne. |

| F18 | 1 | U komisního vozidla veřejná nabídka uvádí, že jde o komisní prodej, a kdo je vlastníkem vozidla. |
| F18 | 2 | Tutéž informaci lze vytisknout na štítek za sklo vozidla. |

Označení rezervovaných vozidel podle F16/2, potvrzování termínu podle F17/3 a tisk štítku podle F18/2 navrhl tým. Kritéria k F18 šlo napsat po odpovědi zákazníka na OT4 („zákazník musí vědět dopředu“), která zároveň potvrdila L4.

### 5.5 Komunikace a historie zákazníka

| ID | # | Akceptační kritérium |
| --- | --- | --- |
| F21 | 1 | U zákazníka je vidět seznam vozidel, o která projevil zájem, a všech jeho domluv. |
| F21 | 2 | U zákazníka je vidět seznam jeho nákupů a dokladů k nim. |
| F21 | 3 | Záznamy v historii jsou seřazené podle data. |

Co přesně patří mezi poprodejní kontakty, zákazník nezodpověděl (O14), proto k nim kritérium zatím není.

### 5.6 Prodej, doklady a platby

| ID | # | Akceptační kritérium |
| --- | --- | --- |
| F22 | 1 | Systém vygeneruje kupní smlouvu předvyplněnou údaji o vozidle a zákazníkovi. |
| F22 | 2 | Systém vygeneruje předávací protokol obsahující technický stav, stav tachometru a odkaz na doklad z STK. |
| F22 | 3 | Kupní smlouvu nelze vygenerovat, dokud není vyplněná identifikace zákazníka. |
| F23 | 1 | Vozidlo nelze označit jako Předáno, dokud nejsou splněné všechny položky kontrolního seznamu. |
| F23 | 2 | U komisního vozidla obsahuje kontrolní seznam i plnou moc. |
| F23 | 3 | U každé splněné položky je vidět, kdo ji potvrdil a kdy. |
| F23 | 4 | Dokud není splněná položka „zaplaceno“, vozidlo nelze označit jako Předáno. Podepsaná smlouva tím nepozbývá platnosti. |
| F25 | 1 | Pole pro zadání slevy je přístupné jen seniornímu obchodníkovi a majiteli. |
| F25 | 2 | U každé slevy je vidět, kdo ji zadal, kdy a v jaké výši. |
| F26 | 1 | Systém umožní předat údaje o uzavřeném prodeji do účetního systému klienta. |

| F24 | 1 | U prodeje lze zaevidovat platbu převodem, kartou, hotovostí i úvěrem. |
| F24 | 2 | U prodeje lze zaevidovat zálohu přijatou před podpisem smlouvy. |
| F24 | 3 | Hotovostní platbu vyšší než 100 000 Kč systém odmítne zaevidovat. |

Výši slevy zákazník neomezil, proto k F25 není kritérium na limit. Rozsah a formát údajů u F26/1 upřesnila odpověď na OT6: účetní systém Pohoda, předávají se všechny faktury. Kritéria k F24 šlo napsat po odpovědi na OT3 („platba všude kartou i hotovost i úvěr“); F24/3 vychází z interního limitu potvrzeného v L1.

### 5.7 Upozornění, přehledy a historie

| ID | # | Akceptační kritérium |
| --- | --- | --- |
| F27 | 1 | Systém upozorní na rezervaci, jejíž platnost končí. |
| F27 | 2 | Systém upozorní na vozidlo ve stavu Prodáno s nesplněnými položkami kontrolního seznamu. |
| F27 | 3 | Systém upozorní na prodej, u kterého neproběhl přepis ve lhůtě podle L7. |
| F29 | 1 | U vozidla je historie změn ceny, stavu a slevy. |
| F29 | 2 | U každé změny je vidět, kdo ji provedl, kdy, a jaká byla původní a nová hodnota. |
| F29 | 3 | Záznam v historii změn nelze smazat ani upravit. |
| F29 | 4 | U každé změny stavu vozidla je vidět, kdo ji provedl a kdy. |

Kdy je vozidlo „dlouho neprodané“, zákazník neurčil, proto k této části F27 kritérium zatím není.

### 5.8 Nefunkční a legislativní požadavky

| ID | # | Akceptační kritérium |
| --- | --- | --- |
| N1 | 1 | Aplikace je použitelná v běžném prohlížeči bez instalace dalšího softwaru. |
| N1 | 2 | Všechny ovládací prvky jsou použitelné na šířce obrazovky telefonu. |
| N2 | 1 | Výpadek v pracovní době netrvá déle než 1 pracovní den. |
| N3 | 1 | Záloha dat probíhá alespoň jednou denně. |
| N3 | 2 | Ze zálohy lze obnovit stav, který není starší než 1 den. |
| N4 | 1 | Systém funguje při 300 vozidlech v nabídce. |
| N4 | 2 | Systém zvládne 30 prodejů měsíčně bez zásahu do nastavení. |
| N5 | 1 | Od otevření detailu vozidla po uložení podržení a odeslání potvrzení zákazníkovi uplyne nejvýše 5 minut. |
| N6 | 1 | Každý zaměstnanec se přihlašuje vlastním účtem s e-mailem a heslem. |
| N6 | 2 | Zablokovaný účet se nepřihlásí. |
| N7 | 1 | Role, která nemá vidět nákupní ceny, náklady a marži, je nevidí v detailu, v seznamu ani v exportu. |
| N7 | 2 | Veřejná nabídka neobsahuje nákupní cenu, náklady ani marži. |
| N8 | 1 | Systém umožní současnou práci 10 zaměstnanců. |
| N9 | 1 | Vozidlo lze založit vyplněním VIN, výkupní ceny a stavu, ostatní údaje lze doplnit později. |
| L2 | 1 | Prodej na úvěr nelze dokončit bez vyplněné identifikace zákazníka z dokladu totožnosti. |
| L1 | 1 | Hotovostní platbu vyšší než 100 000 Kč systém odmítne zaevidovat. |
| L3 | 1 | Údaje a doklady o identifikovaném zákazníkovi nelze smazat dříve, než uplyne archivační lhůta uvedená v L3. |
| L4 | 1 | U komisního vozidla je informace o komisním prodeji a vlastníkovi vidět ve veřejné nabídce. |
| L4 | 2 | Tutéž informaci lze vytisknout na štítek za sklo vozidla. |
| L6 | 1 | Předávací protokol nelze vygenerovat bez technického stavu, stavu tachometru a odkazu na doklad z STK. |
| L7 | 1 | U prodeje se eviduje datum provedení přepisu. |
| L7 | 2 | Systém upozorní, pokud přepis neproběhl do 10 pracovních dnů od předání. |
| L8 | 1 | Po uplynutí doby uchování lze údaje zákazníka anonymizovat. |
| L8 | 2 | Anonymizace se nevztahuje na údaje, které je nutné uchovat podle L3. |

Mobilní použitelnost podle N1/2, zálohování podle N3 a rychlé zakládání podle N9/1 doplnil tým. Dobu uchování u L8/1 upřesnila odpověď na OT8 jen rámcově (oprávněný zájem, žádost o smazání, GDPR), konkrétní lhůta určena není. Kdo posuzuje podezřelý obchod podle L2, stále není určeno.

Kritéria k **N5, L1 a L4** šlo napsat po odpovědích zákazníka na OT9, OT3 a OT4. Hranici 5 minut v N5/1 potvrdil zákazník v odpovědi na OT9; počet kliknutí vědomě neurčuje. Kritérium **L3/1 je opraveno**: dříve uvádělo 10 let, zatímco text požadavku L3 uvádí 2 roky. Konkrétní číslo je nahrazeno odkazem na lhůtu v požadavku a samotný rozpor je zapsán jako **OT14**. Požadavek **L5** kritérium stále nemá, viz kapitola 5.9.

### 5.9 Požadavky, ke kterým kritérium zatím nejde napsat

Kritérium by muselo rozhodnout něco, co zákazník nepotvrdil, nebo co si odporuje. Definice „hotovo“ v takovém případě vyžaduje otevřenou otázku, ne domyšlený detail.

| ID | Co chybí | Otevřená otázka |
| --- | --- | --- |
| L5 | Délka záruční lhůty. Zákazník uvádí 2 měsíce u ojetých a v odpovědi na OT5 navíc 1 měsíc na motor a karoserii a půl roku na skryté vady. Zákon dává spotřebiteli 24 měsíců, u použitého zboží lze smluvně zkrátit nejvýše na 12. Kritérium by muselo jednu z těchto lhůt zvolit. | OT5 |
| L9 | Na čem propadnutí zálohy po 30 dnech stojí právně. Zákazník propadnutí potvrdil (CR-01/3), ale neřekl, zda ho má zájemce předem odsouhlasené. Kritérium by muselo určit, jaký doklad systém vyžaduje. | OT24 |

**Vyřešeno ve verzi 0.5.** Pět požadavků, které tu byly ve verzi 0.4, kritérium dostalo, protože zákazník mezitím odpověděl:

| ID | Co odpověď přinesla | Nová kritéria |
| --- | --- | --- |
| F18, L4 | OT4: „Zákazník musí vědět dopředu.“ Informace o komisi patří do nabídky, ne až na prohlídku. | F18/1, F18/2, L4/1, L4/2 |
| F24, L1 | OT3: „Platba všude kartou i hotovost i úvěr.“ Odpovědi O13 a O26 se nevylučují, doplňují se; interní limit 100 000 Kč na hotovost platí. | F24/1–3, L1/1 |
| N5 | OT9: hranice 5 minut je nutná, počet kliknutí se neurčuje. | N5/1 |

U L5 rozpor trvá, proto jako jediný zůstává bez kritéria. Scénář [UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) záruční lhůtu proto neurčuje a pouze eviduje, že běží.

## 6. Otevřené otázky

Navazují na kap. 9 zadání v1.0. Po odpovědi zákazníka se přepíše stav dotčených požadavků a zvýší se verze katalogu.

| ID | Otázka | Dotčené požadavky | Odpověď |
| --- | --- | --- | --- |
| OT1 | Jaká oprávnění má pracovník přípravy a účetní a kdo spravuje uživatele? | kap. 2.8, N6, N7 | Majitel spravuje uživatele. Účetní ani pracovník přípravy toto nedělá. |
| OT2 | Kdo může být seniorní obchodník a jak se do této role zaměstnanec dostane? | F7, F9, F25 | O seniorním obchodníkovi rozhoduje majitel. |
| OT3 | Jakými způsoby zákazníci platí? Odpověď 13 uvádí převod a kartu, odpověď 26 hotovost do 100 000 Kč a úvěr. | F24, L1, L2 | Platba všude kartou i hotovost i úvěr. Podezření na bázi historie zákazníka (prvotní zákazník). |
| OT4 | Souhlasí klient s uváděním informace o komisním prodeji v nabídce a na vozidle? | F18, L4 | Zákazník musí vědět dopředu. |
| OT5 | Jakou záruku klient poskytuje? Prodává i nová vozidla (odpověď 28)? | L5 | Záruka 1 měsíc na motor a karoserii, elektro. 0.5 roku na skryté vady. |
| OT6 | Jaký účetní systém klient používá a jaké údaje se do něj mají předávat? | F26 | Systém: Pohoda. Na všechny faktury. | 
| OT7 | Eviduje se číslo řidičského průkazu u všech zákazníků, nebo jen u zkušebních jízd? | F14, L8 | Pouze u zkušebních jízd (majitelem může být i člověk bez řidičáku), eviduje se jméno + číslo průkazu a kontakt. |
| OT8 | Jak dlouho se mají uchovávat údaje o zákaznících, kteří nekoupili? | L8 | Po dobu oprávněného zájmu nebo žádosti o smazání údajů, nebo podle GDPR pokud data nesvěřil podle oprávněného zájmu. |
| OT9 | Jaká hranice je pro N5 přijatelná, např. kolik vteřin nebo kliknutí? | N5 | Netřeba počet kliknutí specifikovat - doba do 5 minut odepsání přijetí/reakce je ale nutná. |
| OT10 | Platí pro všechny nefunkční a legislativní požadavky priorita M? | N1–N9, L1–L8 | Nemusí být okamžitě podpora na tablet. |
| OT11 | Odpovídají stavy vozidla a přechody mezi nimi praxi autobazaru? Kdy se vozidlo stahuje z prodeje? | kap. 2.1, F16 | Stačí jak to je viz. F16. |
| OT12 | Jak spolu souvisí podržení, záloha a rezervace?  | F11, F12, F30, F34 | Auta mají přiřazeného obchodního zástupce, ten to vše řeší. **Částečně doplněno v CR-01:** záloha se eviduje *k rezervaci* a její stav určuje, co se s rezervací stane po vypršení. Vazba Záloha–Rezervace tím přestává být nevyjasněná. **Uzavřeno odpovědí CR-01/8:** „Podržení je jen na slovo bez zálohy.“ Podržení a rezervace jsou jedna věc; liší se tím, zda je u ní zaplacená záloha. Pojmy ve slovníku a třídy v modelu se podle toho sloučily. |
| OT13 | Kdo po vypršení podržení kontaktuje dalšího zájemce? | F13 | Obchodní zástupci spolu komunikují přes systém, v minimální verzi komunikace může probíhat mimo systém. |
| OT14 | Jak dlouho se archivují údaje a doklady o identifikovaných zákaznících podle AML? Text požadavku L3 uvádí 2 roky, původní akceptační kritérium L3/1 uvádělo 10 let. | L3, L8 | |
| OT15 | Kdo je „oprávněná osoba“, která smí vypořádat zálohu — účetní, majitel, seniorní obchodník, nebo obchodník? | F33, kap. 2.8, UC30 | Seniorní obchodník (CR-01/1). |
| OT16 | Jak může vypořádání zálohy skončit (započtení do kupní ceny, vrácení zájemci, propadnutí) a eviduje se důvod? | F33, F26 | Všechny tři varianty; vrátit může jen majitel (CR-01/2). Na evidenci důvodu zákazník neodpověděl — viz OT25. |
| OT17 | Uvolní se vozidlo dalšímu zájemci hned po zrušení rezervace, nebo až po vypořádání zálohy? | F13, F33 | Hned (CR-01/5). |
| OT18 | Jak dlouho smí rezervace zůstat ve stavu *k dořešení* a co se stane, když nikdo nerozhodne? | F31, F32, F35 | 30 dní, po tu dobu připomínka jednou týdně; po marném uplynutí lhůty záloha propadá a vozidlo se uvolní do prodeje (CR-01/3). |
| OT19 | Co se považuje za „zaplacenou“ zálohu — stačí zaevidovaná domluva typu záloha, nebo se vyžaduje doklad o přijetí platby? | F24, F34 | Vyžaduje se potvrzení o přijetí platby, konkrétně zálohová faktura (CR-01/4). |
| OT20 | Platí postup podle F30–F33 i tehdy, je-li u rezervace více záloh nebo je-li záloha vypořádaná jen částečně? | F30, F33, F34 | Nestává se — u rezervace je nejvýše jedna záloha a vypořádává se celá (CR-01/6). |
| OT21 | Mají se zájemci v pořadí dozvědět, že vozidlo je ve stavu k dořešení, nebo čekají beze změny? | F12, F30 | Čekají dál, systém je neinformuje (CR-01/7). |
| OT22 | Jsou *podržení* a *rezervace* jeden pojem, který se liší jen tím, zda je u něj zaplacená záloha? V [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) je zákazník zaměňuje a případy rozlišuje jen podle zálohy. | F11, F12, F13, OT12 | Ano: „Podržení je jen na slovo bez zálohy“ (CR-01/8). **Uzavírá i OT12.** |
| OT23 | Je propadnutí zálohy po 30 dnech automatický úkon systému, nebo ho musí i tak zaznamenat seniorní obchodník? Odpověď CR-01/3 zní jako automatické propadnutí, ale [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) žádá, aby vypořádání provedla oprávněná osoba samostatně. | F33, F35 | |
| OT24 | Na čem propadnutí zálohy stojí právně? Je lhůta 30 dní a propadnutí součástí ujednání, které zájemce podepíše? | L9, F35 | |
| OT25 | Eviduje se u vypořádání zálohy důvod? Na tuto část otázky zákazník neodpověděl. | F33, F26 | |
| OT26 | Znamená „vrátit může jen majitel“, že majitel vrácení sám provede, nebo že ho jen schválí a provede seniorní obchodník? | F33, kap. 2.8 | |

Otázky **OT15–OT22** otevřela změna [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) a zákazník na ně [odpověděl](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) 26. 11. 2026. Odpověď na OT22 zároveň **uzavřela OT12**, otevřenou od týdne 4.

Otázky **OT23–OT26** vyplynuly z těchto odpovědí. Podstatné jsou OT23 (kdo provede propadnutí) a OT24 (právní opora propadnutí); OT25 a OT26 lze doplnit později bez zásahu do jádra. Pořadí podle naléhavosti je v [analýze dopadu](../06-zmeny/analyza-dopadu-cr-01.md), kapitola 6.

## 7. Souhrn

Stav k **7. 12. 2026**, tedy po zapracování změny zadání [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) a odpovědí k ní. Čísla jsou spočítaná z tabulek v kapitolách 2 až 4; při každé změně požadavků je nutné je přepočítat, jinak tabulka lže.

| Typ | Počet | M | S | potvrzeno | částečně | otevřeno |
| --- | --- | --- | --- | --- | --- | --- |
| Funkční | 35 | 32 | 3 | 33 | 2 | 0 |
| Nefunkční | 9 | 9 | 0 | 8 | 1 | 0 |
| Legislativní | 9 | 9 | 0 | 7 | 1 | 1 |
| **Celkem** | **53** | **50** | **3** | **48** | **4** | **1** |

Sloupec *předpoklad* z dřívější verze tabulky zmizel, protože po odpovědích zákazníka žádný požadavek v tomto stavu není. Zbývající nejistota je jmenovitě tahle:

| Stav | Požadavek | Co chybí |
| --- | --- | --- |
| částečně | F24 | Rozpor ve způsobech platby (OT3 proti O26) |
| částečně | F16 | Označení rezervovaných vozidel ve veřejné nabídce navrhl tým, zákazník ho nepotvrdil |
| částečně | N9 | Rychlé zakládání vozidel při přechodu ze současné tabulky doplnil tým |
| částečně | L5 | Délka záruční lhůty — zákazník uvádí 2 měsíce, zákon 24, u použitého zboží lze zkrátit na 12 (OT5) |
| **otevřeno** | **L9** | Právní opora propadnutí zálohy (OT24). Dokud se nevyjasní, podle L9 se nenavrhuje. |

Jediný požadavek ve stavu *otevřeno* je tedy **L9** a jediné dvě otázky, které blokují práci, jsou **OT23** a **OT24** — obě k propadnutí zálohy. Ostatní otevřené otázky z kapitoly 6 upřesňují, nikoli blokují.
