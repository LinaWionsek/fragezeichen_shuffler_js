## Context

Siehe `proposal.md` für die Motivation und `specs/episode-search/spec.md` für das beobachtbare Verhalten. `index.html` lädt nach erfolgreicher Anmeldung die Einträge aus `Serie.json` in `serieData`; die bestehende Funktion `render` zeigt eine Folge im Ergebnisbereich an. Die Datensatzfelder für die Anzeige sind `nummer`, `titel`, `beschreibung`, `links.cover` und `links.spotify`.

## Goals / Non-Goals

**Goals:**

- Die Suchoberfläche und -logik direkt in der bestehenden HTML-/JavaScript-Seite unterbringen.
- Die vorhandene Episodenanzeige für Shuffle und Suche gemeinsam nutzen.
- Suchausgabe so aufbauen, dass Titel und Beschreibungen als Text und nicht als HTML interpretiert werden.

**Non-Goals:**

- `Serie.json` ändern oder eine weitere Datenquelle einführen.
- Abhängigkeiten, Build-Schritte oder eine neue Anwendungsstruktur hinzufügen.
- Suchvorschläge während des Tippens oder eine serverseitige Suche implementieren.

## Decisions

- Die Suche wird nach dem Laden von `serieData` ausgeführt. Eine Eingabe, die nach Entfernen umgebender Leerzeichen ausschließlich aus Ziffern besteht, wird in eine Zahl umgewandelt und mit `nummer` verglichen. Damit findet beispielsweise die Texteingabe `"7"` die Nummer `7`; es wird nur nach exakt dieser Nummer gesucht. Andere nichtleere Eingaben werden nach Kleinschreibung als Teiltext in `titel` gesucht.
  - Alternative: Nummer und Titel gleichzeitig durchsuchen. Das könnte bei Ziffern im Titel zusätzliche, unerwartete Treffer erzeugen und macht die verlangte exakte Nummernsuche weniger eindeutig.
- Eine Suche mit genau einem Treffer ruft direkt die gemeinsame Episodenanzeige auf. Bei mehreren Treffern wird eine einfache, auswählbare Trefferliste im Ergebnisbereich gezeigt; die Auswahl ruft dieselbe Anzeige auf. Eine Suche ohne Treffer zeigt eine verständliche Meldung. Leere oder nur aus Leerzeichen bestehende Eingaben beenden die Suche, ohne die aktuelle Ansicht zu verändern.
  - Alternative: Auch einen einzelnen Treffer erst in einer Liste anzeigen. Das fügt für eindeutige Suchen einen unnötigen Klick hinzu.
- Die gemeinsame Episodenanzeige liest Cover aus `links.cover`, zeigt `nummer` und `titel` als „Nummer: Titel“, ergänzt `beschreibung` und zeigt den Spotify-Link nur, wenn er vorhanden ist. Nutzdaten wie Titel und Beschreibung werden über DOM-Textausgabe eingefügt, nicht als HTML-Template interpretiert.
  - Alternative: Suchergebnisse separat rendern. Das würde Darstellung und Verhalten der Shuffle- und Suchansicht auseinanderlaufen lassen.
- Die Suchsteuerung bleibt einfach: ein Texteingabefeld und eine explizite Suchaktion; sie wird ohne zusätzliche Bibliothek umgesetzt und steht erst nach dem Laden der Episodendaten zur Verfügung.
  - Alternative: Suche bei jedem Tastendruck. Das erfordert zusätzliche Zustands- und Aktualisierungslogik, ohne für den geforderten Umfang nötig zu sein.

## Risks / Trade-offs

- Eine rein numerische Titelanfrage wird als Nummer interpretiert → Das folgt der gewünschten Priorität der exakten Nummernsuche; Titelteiltexte mit ausschließlich Ziffern können nicht direkt über die Titelsuche abgefragt werden.
- Die Daten enthalten eventuell unvollständige optionale Felder → Cover und Spotify-Link nur bei vorhandenen Werten ausgeben und fehlende optionale Texte nicht als `undefined` anzeigen.
- Die Suchsteuerung wird vor abgeschlossener Datenladung verwendet → Suche deaktiviert lassen oder Eingaben erst nach erfolgreichem Laden aktivieren.

## Migration Plan

Keine Datenmigration erforderlich. Die Änderung wird direkt in `index.html` vorgenommen; für einen Rollback können Suchoberfläche und Suchlogik entfernt werden, ohne `Serie.json` anzupassen.
