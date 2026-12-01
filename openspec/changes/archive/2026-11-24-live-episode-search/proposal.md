## Why

Die Suche erfordert derzeit einen Klick auf „Suchen“, obwohl Nutzer bereits während der Eingabe Ergebnisse erwarten. Eine Live-Suche mit klaren Mindestlängen und einer direkt bedienbaren Trefferliste macht das Finden und Öffnen einer Folge schneller und erhält die bestehende Episodenansicht.

## What Changes

- Suche während der Eingabe statt über einen separaten „Suchen“-Button.
- Numerische Eingaben suchen ab einem Zeichen; alle anderen Eingaben ab zwei Zeichen. Unterhalb der jeweiligen Mindestlänge bleibt die bisherige Ansicht unverändert.
- Ein einzelner Treffer wird direkt in der bestehenden Episodenansicht angezeigt; mehrere Treffer erscheinen als anklickbare, bei Bedarf scrollbar begrenzte Liste.
- Auswahl und Klick außerhalb schließen die Trefferliste; der Suchtext bleibt bei einem Klick außerhalb erhalten und weiteres Tippen kann die Liste erneut öffnen.
- Eine Suche ohne Treffer zeigt eine verständliche Meldung.
- `Serie.json` und die Shuffle-Funktionen bleiben unverändert. Die Umsetzung bleibt bei HTML und JavaScript ohne Build-Tool und soll für Junior-Entwickler leicht nachvollziehbar sein.

## Capabilities

### New Capabilities

Keine.

### Modified Capabilities

- `episode-search`: Suchauslösung, Mindestlängen, Ergebnisdarstellung und Verhalten der Trefferliste werden spezifiziert.

## Impact

- Betroffen sind die bestehende Suchoberfläche und die JavaScript-Logik, die Suchergebnisse in der vorhandenen Episodenansicht öffnet.
- Keine Änderungen am Episodendatensatz `Serie.json`, an Shuffle-Funktionen, externen APIs oder Build-Werkzeugen.
