# Wia schaugs aus?

Statische Webseite (GitHub Pages, erreichbar unter tolwind.bz.it) mit aktuellen
Wetterdaten für Piloten in Südtirol und Umgebung. Es gibt keinen Server und keine
Datenbank: Eine GitHub Action holt die Messwerte und schreibt sie als JSON-Dateien
ins Repository, die Seite liest diese Dateien direkt.

## Seiten

- **Föhndiagramm** – Luftdruckdifferenz Bozen ↔ Innsbruck (mit Föhn-Schwellen) und Eyrs ↔ Landeck (ohne Schwellen), jeweils wahlweise als QNH oder QFF. Zusätzlich wählbar: Bruneck ↔ Jenbach und Bruneck ↔ Lienz (ohne Schwellen)
- **Live-Karte** – Wind an rund 190 Stationen (Pfeil, Ø-Wind, Böen, Verlauf, Detailansicht)
- **Ausgewählte Stationen** – Auswahl der wichtigsten Startplätze und Stationen
- **Föhnprognose**
- **Live-Tracking** – Links zu XContest und Burnair
- **Einstellungen** (im Menü aufklappbar) – *Konfigurieren* (Stationspaare, Startansicht der Karte, Auswahl und Reihenfolge der „Ausgewählten Stationen“, Konfiguration herunterladen und hochladen) und *Darstellung* (Textgröße in 3 Stufen)

## Aufbau

| Datei / Ordner | Zweck |
|---|---|
| `index.html` | Die gesamte Webseite (HTML, CSS und JavaScript in einer Datei) |
| `scripts/fetch-weather.mjs` | Holt die Messwerte aller Quellen und aktualisiert die Datendateien |
| `.github/workflows/fetch-weather.yml` | GitHub Action, die das Skript ausführt und die Daten committet |
| `data/history.json` | Verlauf für das Föhndiagramm (wird automatisch geschrieben) |
| `data/wind.json` | Windwerte aller Stationen der Live-Karte (wird automatisch geschrieben) |
| `manifest.json`, `icon-*.png`, `favicon.ico`, `splash-paraglider.png` | App-Installation auf dem Startbildschirm (PWA) |
| `logo.png`, `logo-flieger.png`, `logo-xcontest.png`, `logo-burnair.png` | Bilder der Seite |
| `CNAME` | Eigene Domain (tolwind.bz.it) für GitHub Pages |

### Einstellungen der Besucher

In den Auswahllisten stehen die bereits gewählten Einträge beim Öffnen oben. Unter „Ausgewählte Stationen“ werden nur die Quellen der gerade angezeigten Stationen genannt (eine Quelle voll sichtbar, mehrere eingeklappt).

Alle Einstellungen werden ausschließlich im Browser des Besuchers gespeichert (Local Storage, Schlüssel `tolwind-config-v1`), nicht auf dem Server. Standard ist die bisherige Ansicht. Beim ersten Besuch erscheint ein Hinweisfeld (keine Cookies, lokale Speicherung), das sich mit „Nicht mehr anzeigen“ dauerhaft ausblenden lässt. Die Datenschutz-Erklärung im Impressum nennt den lokalen Speicher ebenfalls.

**Profile:** Unten auf der Seite *Konfigurieren* lässt sich ein weiteres Einstellungsprofil anlegen (max. 10). Beim ersten zusätzlichen Profil muss die bisherige Konfiguration zuerst benannt werden; danach klappt sie zu und das neue Profil (Standardwerte, Name „Profil N“) ist geöffnet. Ab zwei Profilen erscheint oben *Konfiguration wählen*; Profile lassen sich umbenennen und löschen. Jedes Profil hat eigene Stationspaare, Kartenansicht, Stationsauswahl und Zoomstufe. Gespeichertes Format: `{active, profiles:[…]}`; ältere Einzel-Konfigurationen werden automatisch zu „Profil 1“ migriert. Export/Import (Version 2) enthält alle Profile; Version-1-Dateien werden weiter gelesen.

**Wichtig:** Der Ordner `data/` wird von der Action laufend überschrieben. Beim
Einspielen einer neuen `index.html` diesen Ordner nicht anfassen.

## Datenquellen

- **Südtirol** (97 Stationen, Wind und Luftdruck): [Bürgernetz Südtirol](https://daten.buergernetz.bz.it/)
- **Innsbruck, Landeck und weitere Stationen in Österreich:** [GeoSphere Austria](https://data.hub.geosphere.at/)
- **Schweiz:** MeteoSchweiz
- **Schweiz (Schnee- und Lawinenstationen):** SLF (IMIS)
- **Tirol:** lawinen.report (LWD Tirol)
- **Trentino:** Meteotrentino

Die Quelle, die Messintervalle und die Definition der Böen stehen auf der Seite
selbst (Quellen unter der Karte und in der Detailansicht einer Station).

## Wie die Daten aktualisiert werden

1. **cron-job.org** ruft alle 5 Minuten den `workflow_dispatch`-Endpunkt der GitHub-API
   auf. Der eigene `schedule`-Trigger von GitHub ist unzuverlässig und läuft nur als
   Fallback mit.
2. Die Action führt `scripts/fetch-weather.mjs` aus, das alle Quellen abfragt.
3. Die Action committet `data/history.json` und `data/wind.json`; GitHub Pages
   liefert die neuen Dateien aus.

Das Skript holt ausgefallene Zeitpunkte automatisch nach. Läuft ein Lauf zu lange,
wird er beim nächsten Trigger abgebrochen (`concurrency`-Gruppe `fetch-weather`,
Zeitlimit 5 Minuten).

### Zugriffsschlüssel für cron-job.org

cron-job.org braucht einen GitHub-Token (fine-grained, nur für dieses Repository,
nur Recht „Actions: Read and write"). Er steht **ausschließlich** im Header des
Cronjobs bei cron-job.org (`Authorization: Bearer <token>`) und gehört nie in den
Code, ins Repository oder in einen Chat. Läuft der Token ab, bleiben die Daten
stehen, bis ein neuer eingetragen ist.

## Anzeige-Regeln der Live-Karte

- **Verzögerung:** Ab 35 Minuten ohne neuen Wert bekommt eine Station einen gelben Ring,
  ab 65 Minuten einen roten. Gleichzeitig wird das Symbol blasser (60 % / 45 % / 30 % ab
  35 / 65 / 120 Minuten) und rückt hinter aktuelle Stationen.
- **Blinken der Windwerte:** gelb bei 10–12 km/h, orange bei 13–14, rot ab 30 km/h
  (Ø oder Böe) oder bei einem Unterschied Böe − Ø von 15 km/h oder mehr.
- **Inaktive Stationen:** Liefert eine Station 30 Tage lang keinen Wert, wird sie
  ausgeblendet. Die Daten werden weiter abgerufen, und die Station erscheint wieder,
  sobald Werte zurückkommen.

## Anpassen

- **Schwellenwerte „Föhn möglich":** `TABLE_PRE`, `TABLE_SOFT`, `TABLE_HARD` sowie
  `CHART_LINE_SOFT`, `CHART_LINE_HARD` in `index.html`.
- **Vorzeichen der Druckdifferenz:** Süden minus Norden bzw. Westen minus Osten (Bozen − Innsbruck,
  Eyrs − Landeck, Bruneck − Jenbach, Bruneck − Lienz); siehe Kommentare in `scripts/fetch-weather.mjs`.
- **Stationspaare:** Berechnung in `PAIRS` (`scripts/fetch-weather.mjs`), Auswahlliste der Seite in `PAIR_CATALOG` (`index.html`). Bei Jenbach und Lienz wird die GeoSphere-Stations-ID beim Lauf über die Metadaten gesucht (Name und Höhe); im Log steht die gefundene ID. Sie lässt sich bei Bedarf als `id` fest eintragen.
- **Zoomstufen:** Faktoren 1 / 1,15 / 1,3 (`ZOOM_LEVELS` und die Variable `--fs` in `index.html`).
- **QNH und QFF:** QFF ist der reduzierte Druck der Quellen (`LD.RED` beim Bürgernetz, `PRED` bei GeoSphere). QNH wird daraus mit Temperatur und Luftfeuchte berechnet (`qnhFromReduced` in `scripts/fetch-weather.mjs`). Die Reduktionshöhen der Stationen stehen in `PAIRS` (GeoSphere: Höhen laut ZAMG-Tabelle, z. B. Landeck 809 m, Innsbruck-Flughafen 585 m). Bei GeoSphere wird QNH zusätzlich aus dem Stationsdruck `P` gegengerechnet. Weicht es um mehr als 0,3 hPa ab, steht eine Warnung im Log der Action (und `qnhCheck` in `data/history.json`).
- **Länge des Verlaufs:** `MAX_ROWS` (Föhndiagramm, 96 Werte = 16 Stunden) und
  `MAX_WIND_ROWS` (Windkarte, 40 Werte, rund 6,5 Stunden) in `scripts/fetch-weather.mjs`.
- **Verzögerungsgrenzen und Deckkraft:** `staleLimits` und `staleOpacity` in `index.html`.
- **Neue Station aus den Zusatzquellen:** in `scripts/fetch-weather.mjs` zur jeweiligen
  Stationsliste (z. B. `EXTRA_GEOSPHERE`) hinzufügen.

## Lokal testen

```bash
node scripts/fetch-weather.mjs   # aktualisiert data/history.json und data/wind.json
python3 -m http.server 8000      # oder ein beliebiger lokaler Webserver
# dann im Browser: http://localhost:8000
```

## Neu aufsetzen (falls das Repository neu erstellt werden muss)

1. Ordner in ein öffentliches GitHub-Repository pushen (Actions und Pages bleiben so kostenlos).
2. Settings → Actions → General → „Workflow permissions" → **Read and write permissions**.
3. Settings → Pages → Source: *Deploy from a branch*, Branch `main` / `/ (root)`.
4. Eigene Domain: Datei `CNAME` im Hauptverzeichnis und die Domain bei Settings → Pages eintragen.
5. Actions → „Wetterdaten abrufen" → *Run workflow*, um die ersten Daten zu erzeugen.
6. Den Cronjob bei cron-job.org einrichten (siehe oben).
