## Why

Nach dem Schließen einer Mehrfachtrefferliste bleibt der Suchtext derzeit im Eingabefeld stehen. Das Leeren des Felds beim Schließen sorgt für einen klaren Ausgangspunkt für die nächste Suche.

## What Changes

- Das Suchfeld wird geleert, wenn eine geöffnete Trefferliste durch Auswahl eines Eintrags oder durch einen Klick außerhalb geschlossen wird.
- Das Verhalten bei einem einzelnen Treffer und bei einer Meldung ohne Treffer bleibt unverändert, da in diesen Fällen keine Mehrfachtrefferliste geschlossen wird.

## Capabilities

### New Capabilities

Keine.

### Modified Capabilities

- `episode-search`: Suchtext wird beim Schließen einer geöffneten Mehrfachtrefferliste gelöscht.

## Impact

- Betroffen ist die bestehende HTML/JavaScript-Suchoberfläche des Shufflers.
- Keine Änderungen an `Serie.json`, Shuffle-Funktionen, APIs oder Build-Werkzeugen.