# Prezentace M2 — změna a konzistence

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.3 | 7. 12. 2026 | Jan Svoboda | U nálezu N7 doplněno, že karta #60 byla zrušena a nález zůstává zapsaný v kontrole před M1 (#79). Obsah podkladu se jinak nemění. |
| 0.2 | 7. 12. 2026 | Jan Svoboda | Nesrovnalost v kap. 6, kterou tahle prezentace našla, je mezitím opravená v [katalogu](../03-pozadavky/katalog-pozadavku.md) v0.9 — odstavec to teď říká. Zbytek prezentace se nemění. |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze podkladu pro obhajobu milníku M2 dne 10. 12. 2026 ([#29](https://github.com/Svoby25/is_autobazar/issues/29)). Připraveno s pomocí AI. Ověřeno tak, že každé číslo a každé ID v textu bylo dohledáno v souboru, ze kterého pochází: počty požadavků v kap. 7 [katalogu](../03-pozadavky/katalog-pozadavku.md), počty případů užití a tříd v kap. 3 a 4 [matice trasovatelnosti](../06-zmeny/matice-trasovatelnosti.md), rozsah zásahu v kap. 3 [analýzy dopadu](../06-zmeny/analyza-dopadu-cr-01.md) a stav oprav v kap. 7 [kontroly před M1](../01-rizeni/kontrola-pred-m1.md). Dvě místa, kde si zdroje odporují, jsou pojmenovaná v kap. 6, nikoli srovnaná potichu. Prezentace žádný artefakt nemění a není zdrojem pravdy. |

Tento dokument není sada slajdů. Je to podklad, podle kterého se u milníku mluví a ukazuje **přímo do souborů v repozitáři**. Každá kapitola končí řádkem *Ukázat*, který říká, co otevřít na plátně.

Milník M2 je podle [README](../README.md) „změna a konzistence“: zpracování změny zadání a trasovatelnost požadavků, případů užití, scénářů, sekvencí a tříd. Tomu odpovídá i stavba tohoto podkladu — kapitoly 1 až 4 jsou o změně, kapitola 5 o konzistenci.

> **Rámec, který platí pro celou prezentaci.** Zákazník o zapracování změny [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) **dosud nerozhodl**. Požádal o posouzení dopadu na řešení, cenu a termín a čeká na ně. Všechno, co ukazujeme v kapitolách 4 a 5, je tedy **návrh k odsouhlasení**, ne schválený stav zadání. Stav *potvrzeno* u požadavků F30–F35 znamená, že tak zákazník formuloval svůj požadavek, nikoli že změnu schválil k realizaci. Tohle je potřeba říct hned na začátku, ne až na dotaz.

## 1. Co přišlo

| Položka | Hodnota |
| --- | --- |
| **Co** | Písemné sdělení označené „ZMĚNA ZADÁNÍ / CR-01 — Vypršení rezervace se zaplacenou zálohou“. |
| **Od koho** | Majitel autobazaru (zadavatel). |
| **Kdy** | 26. 11. 2026. Podle [plánu semestru](../01-rizeni/plan-semestru.md) patří zpracování change requestu a analýza dopadu do týdne 11. |
| **Co zákazník žádá** | Posouzení dopadu na řešení, cenu a termín. O zapracování rozhodne až potom. |

Věcně zákazník rozděluje dosavadní jednotný postup po vypršení rezervace na dvě větve podle toho, zda je u rezervace zaplacená a dosud nevypořádaná záloha:

- **Rezervace bez zaplacené zálohy** — beze změny. Zákazník to říká výslovně: „U rezervací bez zaplacené zálohy necháme dosavadní postup.“ Právě takové rezervaci říká **podržení**, tedy rezervace sjednaná „jen na slovo“.
- **Rezervace se zaplacenou nevypořádanou zálohou** — systém ji po uplynutí doby **sám neukončí**, vozidlo neuvolní a nenabídne dalšímu zájemci. Upozorní obchodníka, případ vede jako viditelný k dořešení, o prodloužení nebo zrušení rozhoduje majitel nebo seniorní obchodník a vypořádání zálohy je samostatný úkon oprávněné osoby. Systém zálohu nevrací automaticky a nemění původní údaje o úhradě.

### Proč je to netriviální

1. **Mění pravidlo, které už bylo zapsané a nakreslené.** Postup po vypršení byl v zadání od začátku jako **F13** a byl zakreslený v [activity diagramu rezervace](../diagrams/activity-rezervace.svg) i v [sekvenčním diagramu UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg). Není to doplnění na okraji, je to zásah do hotového místa analýzy.
2. **Bere jednu polovinu nosného pravidla.** Dosavadní návrh stál na tom, že u vozidla je nejvýše jeden platný závazek a po uplynutí platnosti závazek **zaniká sám**. Pro případ se zálohou tohle přestává platit: závazek nezaniká uplynutím času, ale rozhodnutím člověka.
3. **Dotýká se oprávnění a peněz.** Rozhodnutí se vědomě odebírá obchodníkovi, který rezervaci sjednal, a poprvé v analýze jde o nakládání s penězi zájemce. To je i důvod, proč z toho později vznikl legislativní požadavek **L9**.

**Ukázat:** [cr-01-vyprseni-rezervace-se-zalohou.md](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), kap. 2 (co zákazník chce) a kap. 6 (rozpory s dosavadním zadáním).

## 2. Co to zasáhlo

Seznam dotčených artefaktů nevznikl odhadem, ale vyhledáním všech výskytů pojmů *rezervace*, *podržení* a *záloha* v repozitáři. Je v kap. 3 [analýzy dopadu](../06-zmeny/analyza-dopadu-cr-01.md).

| Rozsah zásahu | Počet artefaktů | Které to jsou |
| --- | --- | --- |
| **nový dokument** | 1 | Specifikace [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), kterou UC12 do té doby neměl. |
| **střední** | 6 | [zadání v1.0](../02-zadani/zadani-v1.0.md), [katalog požadavků](../03-pozadavky/katalog-pozadavku.md), [doménový model](../05-modely/domenovy-model.md), [`activity-rezervace.puml`](../diagrams/activity-rezervace.puml), [`seq-uc12-vyridit-vyprsele-podrzeni.puml`](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.puml), [`trid-domenovy.puml`](../diagrams/trid-domenovy.puml) |
| **malý** | 11 | [slovník](../03-pozadavky/slovnik-pojmu.md), [vymezení rozsahu](../03-pozadavky/vymezeni-rozsahu.md), [přehled UC](../04-pripady-uziti/pripady-uziti.md), [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md), [UC09](../04-pripady-uziti/uc09-zaevidovat-zajemce-a-domluvu.md), [aktéři](../04-pripady-uziti/akteri.md), [výběr klíčových UC](../04-pripady-uziti/vyber-klicovych-uc.md), [registr rizik](../01-rizeni/registr-rizik.md), [`uc-diagram.puml`](../diagrams/uc-diagram.puml), [`seq-uc10-podrzet-vozidlo.puml`](../diagrams/seq-uc10-podrzet-vozidlo.puml) |
| **celkem** | **18** | z toho **5 diagramů** |

V číslech, která se dají říct jednou větou:

| Co | Kolik |
| --- | --- |
| Nové funkční požadavky | 6 (F30–F35) |
| Nový legislativní požadavek | 1 (L9, stav *otevřeno*) |
| Zúžený požadavek | 1 (F13 — platí jen pro rezervaci bez zaplacené zálohy) |
| Požadavky, kterých se změna dotýká, ale nemění je | 5 (F10, F11, F12, F16, F29) |
| Zrušené požadavky | 0 — nic nezaniká, F13 se zužuje, nikoli maže |
| Dotčené případy užití | 7 (UC05, UC10, UC12, UC24, UC25 a nové UC29, UC30) |
| Dotčené třídy modelu | 2 změněné (Rezervace, Záloha), 2 nové (Rozhodnutí o rezervaci, Vypořádání zálohy), 1 sloučená (Podržení) |
| Odhad pracnosti | 17–28 člověkodnů, tedy zhruba 4–6 člověkotýdnů |

Odhad je **předpoklad týmu**, ne nabídka. Cenu nelze vyčíslit, dokud zákazník neuvede rozpočet — ten je stále otevřeným bodem kap. 9 zadání.

**Ukázat:** [analyza-dopadu-cr-01.md](../06-zmeny/analyza-dopadu-cr-01.md), kap. 3 (tabulka dotčených artefaktů) a kap. 2 (pět důsledků změny).

## 3. Co tým udělal, než začal měnit artefakty

Tohle je u M2 to hlavní. Změna se nedomýšlela.

Dopis zákazníka neurčoval osm věcí, bez kterých nešlo navrhovat — například kdo je ta „oprávněná osoba“, která smí vypořádat zálohu, jak může vypořádání skončit, jak dlouho smí případ zůstat nedořešený a co se vlastně počítá za „zaplacenou“ zálohu. Tým je **nedoplnil vlastním úsudkem**, ale zapsal jako otevřené otázky **OT15–OT22** a poslal zákazníkovi [dopis s osmi otázkami](../06-zmeny/odpoved-zakaznikovi-cr-01.md). U šesti z nich uvedl vlastní návrh k potvrzení; u otázky po způsobech vypořádání zálohy návrh vědomě **nenabídl**, protože jde o nakládání s penězi zákazníků a vlastní návrh by tu byl domýšlení.

Zákazník odpověděl 26. 11. 2026. Odpovědi jsou zapsané doslovně v [odpovedi-zakaznika-k-cr-01.md](../06-zmeny/odpovedi-zakaznika-k-cr-01.md) a mají stejnou roli jako [otázky a odpovědi](../02-zadani/otazky-a-odpovedi.md) z úvodního rozhovoru: jsou zdrojem pravdy o tom, co zákazník řekl. Výklad je od nich **oddělený do vlastní kapitoly**, aby bylo vidět, co je citace a co je odvození týmu.

Co odpovědi přinesly:

| Odpověď | Co z ní plyne | Kam se to zapsalo |
| --- | --- | --- |
| CR-01/1 | Zálohu vypořádává **seniorní obchodník**, ne účetní — náš návrh zákazník nepřijal. | F33, aktér UC30 |
| CR-01/2 | Tři způsoby vypořádání; **vrácení smí provést jen majitel**. | F33/5, F33/6 |
| CR-01/3 | Lhůta **30 dní**, připomínka **jednou týdně**, poté propadnutí zálohy a uvolnění vozidla. | nový požadavek **F35** |
| CR-01/4 | Za zaplacenou se považuje záloha se **zálohovou fakturou** a potvrzením o přijetí platby. | F34 |
| CR-01/5 | Vozidlo se po zrušení rezervace uvolní **hned**. | předpoklad P12.2 v UC12 se mění na potvrzené pravidlo |
| CR-01/6 | U rezervace je **nejvýše jedna** záloha. | zjednodušuje F33 a F34 |
| CR-01/7 | Zájemci v pořadí **čekají beze změny** a nic se jim nesděluje. | F30 |
| CR-01/8 | „Podržení je jen na slovo bez zálohy.“ | **uzavírá OT12** |

### Odpověď CR-01/8 uzavřela OT12

**OT12 — jak spolu souvisí podržení, záloha a rezervace — byla otevřená od týdne 4.** První odpověď zákazníka („Auta mají přiřazeného obchodního zástupce, ten to vše řeší“) určovala odpovědnou osobu, ne chování systému, takže otázku neuzavřela. Doménový model proto musel od té doby vést mezi Podržením a Rezervací **tečkovaný vztah s popiskem „vztah nevyjasněn“** a slovník držel tři pojmy jako nedořešené.

Osmá otázka k CR-01 nebyla o změně samotné. Vznikla z pozorování, že zákazník v dopise obě slova používá zaměnitelně a případy rozlišuje jen podle zálohy. Jeho odpověď otázku z týdne 4 zavřela jednou větou. **To je doklad, že se otevřené otázky vyplatí vést, i když na ně zákazník dlouho neodpovídá** — zeptat se šlo až ve chvíli, kdy k tomu byla příležitost, ale otázka musela být do té doby zapsaná.

**Ukázat:** [odpoved-zakaznikovi-cr-01.md](../06-zmeny/odpoved-zakaznikovi-cr-01.md), kap. 4 (osm otázek s návrhy), pak [odpovedi-zakaznika-k-cr-01.md](../06-zmeny/odpovedi-zakaznika-k-cr-01.md), kap. 2 (citace) a kap. 3 (výklad).

## 4. Co se změnilo

### 4.1 Požadavky

| ID | Co požadavek říká | Zdroj |
| --- | --- | --- |
| F30 | Rezervace se zaplacenou nevypořádanou zálohou se po vypršení neukončí; přejde do stavu *k dořešení*, vozidlo zůstává *Rezervováno* a zájemci v pořadí čekají beze změny. | CR-01, CR-01/7 |
| F31 | Systém upozorní obchodníka, který rezervaci sjednal, a vede případ v přehledu k dořešení. | CR-01 |
| F32 | O prodloužení nebo zrušení rozhoduje majitel nebo seniorní obchodník; rozhodnutí se zaznamená s druhem, autorem a časem. | CR-01 |
| F33 | Zrušení zálohu nevrací ani nemění. Vypořádání je samostatný úkon seniorního obchodníka a může skončit započtením, vrácením nebo propadnutím; vrácení smí provést jen majitel. | CR-01, CR-01/1, CR-01/2 |
| F34 | U zálohy se eviduje, zda je zaplacená a vypořádaná, a její vazba na rezervaci. Za zaplacenou se považuje záloha se zálohovou fakturou. | CR-01, CR-01/4, CR-01/6, tým |
| F35 | Připomínka jednou týdně, lhůta 30 dní; po jejím marném uplynutí záloha propadá a vozidlo se uvolní do prodeje. | CR-01/3 |
| L9 | Propadnutí zálohy musí mít oporu v ujednání se zájemcem; systém eviduje, na základě čeho může záloha propadnout. Stav **otevřeno**. | tým, po odpovědi CR-01/3 |

**F34 zákazník nežádal.** Je zapsaný jako nutná podmínka pro F30–F33 — bez evidovaného stavu zálohy a její vazby na rezervaci nemá systém podle čeho větvit — a má to u sebe napsané. **L9 doplnil tým** z legislativy, není to právní posouzení a dokud se nevyjasní OT24, podle L9 se nenavrhuje.

K těmto šesti funkčním požadavkům je v kap. 5.3 katalogu **23 akceptačních kritérií**. L9 kritérium nemá, protože by muselo rozhodnout to, na co zákazník neodpověděl.

### 4.2 Případy užití

- **UC12 Vyřídit vypršelé podržení** dostal **vlastní specifikaci**, kterou do té doby neměl — do změny stačil jako návaznost UC10. Hlavní scénář je dosavadní postup bez zálohy, nová větev je alternativa **A12.1**, rozhodnutí **A12.2** a **A12.3**, marné uplynutí lhůty **A12.7**.
- **UC29 Rozhodnout o vypršelé rezervaci se zálohou** — nový, `extend` UC12 s podmínkou, že rezervace má zaplacenou nevypořádanou zálohu. Aktér seniorní obchodník, majitel děděním.
- **UC30 Vypořádat zálohu** — nový, samostatný úkon seniorního obchodníka; vrácení zálohy smí provést jen majitel.

Ve specifikaci stojí za ukázání dvě místa, která nejsou „scénář“, ale **přiznaná nejistota**: kapitola 7 vede čtyři předpoklady týmu (P12.1–P12.4) a u P12.2 je vidět, jak se předpoklad po odpovědi zákazníka změnil na potvrzené pravidlo. Chybový scénář **E12.3** je přímou odpovědí na větu zákazníka „Nechci automatické vracení peněz ani ztrátu původních údajů o úhradě.“

### 4.3 Model

| Změna v modelu | Proč |
| --- | --- |
| Nová třída **Rozhodnutí o rezervaci** | Zákazník vědomě odebral rozhodnutí obchodníkovi (F32). |
| Nová třída **Vypořádání zálohy** | Vypořádání je **samostatný záznam vedle** původní platby, ne její úprava — proto se původní údaje o úhradě neztratí (F33). |
| Třída **Podržení** se slučuje do třídy **Rezervace** | Odpověď CR-01/8. Je to **nejvýraznější strukturální změna modelu** a opírá se o jedinou větu zákazníka — proto má v modelu u sebe napsáno, že při kontrole je na ni potřeba se podívat jako na první. |
| Vazba **Záloha — Rezervace** se stala plnou asociací | Záloha je evidovaná k rezervaci a její stav určuje chování systému. Dosud měla popisek „účinek neurčen“. |

Tím z modelu zmizely **oba tečkované vztahy u příslibů**. Nové diagramy ke změně jsou [sekvenční diagram UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) a [stavový diagram rezervace](../diagrams/stavy-rezervace.svg) ve [stavové skice](../05-modely/stavova-skica.md).

Stavová skica je dobrá ukázka toho, že po změně drží stav **dvě různé věci**: vozidlo má sedm stavů ze zadání, rezervace tři (*platná*, *k dořešení*, *ukončená*) ze změny. **Stav *k dořešení* je stav rezervace, ne vozidla** — nový stav vozidla se nezavádí, protože by změnil F16 a UC05. Proto jsou diagramy dva.

**Ukázat:** [uc12-vyridit-vyprsele-podrzeni.md](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), alternativa A12.1 a kap. 7; pak [domenovy-model.md](../05-modely/domenovy-model.md), kap. 5.3 (OT12 — uzavřeno); pak [stavy-rezervace.svg](../diagrams/stavy-rezervace.svg) vedle [stavy-vozidla.svg](../diagrams/stavy-vozidla.svg).

## 5. Čím je doloženo, že to drží pohromadě

Tohle je jádro milníku. Tvrzení „změna je zapracovaná všude“ se nedokazuje vyprávěním, ale [maticí trasovatelnosti](../06-zmeny/matice-trasovatelnosti.md).

Matice trasuje všech **53 požadavků** (35 funkčních, 9 nefunkčních, 9 legislativních) přes akceptační kritéria, případy užití, specifikace a diagramy do tříd doménového modelu, a pak zpětně zpět. Důležité je, že **kapitoly 3 a 4 nejsou psané ručně** — generují se z tabulek v katalogu, přehledu UC a doménovém modelu, takže se s nimi nemohou rozejít. Ručně je dopsaný jen výklad.

To není kosmetika. Kontrola před M1 našla přesně tuhle třídu chyb: souhrnná tabulka katalogu a poznámky v přehledu UC uváděly čísla a stavy, které už neplatily. Ručně psaná matice by zastarala stejně.

### Tři čísla, která stojí za to říct

| Tvrzení | Číslo | Kde se ověří |
| --- | --- | --- |
| Žádný případ užití nevznikl bez požadavku | **0 z 30** UC je bez požadavku | matice, kap. 4.1 |
| Žádná třída nevznikla jen proto, že „by tam asi měla být“ | **0 z 20** tříd je bez požadavku | matice, kap. 4.2 |
| Celá změna CR-01 je protrasovaná až do modelu | **6 z 6** požadavků F30–F35 má kritérium, UC, specifikaci, diagram i třídu | matice, kap. 3 a 6 |

Podrobný scénář má **8 z 30** případů užití: pět klíčových vybraných pro M1 plus UC12, UC29 a UC30, které si vyžádala změna. Že zbylé scénáře podrobné nejsou, je vědomé rozhodnutí z [výběru klíčových UC](../04-pripady-uziti/vyber-klicovych-uc.md), ne opomenutí — a matice to u prázdných polí takto vysvětluje.

### Jeden řádek matice, který se dá ukázat na plátně

Celou matici nemá smysl promítat. Stačí jeden řádek a jedna cesta skrz něj:

> **F33** → kritéria F33/1–6 → **UC30 Vypořádat zálohu** → [specifikace UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) → [sekvenční diagram UC12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg) → třídy **Vypořádání zálohy** a **Záloha**

a k němu zpětná trasa: třída Vypořádání zálohy → F33, F35. Tedy žádná část modelu, kterou by nedržel požadavek, a žádný požadavek ze změny, který by se zastavil v textu.

### Co matice vědomě nedokazuje

Aby tvrzení nebylo širší, než je pravda: matice ověřuje, že **vazba existuje**, ne že je věcně správná. Neříká, jestli 53 požadavků pokrývá celý problém zákazníka, ani jestli jsou kritéria kvalitní. A nedokládá nefunkční požadavky — N1 až N9 se do případů užití ani do tříd nepromítají.

**Ukázat:** [matice-trasovatelnosti.md](../06-zmeny/matice-trasovatelnosti.md), řádek F33 v kap. 3, pak kap. 4.2 (třídy) a kap. 6 (co matice ukázala). Kdo se zeptá na prázdná pole, tomu patří kap. 5.

## 6. Co zůstává otevřené do M3

Nic z toho není skryté — všechno je zapsané v artefaktech. Jmenovitě:

| Co | Stav | Kde |
| --- | --- | --- |
| **Zákazník o zapracování CR-01 nerozhodl.** Celá větev se zálohou je návrh, ne schválené zadání. | čeká na zákazníka | [analýza dopadu](../06-zmeny/analyza-dopadu-cr-01.md), kap. 1 a 8 |
| **L9** — právní opora propadnutí zálohy. Jediný požadavek ve stavu *otevřeno*, bez akceptačního kritéria. Záloha je obecně vratná, pokud se strany nedohodnou jinak; propadnutí bez ujednání je vůči spotřebiteli sporné. Není to právní posouzení týmu. | **otevřeno** (OT24) | [katalog](../03-pozadavky/katalog-pozadavku.md), kap. 4 a 5.9 |
| **OT23** — kdo propadnutí zálohy po 30 dnech provede: systém sám, nebo seniorní obchodník. Jediné místo, kde si odpověď CR-01/3 a text CR-01 odporují. Proto alternativa A12.7 popisuje jen výsledný stav, ne akci. | otevřená otázka | [katalog](../03-pozadavky/katalog-pozadavku.md), kap. 6 |
| **F24** — rozpor ve způsobech platby (OT3 proti O26). | *částečně* | katalog, kap. 2.6 a 7 |
| **L5** — délka záruční lhůty: zákazník 2 měsíce, zákon 24, u použitého zboží lze zkrátit na 12. | *částečně* | katalog, kap. 4 a 5.9 |
| **Nález [#73](https://github.com/Svoby25/is_autobazar/issues/73)** — třída Domluva věcně pokrývá zkušební jízdu a prohlídku, ale ve sloupci *Zdroj* má jen F10. Chybí zápis zdrojů **F14 a F17**. Je to chybějící zápis, ne chyba návrhu; oprava je na jednom řádku. | otevřeno | [matice](../06-zmeny/matice-trasovatelnosti.md), kap. 5.3 |
| **Nález N7** (karta #60, zrušena 7. 12. 2026, nález zůstává v [kontrole před M1](../01-rizeni/kontrola-pred-m1.md) kap. 7) — čtyři dokumenty (slovník, vymezení rozsahu, aktéři, přehled UC) byly sloučeny ve třech pull requestech bez schválení druhým členem týmu. Blokuje bod 6 definice „hotovo“. **Nelze opravit textem, potřebuje druhého člověka.** Je to jediný neuzavřený nález z kontroly před M1. | neuzavřeno | [kontrola před M1](../01-rizeni/kontrola-pred-m1.md), kap. 7 |

Zbylé nálezy z kontroly před M1 (N1–N6, N8–N12) jsou opravené ve čtyřech issue a dohledatelné v tabulkách verzí dotčených dokumentů.

### Jedna nesrovnalost nalezená při přípravě této prezentace

Souhrnná tabulka v kap. 7 katalogu dává správné **počty** (2 funkční, 1 nefunkční a 1 legislativní požadavek ve stavu *částečně*), ale navazující seznam je **jmenuje jinak** než sloupec *Stav* v kap. 2 až 4 téhož dokumentu: uvádí F33 a N5, zatímco sloupec *Stav* má jako *částečně* označené **F16 a N9**. Matice, která se z těch sloupců generuje, ukazuje F16, F24, N9 a L5.

**Mezitím opraveno.** Katalog je ve verzi 0.9: jmenný seznam nově uvádí F16 a N9 a je ověřený skriptem proti sloupci *Stav*, stejně jako počty. Prezentace se drží sloupce *Stav*, protože ten je zdrojem i pro matici — teď už se obojí shoduje. Za zmínku to stojí i tak: je to přesně ta třída chyby, kvůli které se matice generuje a nepíše ručně, a našla se při přípravě tohoto milníku.

**Ukázat:** [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md), kap. 7 (souhrn) a kap. 6 (otevřené otázky OT23–OT26); pak [kontrola-pred-m1.md](../01-rizeni/kontrola-pred-m1.md), kap. 7.

## 7. Co by tým udělal jinak

Čtyři věci, konkrétně:

1. **Matici trasovatelnosti zavést dřív a rovnou generovanou.** Vznikla až v týdnu 12, tedy po změně. Kdyby byla od týdne 7, kontrola před M1 by nálezy N1 a N2 — zastaralá čísla v souhrnu katalogu a v poznámkách přehledu UC — nemusela hledat ručně; vypadly by z rozdílu při přegenerování.
2. **Ptát se na pojmy dřív a samostatně.** OT12 byla otevřená od týdne 4 a držela otevřený slovník i doménový model. Uzavřela ji jedna věta zákazníka na otázku, kterou šlo položit kdykoli předtím — čekalo se, až k tomu bude příležitost v rámci změny.
3. **Kontrolu druhým členem týmu dělat průběžně, ne před milníkem.** Nález N7 je jediný, který nejde opravit textem, a vznikl tím, že se čtyři dokumenty sloučily v době, kdy `main` ještě nebyla chráněná.
4. **Odhad pracnosti dělat až po zodpovězení otázek.** První odhad v dopise zákazníkovi byl 14–23 člověkodnů, po odpovědích 17–28. Dvě z osmi odpovědí (lhůta s připomínáním a dělená oprávnění u vypořádání) odhad posunuly o pětinu. Pro zákazníka je nepříjemné dostat číslo, které se pak zvedne — příště nejdřív otázky, pak číslo, i za cenu týdne zdržení.

## 8. Vazby na ostatní artefakty

- **Změna:** [cr-01-vyprseni-rezervace-se-zalohou.md](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md), [analyza-dopadu-cr-01.md](../06-zmeny/analyza-dopadu-cr-01.md), [odpoved-zakaznikovi-cr-01.md](../06-zmeny/odpoved-zakaznikovi-cr-01.md), [odpovedi-zakaznika-k-cr-01.md](../06-zmeny/odpovedi-zakaznika-k-cr-01.md).
- **Konzistence:** [matice-trasovatelnosti.md](../06-zmeny/matice-trasovatelnosti.md), [kontrola-pred-m1.md](../01-rizeni/kontrola-pred-m1.md).
- **Požadavky:** [katalog-pozadavku.md](../03-pozadavky/katalog-pozadavku.md), [slovnik-pojmu.md](../03-pozadavky/slovnik-pojmu.md), [zadani-v1.0.md](../02-zadani/zadani-v1.0.md).
- **Případy užití:** [pripady-uziti.md](../04-pripady-uziti/pripady-uziti.md), [uc12-vyridit-vyprsele-podrzeni.md](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), [uc10-podrzet-vozidlo.md](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [uc05-zmenit-stav-vozidla.md](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md).
- **Modely:** [domenovy-model.md](../05-modely/domenovy-model.md), [stavova-skica.md](../05-modely/stavova-skica.md), diagramy [seq-uc12](../diagrams/seq-uc12-vyridit-vyprsele-podrzeni.svg), [activity rezervace](../diagrams/activity-rezervace.svg), [stavy rezervace](../diagrams/stavy-rezervace.svg), [třídy](../diagrams/trid-domenovy.svg).
- **Řízení:** [plan-semestru.md](../01-rizeni/plan-semestru.md), [registr-rizik.md](../01-rizeni/registr-rizik.md), [README](../README.md) — milníky a definice „hotovo“.
