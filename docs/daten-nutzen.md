# Daten nutzen

## In Python laden

```python
import pandas as pd

url = ("https://raw.githubusercontent.com/global-health-hair/"
       "preisangaben-haartransplantation-tuerkei/main/"
       "preisangaben-haartransplantation-tuerkei-2026-11-10.csv")
df = pd.read_csv(url)
ausgewertet = df[df["id"].str.startswith("P")]
print(ausgewertet["precio_publicado"].value_counts())
```

## In Excel oder LibreOffice öffnen

Datei herunterladen, über „Daten → Aus Text/CSV“ importieren und als Zeichensatz UTF-8 sowie das Komma als Trennzeichen wählen.

## Eigene Angebote vergleichen

Die Daten helfen, ein Angebot einzuordnen: Ist der Preis ein Festpreis oder ein „ab“-Preis? Sind Hotel, Transfers, Medikamente und PRP enthalten, und ist der Flug extra? Steht fest, wer die Entnahme und die Implantation durchführt? Ein Beispiel für ein Angebot mit allen Posten und einem Festpreis unabhängig von der Graft-Zahl zeigt die Seite [Kosten einer Haartransplantation in der Türkei](https://haartransplantationtuerkeipreise.com/haartransplantation-tuerkei-kosten/?utm_source=readthedocs&utm_medium=referral&utm_campaign=autoridad) des Herausgebers (nicht Teil des Datensatzes).

## Zitieren

Global Health Hair, Marketing-Abteilung (2026): *Preisangaben für Haartransplantationen in der Türkei: öffentliche Angaben von 29 Anbietern*, Stand 10. November 2026. Lizenz CC BY 4.0. DOI [10.5281/zenodo.24763101](https://doi.org/10.5281/zenodo.24763101).

Diese Dokumentation ersetzt keine ärztliche Beratung.
