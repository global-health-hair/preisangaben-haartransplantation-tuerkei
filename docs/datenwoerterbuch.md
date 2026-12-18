# Datenwörterbuch

Datei: `preisangaben-haartransplantation-tuerkei-2026-11-10.csv` (UTF-8, Komma als Trennzeichen, 35 Zeilen: P01–P29 ausgewertet, X01–X06 nicht lesbar oder ausgeschlossen). Spaltennamen stammen aus der internen Erfassung und sind auf Spanisch.

| Spalte | Bedeutung | Werte |
|---|---|---|
| `id` | Kennung des Anbieters | P01–P29, X01–X06 |
| `tipo` | Art des Anbieters | Klinik, Vermittler, Sonstiges |
| `fecha_lectura` | Tag der Auswertung | Datum |
| `estado_lectura` | ob die Seite lesbar war | Text |
| `precio_publicado` | Form der Preisangabe | importe (Paketpreis), ab, no |
| `moneda` | Währung | EUR u. a. |
| `modelo_precio` | Preismodell | paquete, tramos, por_graft, n/a |
| `iva_indicado` | Mehrwertsteuer erwähnt | ja/nein |
| `hotel`, `traslados`, `vuelo`, `medicacion`, `prp`, `interprete_idioma` | Leistung laut Seite enthalten | ja, nein, gegen_aufpreis; leer = nicht lesbar |
| `noches` | genannte Hotelnächte | Zahl oder leer |
| `medico_categoria` | Rolle eines namentlich genannten Mediziners | A, B, C, D (siehe [Kennzahlen](kennzahlen.md)) |
| `antes_despues_presencia` | Hinweise auf Vorher-Nachher-Ergebnisse | ja/nein |
| `antes_despues_imagenes_en_pagina` | solche Bilder auf der ausgewerteten Seite | ja/nein |
| `cifra_exito` | Erfolgsquote genannt | ja/nein |
| `garantia` | Garantieversprechen genannt | ja/nein |
| `limite_grafts` | Obergrenze der Graft-Zahl genannt | ja/nein |
| `precio_tachado_u_oferta_limitada` | durchgestrichener Preis oder befristetes Angebot | ja/nein |
| `comparable_sin_vuelo_eur` | günstigstes Paket mit mindestens Hotel, ohne Flug | 500-€-Spanne |
| `comparable_con_vuelo_eur` | dasselbe mit Flug | 500-€-Spanne |
| `cambio_vs_2026-09-30` | Art der Änderung zur ersten Messung | sin_cambio, precio_baja, precio_sube, campo_cambia |

Leere Felder bedeuten: Die Seite machte dazu keine ausdrückliche Angabe oder war nicht lesbar. Die Angaben der Anbieter wurden nicht auf Richtigkeit geprüft.
