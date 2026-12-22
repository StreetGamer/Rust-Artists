# Testnotizen

## Rust Artists 1.0.1 – lokaler Smoke-Test

Im Microsoft Edge wurde die lokale App geöffnet. Folgende UI-Aktionen wurden ausgelöst und in der Oberfläche beobachtet:

- Neue 512×512-Leinwand erstellt.
- Pinsel-Eingabe und Undo-Schaltfläche verwendet.
- Ebene hinzugefügt; Deckkraft auf 50 % und Helligkeit auf 140 % gesetzt.
- Ebenenreihenfolge und Sichtbarkeit verändert.
- Ansicht um 90° gedreht, per Mausrad gezoomt und mit Reset zurückgesetzt.
- PNG-Export, Kamera-Aufnahme und Projektspeicherung ausgelöst. Edge zeigte die Dateien `zeichnung (1).png`, `aufnahme.png` und `zeichnung.rustartists.json` in den Downloads.

## Noch nicht vollständig verifiziert

- Öffnen/Importieren einer gespeicherten Projektdatei ließ sich wegen eines Browsersteuerungsfehlers nicht abschließen: `point (1711, 57) is over msedge.exe "", not target window msedge.exe "Rust Artists — Digital Studio und 1 weitere Seite - Persönlich – Microsoft Edge"`. Nach erneuter Fensterauswahl trat derselbe Fehler erneut auf; die UI-Automation wurde danach beendet.
- Ein echtes Grafiktablet und dessen Druckwerte waren nicht Teil des Tests.
- Farbwahl, Radierer und vollständiges Rückgängig/Wiederholen wurden nicht visuell pixelgenau verifiziert.

## Prüfungen bei Gelegenheit

- Projektdatei erneut laden und Ebenen sowie 0-%-Helligkeit kontrollieren.
- Mit Grafiktablet Stiftspitze, Druckstufen und Radierer-Ende prüfen.
- Farbwähler, Radierer, Tastenkürzel, Import und erneutes Exportieren gegenprüfen.

## Rust Artists 1.0.4 – Startdialog

- Lokale Fassung in Edge geöffnet.
- 64 × 64 ausgewählt; Breite und Höhe änderten sich auf 64.
- „Leinwand erstellen“ schloss den Dialog; die Statusanzeige zeigte 64 × 64.
