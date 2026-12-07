# Diagramy — zdroje a exporty

| Verze | Datum | Autor | Změna |
| --- | --- | --- | --- |
| 0.1 | 7. 12. 2026 | Jan Svoboda | První verze přehledu (#79). Tabulka sestavena ze souborů v této složce; verze diagramů jsou převzaté z hlavičky příslušného `.puml`. Vzniklo s pomocí AI, ověřeno spuštěním `./diagrams/render.sh` a porovnáním vygenerovaných SVG s těmi v repozitáři. |

Každý diagram je uložený dvakrát: jako **upravitelný zdroj** v PlantUML (`.puml`) a jako **čitelný export** (`.svg`) vedle něj. SVG stačí otevřít v prohlížeči, zdroj je obyčejný text a jde upravit v libovolném editoru.

Hlavička každého `.puml` nese vlastní tabulku verzí v komentářích a odkaz na scénář nebo dokument, ke kterému diagram patří.

## Přehled

| Diagram | Druh | K čemu patří | Zdroj | Export |
| --- | --- | --- | --- | --- |
| Use Case diagram s hranicí systému | use case | [Přehled 30 UC](../04-pripady-uziti/pripady-uziti.md), [aktéři](../04-pripady-uziti/akteri.md) | [uc-diagram.puml](uc-diagram.puml) v0.3 | [SVG](uc-diagram.svg) |
| Podržení vozidla a pořadí zájemců | activity | [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md), [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md) | [activity-rezervace.puml](activity-rezervace.puml) v0.3 | [SVG](activity-rezervace.svg) |
| Prodej a předání vozidla | activity | [UC19 a UC23](../04-pripady-uziti/uc19-uc23-prodej-a-predani.md) | [activity-prodej.puml](activity-prodej.puml) v0.1 | [SVG](activity-prodej.svg) |
| UC01 Založit vozidlo | sekvence | F1, F2, F6, N9 v [katalogu](../03-pozadavky/katalog-pozadavku.md) | [seq-uc01-zalozit-vozidlo.puml](seq-uc01-zalozit-vozidlo.puml) v0.2 | [SVG](seq-uc01-zalozit-vozidlo.svg) |
| UC10 Podržet vozidlo pro zájemce | sekvence | [UC10](../04-pripady-uziti/uc10-podrzet-vozidlo.md) | [seq-uc10-podrzet-vozidlo.puml](seq-uc10-podrzet-vozidlo.puml) v0.3 | [SVG](seq-uc10-podrzet-vozidlo.svg) |
| UC12 Vyřídit vypršelé podržení včetně UC29 a UC30 | sekvence | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), [CR-01](../06-zmeny/cr-01-vyprseni-rezervace-se-zalohou.md) | [seq-uc12-vyridit-vyprsele-podrzeni.puml](seq-uc12-vyridit-vyprsele-podrzeni.puml) v0.4 | [SVG](seq-uc12-vyridit-vyprsele-podrzeni.svg) |
| Stavy vozidla | stavový | [UC05](../04-pripady-uziti/uc05-zmenit-stav-vozidla.md), [stavová skica](../05-modely/stavova-skica.md) | [stavy-vozidla.puml](stavy-vozidla.puml) v0.1 | [SVG](stavy-vozidla.svg) |
| Stavy rezervace | stavový | [UC12](../04-pripady-uziti/uc12-vyridit-vyprsele-podrzeni.md), [stavová skica](../05-modely/stavova-skica.md) | [stavy-rezervace.puml](stavy-rezervace.puml) v0.1 | [SVG](stavy-rezervace.svg) |
| Doménový model | třídy | [doménový model](../05-modely/domenovy-model.md) | [trid-domenovy.puml](trid-domenovy.puml) v0.3 | [SVG](trid-domenovy.svg) |
| Konsolidovaný model v plné UML notaci | třídy | [konsolidovaný model](../05-modely/trid-konsolidovany.md) | [trid-konsolidovany.puml](trid-konsolidovany.puml) v0.1 | [SVG](trid-konsolidovany.svg) |

Proč jsou modely tříd dva a oba zůstávají, vysvětluje kap. 5.2 [finální dokumentace](../07-prezentace/finalni-dokumentace.md).

## Jak zopakovat export

Všechna SVG v repozitáři vznikla z **PlantUML 1.2026.8**. Verze je připíchnutá schválně — jiná verze vykreslí tytéž zdroje o kousek jinak a kontrola v CI pak hlásí rozdíl, který není změnou obsahu.

```bash
./diagrams/render.sh                      # vygeneruje vše v diagrams/
./diagrams/render.sh uc-diagram.puml      # jeden soubor
```

Skript běží přes Docker, takže není potřeba lokální Java ani `plantuml.jar`. Kdo má PlantUML nainstalovaný, dosáhne téhož přímo:

```bash
java -jar plantuml.jar -charset UTF-8 -tsvg diagrams/uc-diagram.puml
```

Po úpravě zdroje je potřeba SVG vždy přegenerovat. [Kontrola v CI](../.github/workflows/diagramy.yml) na každém pull requestu vyrenderuje všechny `.puml` nanovo a porovná je bajt po bajtu s tím, co je v repozitáři; když se liší, pull request spadne a v logu je vidět který soubor.
