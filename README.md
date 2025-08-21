# DVD-Filme – PWA (v1.4)
Installierbare Web-App zum Archivieren deiner DVD-Filme – offline, mit Kamera-Upload fürs Cover, **Favoriten**, **Duplikat-Erkennung** und **Trailer** (YouTube/Vimeo-Link oder kurzes lokales Video).

## Neue Features
- ★ **Favoriten**: Stern auf der Karte antippen. Filter „Nur Favoriten“ verfügbar.
- 🎨 **Farbiges Theme**: Moderner, kontrastreicher Stil.
- 🧭 **Duplikat-Erkennung**: Beim Speichern Warnung bei gleichem *Titel+Jahr* oder gleicher *Archive-Nr.*; Duplikate werden in der Liste markiert.
- 🎞️ **Trailer**: Feld für Trailer-URL (YouTube/Vimeo) **oder** kurzer Videoclip (lokal). Falls kein Trailer hinterlegt ist, öffnet ein Button eine YouTube-Suche.

## Felder pro Eintrag
- Titel, Genre, Erscheinungs-Jahr, Hauptdarsteller, Musik komponiert, Filmlänge (Min), Drehort, Foto von Cover, Archive-Nr., Trailer-URL/Video, Favorit

## Installation (iPhone, Safari)
1. Projekt auf Webserver (oder lokal via `python -m http.server`) starten.
2. In Safari öffnen → **Teilen** → **Zum Home-Bildschirm**.
3. App öffnen – funktioniert offline.

## Datenexport & -import
- Export: `dvd-filme-export.json`
- Import: JSON auswählen; Einträge mit gleicher ID werden überschrieben.

> Hinweis: Lokale Videos können viel Speicher belegen. Empfohlen &lt; 30 MB pro Clip.


## v1.6 Zusatzfunktionen
- 🏷️ **Mehrfach-Tag-Filter (Genre)**: Halte `Strg/Cmd` gedrückt und wähle mehrere Genres im Filter (ODER-Filter).
- ↕️ **Sortieren**: Titel, Jahr (auf/ab), Länge (auf/ab). Favoriten stehen weiterhin automatisch ganz oben.
- 🔎 **OMDb-Autovervollständigung**: Gib einen Titel ein, klicke „OMDb suchen“, wähle ein Ergebnis → Felder füllen sich, Poster wird als Cover importiert (falls möglich).
- ℹ️ Hinweis: OMDb liefert keine gesicherten Komponisten-Daten – das Feld „Musik komponiert“ bitte manuell prüfen.

