# Rust Artists 1.0 – Funktionsspezifikation

## Leinwand

Beim Start werden gängige quadratische und rechteckige Größen sowie benutzerdefinierte Maße angeboten. Die Zeichenfläche behält ihr Seitenverhältnis. Projektdateien bewahren Leinwandgröße und Ebeneneigenschaften.

## Werkzeuge und Ebenen

Der Pinsel nutzt Farbe, Größe und Deckkraft. Der Radierer entfernt Pixel auf der aktiven Ebene; die Pipette liest Farbe aus der zusammengesetzten Ansicht. Jede Ebene kann ausgewählt, verborgen, entfernt, in der Reihenfolge verschoben und mit eigener Deckkraft und Helligkeit dargestellt werden.

## Ansicht und Ausgabe

Drehung und Zoom sind reine Ansichtsänderungen. PNG-Export liefert die zusammengesetzte Leinwand mit Transparenz; die separate Kamerafunktion liefert dieselbe Zeichnung auf weißem Grund. Projekt speichern/laden erhält Ebenen und deren Einstellungen.

## Rückgängig

Zeichenschritte werden als Pixelzustand der jeweils bearbeiteten Ebene protokolliert und über Rückgängig/Wiederholen wiederhergestellt.
