# PizzaPlan

Kleine installierbare PWA für iPhone und Desktop. Aus **Backzeitpunkt**, **Anzahl Teiglinge** und optionaler **Teiglingsmasse** werden Rezept, Maschinenchargen und der komplette Poolish-/Gär-Zeitplan berechnet.

## Rezeptbasis

Das Grundrezept verwendet exakt **1.000 g Gesamtmehl**:

- Poolish: 190 g Mehl, 190 g Wasser, 0,5 g Trockenhefe, 3 g Honig
- Hauptteig: 810 g Mehl, 440 g Wasser, 26 g Salz
- 63 % Hydration
- 2,6 % Salz
- Gesamtteig: ca. 1.660 g
- ohne Masse-Vorgabe: **7 Teiglinge à ca. 237 g**

Wird eine andere Teiglingsmasse eingegeben, skaliert die App die Zutaten auf **genau die eingegebene ganze Anzahl an Teiglingen**. Es entstehen also keine Angaben wie „6,78 Teiglinge“.

Die Maschinenchargen werden so aufgeteilt, dass pro Charge ungefähr maximal 1,7 kg Teig verarbeitet werden. Damit passen das 1-kg-Grundrezept sowie z. B. 6 Teiglinge à 280 g noch in eine Charge.

## Zeitlogik

Der Ablauf wird rückwärts vom Backstart berechnet. **Alle aktiven Arbeitsschritte werden automatisch zwischen 07:00 und 22:00 Uhr gelegt.** Wenn ein idealer Schritt nachts läge, verlängert PizzaPlan stattdessen eine passive Kühlphase.

Zielwerte:

- Poolish: ca. 40 min bei 20–22 °C, danach 3–4 °C
- Hauptteig: Ziel-Teigtemperatur 21–23 °C
- Stockgare: 3–4 °C, nur ca. +50–70 % Volumenzunahme
- Stückgare: zunächst kalt, anschließend ca. 3 h bei 20–22 °C
- Pizzaofen: Stein etwa 400–430 °C und windgeschützt

Bei ungewöhnlich frühen/späten Backzeiten zeigt die App Hinweise, wenn sich warme Stückgare, Poolish-Zeit oder Vorheizzeit deutlich vom Ideal entfernen.

## Dateien

Alle Dateien können direkt im Hauptverzeichnis des GitHub-Repositories liegen:

- `index.html`
- `manifest.webmanifest`
- `service-worker.js`
- `apple-touch-icon.png`
- `icon-192.png`
- `icon-512.png`
- `icon-maskable-512.png`
- `favicon.ico`

## Auf GitHub Pages veröffentlichen

1. Dateien in das Repository hochladen. `index.html` muss direkt im Hauptverzeichnis liegen.
2. **Settings → Pages** öffnen.
3. Unter **Build and deployment**: `Deploy from a branch`.
4. Branch `main`, Ordner `/ (root)` wählen und speichern.
5. Nach dem Deployment die GitHub-Pages-Adresse öffnen.

## Auf dem iPhone installieren

1. GitHub-Pages-Adresse in **Safari** öffnen.
2. **Teilen** antippen.
3. **Zum Home-Bildschirm** auswählen.
4. **Hinzufügen** bestätigen.

Nach einem Update kann iOS noch eine ältere Offline-Version zwischenspeichern. In diesem Fall die Seite in Safari neu laden; falls nötig die Home-Screen-App einmal löschen und neu hinzufügen.


## Version 1.2
- Backzeitpunkt auf iPhone in separate Datum-/Uhrzeitfelder aufgeteilt, damit kein Feld mehr über den Kartenrand hinausragt.
- Alle aktiven Teig-Arbeitsschritte werden zwischen 07:00 und 22:00 eingeplant; passive Kühl- und Garephasen dürfen über Nacht laufen.
- Grundrezept auf exakt 1.000 g Gesamtmehl angepasst: 190 g Poolish-Mehl + 810 g Hauptteig-Mehl, 63 % Hydration, 2,6 % Salz.
- Standard: 7 ganze Teiglinge mit automatisch ermittelter Masse (~237 g).
- Optional kann die gewünschte Teiglingsmasse angegeben werden; die Anzahl der Teiglinge bleibt immer ganzzahlig.
