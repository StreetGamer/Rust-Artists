# Rust Artists – Projektverlauf

Dieses Dokument protokolliert die Entwicklung und die im Projektordner gespeicherten Versionen. Seit der Projektfassung RustPainter 1.0.0 wird der vollständige Quellstand zusätzlich mit lokalem Git versioniert.

## Verbindlicher Stand

- `app/index.html` ist die aktive, direkt startbare App.
- `release/v1.0.0/index.html` ist der archivierte Quellstand von Version 1.0.0.
- Die nummerierten Entwicklungsmeilensteine unten fassen Änderungen aus der gemeinsamen Erstellung zusammen. Von den Zwischenständen wurden damals keine eigenen Dateien archiviert; die erste gespeicherte vollständige Release-Kopie ist v1.0.0.
- Änderungen ab v1.0.0 werden als neue Release-Kopie und als Git-Änderung festgehalten.

## Entwicklungsschritte

### 0.1.0 – Erste Zeichen-App

Eigenständige Browser-App mit Rust-inspirierter Oberfläche, Stift-/Maus-Zeichnen, Pointer-Druck, Pinsel, Radierer, Pipette, Farbwahl, Ebenen-Grundfunktion, Undo/Redo und PNG-Ausgabe.

### 0.2.0 – Leinwand und Ebenen

Auswahl gängiger Leinwandformate beim Start und freie Maße; Ebenen auswählen und sichtbar schalten; Helligkeit und Deckkraft je Ebene; Ebenen nach vorn/hinten ordnen; Rückgängig/Wiederholen für Zeichenschritte auf der betroffenen Ebene.

### 0.3.0 – Ansichtssteuerung

Ansicht in 90-Grad-Schritten drehen, per Mausrad zoomen und zurücksetzen; separate Kamera-Schaltfläche für eine PNG-Aufnahme mit weißem Hintergrund.

## RustPainter 1.0.0 – Erste vollständige Projektfassung

- Vollständige aktuelle App unter `app/index.html` und unveränderte Release-Kopie unter `release/v1.0.0/index.html`.
- Compass-artige Projektdokumentation, README, lokale Versionsverwaltung und Desktop-Startverknüpfung ergänzt.
- Bestehender Screenshot in `Screenshots/` wurde beibehalten.
- Projektordner: `Rust Artists` auf dem Desktop.

## Versionsregeln ab 1.0.0

Bei einer neuen veröffentlichungsfähigen Änderung wird `app/index.html` aktualisiert, eine neue nummerierte Kopie unter `release/vX.Y.Z/` erstellt, dieses Dokument und `release/README.md` ergänzt und der vollständige Quellstand lokal in Git committet. Kleinere Fehlerkorrekturen erhöhen die Patch-Version; neue Funktionen erhöhen die Minor-Version.

## 1.0.1 – Umbenennung zu Rust Artists

- App und Desktop-Projektordner heißen jetzt **Rust Artists**.
- `release/v1.0.0/` bleibt als vorherige archivierte Fassung bestehen; `release/v1.0.1/` enthält den umbenannten Stand.
- Die Veröffentlichung erfolgt als eigenes Cloudflare-Pages-Projekt und umfasst nur die ausführbare App-Datei.

## 1.0.2 – Farbpalette, Favoriten und Hex-Eingabe

- Die Farbsektion enthält jetzt eine Rust-inspirierte Palette in vier Helligkeitsstufen.
- Drei Auswahlbereiche schalten zwischen Rust-Palette, Favoriten und zuletzt gewählten Farben um.
- Favoriten lassen sich mit dem Stern speichern und in der Favoritenansicht entfernen.
- Ein Hex-Feld akzeptiert Farbwerte wie `#AABBCC` oder `AABBCC`.
- Favoriten und Farbverlauf bleiben lokal im Browser gespeichert.
- Vollständige Release-Kopie: `release/v1.0.2/index.html`; Upload-Paket: `release/v1.0.2/RustArtists-v1.0.2.zip`.

## 1.0.3 – Echte Pinseltypen

- Die sieben Pinsel-Schaltflächen wählen eigenständige Strichformen: weicher Rundpinsel, Airbrush, harter Rundpinsel, Quadratpinsel, Kreide, Spray und Spritzer.
- Pinseltyp, Pinselgröße, Abstand, Deckkraft und Stiftdruck wirken auf den gezeichneten Strich.
- Der Radierer bleibt ein eigener runder Radierer; die Pinselwahl ändert nicht mehr bloß die Größe.
- Release-Kopie: `release/v1.0.3/index.html`; Direktupload-Paket: `release/v1.0.3/RustArtists-v1.0.3.zip`.

## 1.0.4 – Leinwanddialog zuverlässig starten

- Leinwandgrößen lassen sich wieder auswählen und werden in die benutzerdefinierten Maßfelder übernommen.
- Ein separater, robuster Startdialog-Handler öffnet die gewählte Leinwand auch dann, wenn ein anderer UI-Bereich beim Laden ausfällt.
- Lokal in Edge geprüft: 64 × 64 ausgewählt, Werte übernommen, Dialog geschlossen und Leinwand erstellt.
- Release-Kopie: `release/v1.0.4/index.html`; Upload-Paket: `release/v1.0.4/RustArtists-v1.0.4.zip`.
