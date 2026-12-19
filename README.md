# Wiener Linien Live

[![Tests](https://github.com/fmatsch/wienerlinien-live/actions/workflows/tests.yml/badge.svg)](https://github.com/fmatsch/wienerlinien-live/actions/workflows/tests.yml)
[![Release](https://img.shields.io/github/v/release/fmatsch/wienerlinien-live?label=Download)](https://github.com/fmatsch/wienerlinien-live/releases/latest)
[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-blue.svg)](LICENSE)

**Projektseite: [fmatsch.github.io/wienerlinien-live](https://fmatsch.github.io/wienerlinien-live/)** · **Im Browser: [fmatsch.ist/wienerlinien](https://fmatsch.ist/wienerlinien/)**

Berechnete Live-Positionen aller Wiener U-Bahn-Züge (U1, U2, U3, U4, U6), von 27 Straßenbahnlinien, von Bussen und (nur nach Fahrplan) der S-Bahn auf einer Karte.
Die Wiener Linien liefern keine GPS-Daten, nur Abfahrtsprognosen pro Haltepunkt. Die Züge werden daraus rekonstruiert.
Privates, inoffizielles Projekt. Die Apps enthalten alles Nötige und brauchen nur eine Internetverbindung.

## Fertige Apps herunterladen

| Plattform | Datei | Update |
|---|---|---|
| macOS (Apple Silicon) | [`Wiener-Linien-Live-mac-arm64.dmg`](https://github.com/fmatsch/wienerlinien-live/releases/latest/download/Wiener-Linien-Live-mac-arm64.dmg) | App meldet neue Version und öffnet den Download |
| macOS (Intel) | [`Wiener-Linien-Live-mac-x64.dmg`](https://github.com/fmatsch/wienerlinien-live/releases/latest/download/Wiener-Linien-Live-mac-x64.dmg) | wie oben |
| Windows | [`Wiener-Linien-Live-win-x64.exe`](https://github.com/fmatsch/wienerlinien-live/releases/latest/download/Wiener-Linien-Live-win-x64.exe) | automatisch im Hintergrund |
| Raspberry Pi / Linux | [`wienerlinien-live-hackberry.tar.gz`](https://github.com/fmatsch/wienerlinien-live/releases/latest/download/wienerlinien-live-hackberry.tar.gz) | lädt, prüft und installiert selbst |

Die Apps sind nicht signiert: macOS beim ersten Start Rechtsklick → Öffnen, Windows SmartScreen „Weitere Informationen → Trotzdem ausführen“.
Meldet macOS stattdessen, die App sei „beschädigt“ (Gatekeeper, die App ist nicht beglaubigt), hilft im Terminal:
`xattr -cr "/Applications/Wiener Linien Live.app"`
Prüfsummen: `SHA256SUMS.txt` in jedem Release.

**Hackberry / Raspberry Pi** (nur Python 3 und Chromium nötig, kein sudo):

```bash
tar xzf wienerlinien-live-hackberry.tar.gz
./wienerlinien-live/install.sh      # legt auch ein Symbol auf dem Desktop an
```

## Update-Schleife

Alle Apps prüfen 10–15 Sekunden nach dem Start und danach alle 6 Stunden die neueste GitHub-Release.
Die Seite zeigt dazu ein Banner (`/_app.json` der lokalen Wrapper-Server).

* **Windows:** `electron-updater` lädt im Hintergrund und installiert beim Beenden (oder per „Neu starten“).
* **macOS:** Squirrel.Mac akzeptiert nur Apps mit bezahltem Apple-Zertifikat, deshalb Hinweis plus Download.
* **Hackberry:** lädt `wienerlinien-live-hackberry.tar.gz`, prüft SHA-256 gegen `SHA256SUMS.txt`, ersetzt sich
  (mit Rollback bei Fehlern) und startet nach „Neu starten“ neu.

## Bus

Dritter Modus im Umschalter oben links (`/#bus`). Bei rund 115 Buslinien gibt es keine Chip-Leiste für alle: Linien werden über
das Feld „+ Linie“ ausgewählt (Eingabe oder Auswahlliste, höchstens 12 gleichzeitig, beim 13. fällt die älteste heraus).
Die Auswahl wird gemerkt, Standard ist 13A und 48A. Der Server fragt nur die gewählten Linien ab (Limit: höchstens 300 Haltepunkte
pro Zyklus). Das Netz wird mit `scripts/build_surface.py bus` aus GTFS und Live-Daten gebaut. **Nachtbusse (N…)** sind seit v1.1.1 dabei (19 Linien, N23 fehlt):
sie wurden nachts mit `scripts/run_night_build.py` gebaut, tagsüber lassen sich ihre Haltestellen nicht den Live-Haltepunkten zuordnen. Genauigkeit: wie bei der
Straßenbahn, eher schlechter (Straßenverkehr).

## S-Bahn (nur Fahrplan)

Vierter Modus im Umschalter (`/#sbahn`). Für die S-Bahn gibt es keine offene Echtzeit-Schnittstelle, die Wiener Linien führen S1–S80
mit `Realtime=0`, und die ÖBB bieten über data.oebb.at nur Fahrplandaten. Die Positionen kommen deshalb **ausschließlich aus dem
ÖBB-Fahrplan** (GTFS, 10 Linien S1, S2, S3, S4, S7, S40, S45, S50, S60, S80, 2437 Fahrten). Verspätungen, Ausfälle und Umleitungen
sieht man nicht. Die Markierungen sind hohl und gestrichelt, in der Statuszeile steht „nur Fahrplan, keine Echtzeit“.
Der Server rechnet die Positionen bei jeder Abfrage aus dem Fahrplan (`backend/schedule.py`), es wird nichts bei den Wiener Linien
oder ÖBB abgefragt. Bei Linien mit Abzweigen (z. B. S2, S1 nach Marchegg) liegt nur die längste Strecke als Geometrie vor, Fahrten
auf den anderen Ästen verschwinden an der Abzweigung.

Der Fahrplan (Fahrplanperiode 2026/27) gilt bis **11.12.2027**; danach muss er neu gebaut werden. Der Download braucht die Bestätigung der ÖBB-Nutzungsbedingungen
im Portal (https://data.oebb.at/de/datensaetze~soll-fahrplan-gtfs~), deshalb gibt es dafür kein automatisches Setup:

```bash
python3 -I scripts/build_sbahn.py <entpacktes GTFS-Verzeichnis>      # schreibt backend/data/network_sbahn.json + timetable_sbahn.json
```

## Aufbau

```
web/              Frontend (Leaflet): Karte, Netzplan, Debug-Panel, Update-Banner
backend/          Engine (Positionsberechnung), Poller + Cache + HTTP-API (nur Standardbibliothek)
backend/data/     Netze: network.json (U-Bahn), network_tram.json (Straßenbahn), network_bus.json (Bus), network_sbahn.json + timetable_sbahn.json (S-Bahn)
app/              Electron-App für macOS und Windows
hackberry/        Starter + Installer für Raspberry Pi / Linux (Chromium-App-Fenster)
scripts/          Datenaufbereitung (GTFS → Netz: build_network.py U-Bahn, build_surface.py Straßenbahn/Bus), Pilot- und Messskripte
deploy/           systemd-Unit und Caddy-Snippet für den API-Server
docs/             GitHub-Pages-Projektseite
```


## Entwickeln

```bash
make run        # lokal: http://127.0.0.1:4731
make test       # Tests inkl. Replay aufgezeichneter API-Antworten
make record     # Server, der jede rohe API-Antwort nach recordings/ schreibt
make setup      # GTFS-Daten laden und Netze neu bauen (~90 MB Download)

cd app && npm install && npm start     # Desktop-App
```

Release: Tag `vX.Y.Z` pushen, GitHub Actions baut macOS (arm64, x64), Windows und das Hackberry-Paket und veröffentlicht sie.

## Wie die Positionen entstehen

1. `monitor?stopId=…` der Wiener Linien für alle Haltepunkte der Linien, gebündelt (100 IDs pro Request).
2. Pro Linie und Richtung werden Abfahrten benachbarter Stationen per monotonem Matching verkettet
   (Abfahrt in Station *i* + Fahrzeit ≈ Abfahrt in Station *i+1*, Toleranz 110 s). Jede Kette ist ein Zug.
3. Der Kopf der Kette (erste Station, die der Zug noch nicht verlassen hat) bestimmt die Position: in der Station
   (Rest ≤ Haltezeit) oder zwischen zwei Stationen (Anteil aus Restzeit / Fahrzeit).
4. Der Server liefert pro Zug einen Fahrplan aus Wegpunkten; der Browser interpoliert flüssig dazwischen.
5. Identitäten über Polls: Nearest-Neighbour auf der Linienposition. Züge, die an die letzte Station mit Daten
   heranfahren, laufen als „Ghost“ bis zur Ankunft weiter.
6. Fehlen Daten, wird der Zug ausgeblendet statt falsch gezeigt.

Befunde zur API: `vehicle.onStop` ist bei U-Bahn und Straßenbahn nicht befüllt (der Code nutzt es, sobald es erscheint).
Die API antwortet mit `Abfragelimit erreicht` (HTTP 403, Code 316), wenn zu viele Haltepunkte in kurzer Zeit abgefragt
werden (gemessen: ~420 IDs/min dauerhaft ok). Alle Poller teilen sich deshalb einen Token-Bucket (6,5 IDs/s), und die
Straßenbahn fragt nur die gerade eingeblendeten Linien ab.

## Datenquellen und Rechtliches

Stadt Wien – data.wien.gv.at / Wiener Linien (CC BY 4.0), Grundkarte basemap.at (CC BY 4.0).
S-Bahn-Fahrplan: ÖBB-Personenverkehr AG, data.oebb.at (CC BY 4.0), bearbeitet (Auswahl der Wiener S-Bahn-Linien, Zuordnung der Halte zur Streckengeometrie, Berechnung der Positionen).
Kein offizielles Angebot der Wiener Linien; die Positionen sind berechnet und keine verbindliche Auskunft.
