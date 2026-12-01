## Context

Siehe `proposal.md` für die Motivation und `specs/episode-search/spec.md` für das erwartete Verhalten. Die bestehende Suchoberfläche verwaltet eine Trefferliste und ein separates Episodenergebnis. Die Änderung betrifft ausschließlich den Zustand des Suchfelds beim Schließen der geöffneten Mehrfachtrefferliste.

## Goals / Non-Goals

**Goals:**

- Das Suchfeld bei Auswahl eines Listeneintrags und bei einem Klick außerhalb leeren.
- Das automatische Öffnen eines einzelnen Treffers und die Anzeige ohne Treffer unverändert lassen.

**Non-Goals:**

- Suchfilter, Mindestlängen, Episodendarstellung oder Shuffle-Verhalten ändern.
- Das Suchfeld bei jedem Ergebniswechsel oder bei jedem Schließen eines beliebigen Ergebniszustands leeren.

## Decisions

- **Das Leeren gehört zum expliziten Schließen der Mehrfachtrefferliste.** Beide Schließwege, Eintragsauswahl und Klick außerhalb, müssen denselben sichtbaren Effekt auf das Suchfeld haben. Eine neue Suche beginnt anschließend mit der nächsten Eingabe im leeren Feld.
- **Das Schließen der Liste wird von Ergebniswechseln ohne Liste getrennt behandelt.** Ein einzelner Treffer wird direkt angezeigt und eine Suche ohne Treffer zeigt eine Meldung; diese Übergänge sollen den Text nicht löschen. So wird das neue Verhalten nicht versehentlich auf Zustände ausgeweitet, die keine geöffnete Trefferliste schließen.
- **Die bestehende Such- und Episodenlogik bleibt unverändert.** Nur die Behandlung des Eingabefelds bei den beiden Schließwegen wird ergänzt; eine neue Abstraktion oder Abhängigkeit ist dafür nicht nötig.

## Risks / Trade-offs

- [Ein Listener könnte auch bei einem Ergebniswechsel die Feld-leeren-Logik auslösen] → Listenschließen von Einzel- und Keine-Treffer-Renderpfaden getrennt halten und diese Übergänge gezielt testen.
- [Auswahl- und Außenklickbehandlung könnten unterschiedliche Zustände hinterlassen] → Beide Szenarien prüfen: Liste verschwindet und das Eingabefeld ist leer.
- [Leeren beim Klick auf das Suchfeld könnte überraschend wirken] → Das ist Teil des gewünschten Außenklick-Verhaltens; die Eingabe löst danach eine frische Suche aus.