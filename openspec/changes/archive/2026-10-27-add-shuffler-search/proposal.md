## Why

Der Shuffler zeigt derzeit zufällige Folgen, bietet aber keine direkte Möglichkeit, eine bestimmte Folge zu finden. Eine Suche nach Nummer oder Titel macht den vorhandenen Episodendatensatz direkt nutzbar, ohne zusätzliche Datenquellen oder Build-Schritte einzuführen.

## What Changes

- Eine Suchleiste ermöglicht die Suche nach exakter Folgenummer (auch als Texteingabe) und nach Titeltext ohne Beachtung der Groß-/Kleinschreibung.
- Titelsuchen zeigen alle passenden Folgen als auswählbare Treffer; die Auswahl öffnet die Folge in der bestehenden Ergebnisansicht.
- Eine gefundene Folge zeigt Cover, „Nummer: Titel“, optional den Spotify-Link und zusätzlich die Beschreibung.
- Leere Eingaben lösen keine Suche aus; Suchanfragen ohne Treffer zeigen eine verständliche Meldung.
- Umsetzung bleibt bei HTML und JavaScript ohne Build-Tool; `Serie.json` wird nicht verändert.

## Capabilities

### New Capabilities

- `episode-search`: Suche, Trefferliste und Anzeige einer ausgewählten Folge im Shuffler.

### Modified Capabilities

## Impact

- Betroffene Oberfläche und Logik: `index.html`.
- Datengrundlage: vorhandene Felder `serie[].nummer`, `serie[].titel`, `serie[].beschreibung`, `serie[].links.cover` und `serie[].links.spotify` in `Serie.json`; die Datei bleibt unverändert.
- Keine neuen Abhängigkeiten und kein Build-Schritt.
