# Rust Artists

Rust Artists ist eine lokale Zeichen-App für den Desktop-Browser, gestaltet nach der gezeigten Rust-Zeichenoberfläche. Die App besteht aus einer eigenständigen HTML-Datei und braucht weder Installation noch Netzwerkzugriff.

## Starten

- Doppelklicke auf `Start Rust Artists.lnk` auf dem Desktop oder öffne `app/index.html` in Edge, Chrome oder Firefox.
- Für ein neues Bild wählst du beim Start eine Leinwandgröße oder gibst eigene Maße zwischen 32 und 4096 Pixeln ein.
- Stifteingabe und Druckstärke funktionieren, sofern Tablet, Treiber und Browser Druckwerte über Pointer Events bereitstellen.

## Projektstruktur

- `app/index.html` – aktuelle App-Quelle und direkt startbare Anwendung
- `release/v1.0.0/` bis `release/v1.0.4/` – archivierte Release-Kopien
- `Projektverlauf.md` – nachvollziehbare Meilensteine und Versionsstand
- `1. Vision/` bis `10. Veröffentlichungsplan/` – Produktunterlagen nach dem Projekt-Compass-Prinzip
- `Assets/`, `Screenshots/`, `Testing/` – Material, UI-Abbildungen und Prüfnotizen
- `.git/` – lokaler Versionsverlauf; es ist kein Remote eingerichtet

## Werkzeuge und Funktionen

Pinsel, Radierer und Pipette; Tablet-Druck; Pinselgröße, Abstand und Deckkraft; Rust-Farbpalette, editierbares Hex-Feld, Favoriten und zuletzt verwendete Farben (lokal gespeichert); Ebenen mit Sichtbarkeit, Deckkraft und Helligkeit; Ebenenreihenfolge; Rückgängig/Wiederholen; PNG-Export; Projektdateien; Leinwandformate; Ansicht drehen und zoomen; Kamera-Aufnahme als PNG.

## Dateien speichern

- **Als PNG exportieren** speichert die Leinwand transparent.
- **Kamera** speichert `aufnahme.png` mit weißem Hintergrund.
- **Projekt speichern** speichert Ebenen, Größe, Sichtbarkeit, Deckkraft und Helligkeit in einer `.rustartists.json`-Datei.

Die Zeichen- und Projektdaten bleiben lokal. Die App lädt keine Dateien hoch.

## Version

7 echte Pinseltypen mit unterschiedlichen Strichformen und Texturen (weich, Airbrush, rund, eckig, Kreide, Spray, Spritzer); Größe, Abstand, Deckkraft und Tablet-Druck.

Aktueller dokumentierter Stand: **Rust Artists 1.0.4**. Siehe `Projektverlauf.md` und `release/README.md`.

