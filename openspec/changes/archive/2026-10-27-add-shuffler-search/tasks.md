## 1. Suchoberfläche

- [x] 1.1 Suchfeld und explizite Suchaktion in `index.html` ergänzen; prüfen, dass die Bedienelemente nach dem Login auf der Shuffler-Seite sichtbar sind.
- [x] 1.2 Suchbedienelemente bis zum Laden der Episodendaten deaktivieren und danach aktivieren; prüfen, dass vor dem Laden keine Suche ausgelöst werden kann.

## 2. Suchverhalten

- [x] 2.1 Suche für ausschließlich numerische Eingaben als exakten Zahlenvergleich und für andere Eingaben als case-insensitiven Titel-Teiltext implementieren; mit Nummerneingabe als Text sowie Titelteilen in unterschiedlicher Groß-/Kleinschreibung prüfen.
- [x] 2.2 Einzel- und Mehrfachtreffer, auswählbare Trefferliste, leere Eingabe und verständliche Meldung bei null Treffern umsetzen; jeden Fall über die Oberfläche prüfen.

## 3. Episodenansicht und Validierung

- [x] 3.1 Gemeinsame Episodenansicht für Suche und Shuffle verwenden und Cover aus `links.cover`, „Nummer: Titel“, Beschreibung sowie optionalen Spotify-Link aus `links.spotify` anzeigen; eine Folge über Suche und Shuffle prüfen.
- [x] 3.2 Episodendaten als Text ausgeben und fehlende optionale Werte korrekt behandeln; Titel/Beschreibung mit Sonderzeichen sowie eine Folge ohne Spotify-Link prüfen.
- [x] 3.3 `Serie.json` unverändert lassen und die Gesamtfunktion manuell mit Nummernsuche, Titelsuche, mehreren Treffern, keinem Treffer und leerer Eingabe prüfen.
