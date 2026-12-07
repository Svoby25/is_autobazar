# Odpověď zákazníkovi k CR-01

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 1.0 | 7. 12. 2026 | Jan Svoboda | Verze odevzdaná na milník M3 ([#31](https://github.com/Svoby25/is_autobazar/issues/31)). Dopis byl odeslán a zákazník na všech osm otázek odpověděl; je to uzavřený doklad toho, co mu bylo předloženo, a jeho obsah se už nemění. Stejnou roli a stejnou verzi mají [otázky a odpovědi](../02-zadani/otazky-a-odpovedi.md) a [odpovědi zákazníka k CR-01](odpovedi-zakaznika-k-cr-01.md). Text dopisu se touto verzí nemění. |
| 0.2 | 26. 11. 2026 | Jan Svoboda | **Odesláno a zodpovězeno.** Zákazník odpověděl na všech osm otázek týž den, odpovědi jsou v [odpovedi-zakaznika-k-cr-01.md](odpovedi-zakaznika-k-cr-01.md). Obsah dopisu se nemění, slouží jako doklad toho, co bylo zákazníkovi předloženo. |
| 0.1 | 26. 11. 2026 | Jan Svoboda | **Návrh odpovědi, zatím neodeslaný.** Shrnuje, jak jsme změnu pochopili, jak ji navrhujeme řešit, co znamená pro cenu a termín, a obsahuje osm otázek, bez kterých nelze část změny navrhnout. Vychází z [CR-01](cr-01-vyprseni-rezervace-se-zalohou.md) a [analýzy dopadu](analyza-dopadu-cr-01.md). Připraveno s pomocí AI; každý bod odkazuje na konkrétní větu dopisu zákazníka nebo na otevřenou otázku v katalogu. Před odesláním schvaluje vedoucí týmu. |

**Komu:** majitel autobazaru
**Od:** tým SRMSS, společnost XY
**Věc:** CR-01 — vypršení rezervace se zaplacenou zálohou, vyhodnocení a otázky
**Odpověď prosíme do:** _(doplnit po schválení vedoucí; návrh týmu — do konce fáze upřesnění zadání)_

> **Stav:** zákazník na otázky z kapitoly 4 odpověděl 26. 11. 2026. Odpovědi a jejich výklad jsou v [odpovedi-zakaznika-k-cr-01.md](odpovedi-zakaznika-k-cr-01.md). Z odpovědí vzešly čtyři nové otázky (OT23–OT26), navržené k odeslání v kapitole 6 téhož dokumentu.

---

Dobrý den,

děkujeme za popis změny. Rozumíme, oč jde: zaplacená záloha má z rezervace udělat závazek, který nesmí zaniknout jen tím, že uplyne čas. Změnu považujeme za proveditelnou a nevyžaduje přepsat, co jsme dosud připravili. Níže posíláme, jak jsme ji pochopili, jak ji navrhujeme řešit, co znamená pro cenu a termín, a osm otázek, bez jejichž zodpovězení bychom si museli domýšlet pravidla pro nakládání s penězi vašich zákazníků. To dělat nechceme.

## 1. Jak jsme vaší změně porozuměli

Prosíme o potvrzení, že to takto chápeme správně:

1. Po uplynutí sjednané doby se rozlišují **dva případy podle toho, zda je u rezervace zaplacená a dosud nevypořádaná záloha**.
2. **Bez zálohy** zůstává všechno, jak jsme se domluvili dosud: systém upozorní obchodníka a vozidlo nabídne dalšímu zájemci v pořadí.
3. **Se zálohou** systém rezervaci sám neukončí. Vozidlo zůstává držené, neoznačí se jako volné a nenabídne se dalšímu zájemci. Obchodník dostane upozornění a případ je vidět v seznamu věcí k dořešení, dokud o něm někdo nerozhodne.
4. O **prodloužení nebo zrušení** takové rezervace rozhodujete vy nebo seniorní obchodník. Obchodník, který rezervaci sjednal, o ní sám rozhodnout nemůže.
5. Když se rezervace zruší, **systém se zálohou nic neudělá**. Peníze nevrací, původní údaje o úhradě nechává beze změny. Vypořádání zálohy je samostatný krok, který udělá oprávněná osoba.
6. Vozidlo má dál jen jednu platnou rezervaci a pořadí ostatních zájemců zůstává zachované.

## 2. Jak to navrhujeme řešit

**Nezavádíme nový stav vozidla.** Vozidlo zůstane „Rezervováno“, jak je na něj zvyklý. Nový stav dostane samotná rezervace: *platná*, *k dořešení*, *ukončená*. Pro obsluhu se tím nic nekomplikuje a nemusíme kvůli tomu měnit, jak vozidlo vypadá ve veřejné nabídce.

**Rezervace „k dořešení“ blokuje vozidlo stejně jako platná.** Dokud o ní nerozhodnete, nikdo na to vozidlo nemůže založit jinou rezervaci. To je přesně to, oč vám jde — aby se auto nedalo mezitím slíbit někomu jinému.

**Přehled případů k dořešení.** Vedle upozornění pro obchodníka navrhujeme jedno místo, kde jsou všechny takové případy pohromadě: vozidlo, zájemce, odkdy je po termínu a kolik je u něj nevypořádané zálohy. Vy nebo seniorní obchodník tím projdete naráz, ne případ po případu podle upozornění.

**Rozhodnutí se zaznamenává.** U každého případu bude vidět, kdo rozhodl o prodloužení nebo zrušení a kdy. Stejně jako u slev a změn cen.

**Záloha dostane vlastní stav a vlastní záznam o vypořádání.** Vypořádání nebude úpravou původní platby, ale samostatným záznamem vedle ní. Důvod je ten, který píšete sám: původní údaje o úhradě se nesmí ztratit. Když se po půl roce ptá zákazník nebo účetní, co se s jeho penězi stalo, bude vidět obojí — co zaplatil a jak se to uzavřelo.

**Co se nemění:** zakládání rezervace, pořadí zájemců, zkušební jízdy, prodej, předání ani veřejná nabídka.

## 3. Co to znamená pro cenu a termín

**Rozsah práce.** Odhadujeme **14 až 23 člověkodnů** navíc, tedy zhruba tři až pět týdnů práce jednoho člověka. Odhad platí za předpokladu, že budou zodpovězené otázky z kapitoly 4. Každá nezodpovězená otázka ho posouvá k horní hranici, protože se podle ní dělá dvakrát.

**Cena.** Konkrétní částku vám zatím říct nemůžeme — rozpočet je jeden z bodů, které z úvodního jednání zůstaly otevřené. Můžeme ale říct, co to znamená pro rozsah. Všech pět nových požadavků patří do první verze, tedy do té části, kterou jste označil za nutnou. Dohodli jsme se, že při hrozbě překročení rozpočtu se ubírá z „žádoucích“ funkcí, ne z nutných. Pokud rozpočet navyšovat nechcete, nabízíme tři možnosti:

| Možnost | Co to znamená |
| --- | --- |
| **A — navýšit rozpočet** | Změna se udělá v první verzi, nic jiného se nevypouští. |
| **B — vyměnit za žádoucí funkce** | Z první verze vypadne něco z: přehled, kde všude je vozidlo inzerováno; e-maily z firemní schránky přiřazené k zákazníkům; přehledy prodejů a marží. Rozsahem to zhruba odpovídá. |
| **C — odložit změnu do kompletní verze** | První verze pojede podle dosavadního postupu, tedy s rizikem, které popisujete. Změna přijde v měsících 7–11. |

**Termín.** Záleží hlavně na tom, kdy rozhodnete:

| Kdy rozhodnete | Dopad |
| --- | --- |
| Do konce fáze upřesnění zadání (měsíc 1) | **Bez posunu.** Doporučujeme. |
| Během práce na první verzi (měsíce 2–6) | **Posun o 2 až 4 týdny.** Logika vypršení už bude hotová a budeme ji přepisovat i s testy. |
| Až po dodání první verze | První verze se neposune, změna přijde v kompletní verzi. |

## 4. Na co potřebujeme vaši odpověď

U každé otázky uvádíme, co bychom navrhovali my. Pokud s návrhem souhlasíte, stačí to potvrdit; **sami to za vás nerozhodneme.**

### Nutné k tomu, abychom mohli začít

**1. Kdo smí vypořádat zálohu?** Píšete „oprávněná osoba“. Potřebujeme vědět, koho tím myslíte: účetní, vás, seniorního obchodníka, nebo obchodníka, který rezervaci sjednal. Bez toho nedokážeme nastavit, komu se to v systému vůbec zobrazí. *Náš návrh: účetní a vy.* (OT15)

**2. Jak může vypořádání zálohy skončit?** Napadají nás tři možnosti: záloha se započte do kupní ceny, vrátí se zájemci, nebo propadne. Které z nich u vás v praxi nastávají a zapisuje se k nim důvod? Na odpovědi záleží i to, co se bude předávat do Pohody. *Návrh nemáme — tohle je vaše obchodní rozhodnutí a nechceme ho domýšlet.* (OT16)

### Důležité, ovlivní to chování systému

**3. Jak dlouho smí případ zůstat nedořešený?** Rezervace k dořešení blokuje vozidlo. Pokud nikdo nerozhodne, zůstane vozidlo zablokované libovolně dlouho — tedy přesně to, čemu se u podržení bez peněz chcete vyhnout. Chcete nějakou lhůtu, po které se ozveme znovu nebo důrazněji? *Náš návrh: po sedmi dnech upozornit navíc vás, případ se ale sám nezruší.* (OT18)

**4. Co se počítá jako „zaplacená“ záloha?** Stačí, že si obchodník zapíše, že zákazník zálohu složil, nebo chcete, aby se k tomu evidovalo potvrzení o přijetí platby? Podle toho se pozná, který z obou postupů se spustí. *Náš návrh: záloha platí za zaplacenou, až je u ní zaevidovaná přijatá platba s částkou a datem.* (OT19)

**5. Kdy se vozidlo uvolní dalšímu zájemci — hned po zrušení rezervace, nebo až po vypořádání zálohy?** Obojí v dopise oddělujete, ale pořadí neurčujete. *Náš návrh: hned po zrušení. Rozhodnutí už padlo a záloha se dořeší zvlášť. Opačná varianta by vozidlo blokovala dál, i když je o něm rozhodnuto.* (OT17)

### Spíš upřesňující

**6. Co když je u jedné rezervace víc záloh nebo je vypořádaná jen částečně?** Stává se to? *Náš návrh: pokud zbývá vypořádat cokoli, chová se to jako nevypořádaná záloha.* (OT20)

**7. Mají se ostatní zájemci v pořadí dozvědět, že vozidlo je k dořešení?** Pořadí vám zachováme tak jako tak. Jde o to, zda jim o tom máme dávat vědět. *Náš návrh: nedávat. Ještě není co sdělit.* (OT21)

**8. Je „podržení“ a „rezervace“ pro vás totéž?** V dopise obě slova používáte pro stejnou věc a případy rozlišujete jen podle toho, jestli je zaplacená záloha. Pokud je to tak, je to pro nás dobrá zpráva — vyřeší to nejasnost, kterou s sebou neseme od začátku a kvůli které máme ve slovníku tři pojmy vedené jako nedořešené. *Náš návrh: je to jedna věc; liší se jen tím, zda je u ní zaplacená záloha.* (OT22)

## 5. Jak postupujeme my

Změnu jsme zpracovali v samostatné větvi projektu, takže je kdykoli vidět, co přesně se oproti dosavadnímu zadání mění — a dá se to i vzít zpět, kdybyste se rozhodl změnu nezapracovat. Konkrétně jsme:

- zapsali změnu jako **CR-01** a sepsali k ní vyhodnocení dopadu,
- doplnili pět nových požadavků a upravili jeden dosavadní tak, aby platil jen pro rezervace bez zálohy,
- popsali celý nový průběh včetně rozhodování a vypořádání zálohy,
- promítli změnu do modelu a do diagramů.

**Nic z toho zatím nepovažujeme za schválené.** Všechno, co v dopise nestojí, jsme nechali jako otázku, ne jako hotové pravidlo — proto jich je osm. Jakmile odpovíte, doplníme je do zadání a pošleme vám je k potvrzení.

Pokud by bylo rychlejší projít otázky společně, rádi se sejdeme.

S pozdravem
tým SRMSS

---

## Poznámky pro tým (neposílá se zákazníkovi)

- Otázky 1–8 odpovídají OT15–OT22 v [katalogu požadavků](../03-pozadavky/katalog-pozadavku.md), kapitola 6.
- Navrhované odpovědi u otázek 1, 3, 4, 5, 6 a 7 jsou **návrhy týmu k potvrzení**, ne předpoklady, podle kterých se už navrhuje. V katalogu a ve scénářích nejsou zapsané jako pravidla; jedinou výjimkou je P12.2 v [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), který je jako předpoklad výslovně označený.
- U otázky 2 vědomě nenabízíme návrh. Jde o nakládání s penězi zákazníků a o to, co se předává do účetnictví; vlastní návrh by tu byl domýšlení, ne usnadnění (riziko R13).
- Lhůtu pro odpověď doplní vedoucí týmu před odesláním. Vazba na termín je v [analýze dopadu](analyza-dopadu-cr-01.md), kapitola 5.
- Po odpovědi zákazníka: doplnit odpovědi do kapitoly 6 katalogu, přepsat stav dotčených požadavků, zvýšit verze a projít seznam dotčených artefaktů v [analýze dopadu](analyza-dopadu-cr-01.md), kapitola 3.
