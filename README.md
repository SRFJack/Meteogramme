# Meteogramme

Kleine Webseite, um Meteogramme auf met.metweb.ch mit zwei Klicks zu öffnen: Modell und Lauf wählen, Ort auf der Karte antippen.

## Funktionen

- **Modelle:** ECMWF, GFS, AIFS, ICON-CH2 (Standard), EURO1k, ICON-D2, ICON-CH1
- **Ensembles:** ECMWF-ENS, GFS-ENS, AIFS-ENS (15 Orte, je 15 Grafiken)
- **Läufe:** Vorausgewählt ist der neueste vollständige Lauf
- **Karte:** Marker nach Ortshöhe gefärbt
- **Galerie:** mehrere Orte, Modellvergleich oder die vier letzten Läufe nebeneinander
- **Handy und Tablet:** angepasste Ansicht, als App installierbar
- **Modelle:** ECMWF, GFS, AIFS, ICON-CH2 (Standard), EURO1k, ICON-CH1, ICON-D2
- **Läufe:** Vorausgewählt ist der neueste vollständige Lauf; zur Wahl stehen die letzten 5 Läufe, «neuester Lauf» springt zurück; Läufe, die erst teilweise da sind, sind als «(nur Favoriten)» bzw. «(im Aufbau)» markiert
- Alle Ensembles werden gleich spät angeboten wie ECMWF-ENS.

Die Bedienung ist auf der Seite unter **Hilfe** beschrieben. Für die Meteogramme braucht es ein Login auf met.metweb.ch.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | die ganze Seite (HTML, CSS, JavaScript) |
| `lowest_point_EURO1k.csv` | Orte der Modelle mit Koordinaten und Höhe |
| `manifest.webmanifest` | Angaben für die Installation als App |
| `icon.svg`, `icon-192.png`, `icon-512.png` | App-Icon |

Es gibt keinen Build-Schritt. Die Kartenbibliothek [Leaflet](https://leafletjs.com/) 1.9.4 wird von unpkg geladen, die Karte kommt von [OpenStreetMap](https://www.openstreetmap.org/copyright).

## Orte pflegen

| `lowest_point_<Modell>.csv` | Orte je Lokalmodell (EURO1k, ICONCH1, ICONCH2, ICOND2) mit Koordinaten und Höhe |

Die Datei des Modells ersetzen, die Seite neu laden. Kein Eingriff in den Code nötig.
```
location,code,lat,lon,elev_m
Bern,BRN,46.94,7.45,531.0
#Jona,JON,47.21,8.82,399.0
```

- `code` muss dem Kürzel im Dateinamen des Meteogramms entsprechen.
- Zeilen mit `#` am Anfang werden ausgelassen.
- `elev_m` bestimmt die Markerfarbe.
- Trennzeichen ist Komma oder Strichpunkt.
- Schreibweisen mit Umlaut oder Akzent stehen in `index.html` unter `displayNames`.

## Lokal testen

Ein Doppelklick auf `index.html` genügt nicht: Der Browser darf so die CSV nicht lesen, und OpenStreetMap sperrt Abrufe ohne Referer. Stattdessen im Ordner einen Webserver starten:

```
python3 -m http.server 8000
```

Unter Windows `py` statt `python3`. Dann `http://localhost:8000` öffnen.

## Veröffentlichen

Alle Dateien gehören in denselben Ordner eines Webservers, zum Beispiel GitHub Pages. Die Mouse-over-Vorschau ist nur aktiv, wenn die Seite selbst auf `met.metweb.ch` liegt.

## Anpassen (in `index.html`)

| Name | Zweck |
|---|---|
| `favoriteCities` | Orte, deren Meteogramme zuerst gerechnet werden |
| `globalCities` | Orte der Globalmodelle |
| `MODELS` | Laufintervall und Verfügbarkeit in Minuten nach Laufzeit |
| `ENSEMBLES`, `ENS_TIMING`, `ensembleCities`, `ENS_CHARTS` | Ensembles, ihre Zeiten, Orte und Grafiken |

## Galerie

Die Meteogramme sind passwortgeschützt. Die Galerie wird deshalb durch ein Lesezeichen im Tab von met.metweb.ch aufgebaut (Einrichtung siehe Hilfe). Ändert sich die Funktion `meteogrammGalerie`, muss das Lesezeichen neu angelegt werden.

## Grenzen

- Die Verfügbarkeitszeiten sind Erfahrungswerte; ausbleibende Läufe erkennt die Seite nicht.
- Die Laufzeiten der Ensembles sind wie beim jeweiligen Hauptmodell angenommen.
- Alle Ensembles werden gleich spät angeboten wie ECMWF-ENS (eigene Zeiten in `ENS_TIMING`).
