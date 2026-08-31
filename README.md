# PizzaPlan

Kleine installierbare PWA für iPhone und Desktop. Aus **Backzeitpunkt** und **Anzahl Pizzen** werden Rezept, Maschinenchargen und der komplette Poolish-/Gär-Zeitplan berechnet.

## Rezeptbasis

Standardcharge für 6 Teiglinge:

- Poolish: 190 g Mehl, 190 g Wasser, 0,5 g Trockenhefe, 3 g Honig
- Hauptteig: 820 g Mehl, 446 g Wasser, 26 g Salz
- ca. 63 % Hydration
- ca. 279 g pro Teigling
- maximale Maschinencharge: 6 Teiglinge

Die App skaliert beliebige Mengen automatisch und teilt größere Mengen in 6er-Chargen auf.

## Dateien

- `index.html` – komplette App-Oberfläche und Berechnungslogik
- `manifest.webmanifest` – PWA-Metadaten
- `service-worker.js` – Offline-Cache
- `icons/` – iPhone-/PWA-Icons und Favicon

## Auf GitHub Pages veröffentlichen

1. Neues GitHub-Repository erstellen, z. B. `pizzaplan`.
2. Den **Inhalt dieses Ordners** ins Repository hochladen. `index.html` muss direkt im Repository-Hauptverzeichnis liegen.
3. In GitHub zu **Settings → Pages** gehen.
4. Unter **Build and deployment**: `Deploy from a branch` wählen.
5. Branch `main`, Ordner `/ (root)` wählen und speichern.
6. Nach kurzer Zeit erscheint die GitHub-Pages-Adresse.

## Auf dem iPhone installieren

1. GitHub-Pages-Adresse in **Safari** öffnen.
2. Auf **Teilen** tippen.
3. **Zum Home-Bildschirm** auswählen.
4. **Hinzufügen** bestätigen.

Danach startet PizzaPlan wie eine kleine eigenständige App. Der Service Worker hält die wichtigsten Dateien auch offline verfügbar.

## Zeitlogik

Der optimale Ablauf wird rückwärts vom Backstart berechnet. Bei 18 Pizzen / 3 Chargen entspricht er ungefähr:

- Poolish ansetzen: T − 42 h 40 min
- Poolish nach 40 min bei 3–4 °C kalt stellen
- Hauptteige: T − 20 h 30 min, 3 Chargen nacheinander
- kalte Stockgare ab T − 19 h 30 min
- Teiglinge formen: T − 5 h
- davon etwa 2 h weiter kühl
- warme Stückgare: T − 3 h bei 20–22 °C
- Ofen vorheizen: T − 1 h
- Backstart: T

Wichtige Kontrolle: Bei der Stockgare nicht auf Verdopplung warten. Ziel sind ungefähr **+50–70 % Volumen**.
