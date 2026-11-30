# Reflexions-Radar 2.0

Selbsteinschätzung, Evaluation und Portfolio-Überblick für das E-Portfolio der PHTG (Studiengang Primarstufe). Das Tool ist eine einzelne statische HTML-Datei und braucht weder Build noch Server.

## Deploy auf Vercel

1. Neues GitHub-Repository anlegen, zum Beispiel `reflexions-radar-2`, und `index.html` sowie diese README hochladen.
2. In Vercel: «Add New… → Project», das Repository importieren.
3. Framework Preset «Other». Build Command und Output Directory leer lassen.
4. «Deploy». Das bisherige Tool unter eportfolio-phtg.vercel.app bleibt davon unberührt.

## Funktionen

- **Wo stehe ich?**: Reflexionsstufe 0 bis 4 pro Standardfeld, wahlweise mit Fragenkatalog (vier Aussagen pro Standardfeld, Mittelwert als Vorschlag). Darstellung als Spider oder Kuchendiagramm, frühere Einschätzungen einblendbar.
- **Was hat sich verändert?**: Vorher-nachher-Vergleich pro Beitrag (2.1 bis 3.2), Liste der Veränderungen, Markierung von Haupt- und Nebenbezug.
- **Was habe ich bearbeitet?**: Gesamtbild aller Beiträge, Mini-Diagramme pro Beitrag, Entwicklung seit der ersten Einschätzung.
- **Einstieg**: Für Studierende, die mitten im Portfolio beginnen. Frühere Beiträge lassen sich nachtragen.

## Speichern und Exportieren

- **Exportieren** (oben auf jeder Seite): Inhalte auswählen (Selbsteinschätzung, Evaluationen pro Beitrag, Portfolio-Überblick, Entwicklung, Tabelle aller Einschätzungen) und Format wählen: JPEG (ein Bild pro Inhalt), PDF (eine Datei, eine Seite pro Inhalt) oder PNG. Unter jeder Grafik gibt es zusätzlich die Direktknöpfe «Als JPEG» und «Als PDF».
- **Portfolio-Datei (.json)**: enthält alle Einschätzungen, Bezüge und Titel. Speichern und Laden auf jeder Seite.
- **Austausch mit dem bisherigen Tool**: Beide Tools lesen und schreiben dasselbe Format `{"r":[10 Werte],"d":"T.M.JJJJ"}`. Im neuen Tool unter «Wo stehe ich?» oder «Was hat sich verändert?» im aufklappbaren Bereich «Einschätzung aus dem bisherigen Reflexions-Radar» laden; jede gespeicherte Einschätzung lässt sich über «Datei» wieder für das bisherige Tool speichern. Halbe Werte (z. B. 2.5) bleiben erhalten.

Alle Daten bleiben im Browser der Studierenden (localStorage). Es werden keine Daten an einen Server gesendet.
