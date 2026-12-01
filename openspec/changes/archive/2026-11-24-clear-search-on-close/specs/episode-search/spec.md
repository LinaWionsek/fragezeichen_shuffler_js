## MODIFIED Requirements

### Requirement: Suchtreffer öffnen
Der Shuffler MUST einen einzelnen Treffer direkt in der Episodenansicht anzeigen. Bei mehreren Treffern MUST er diese als anklickbare Liste direkt unter der Suchleiste anzeigen. Wenn die Trefferliste den verfügbaren Anzeigebereich überschreitet, MUST sie vertikal scrollbar bleiben. Die Auswahl eines Eintrags MUST die betreffende Folge in derselben Ergebnisansicht wie beim Shuffeln öffnen und die Trefferliste schließen. Wenn eine geöffnete Trefferliste durch Auswahl oder durch einen Klick außerhalb geschlossen wird, MUST der Shuffler das Suchfeld leeren. Das automatische Öffnen eines einzelnen Treffers und die Meldung bei einer Suche ohne Treffer MUST das Suchfeld nicht aufgrund dieser Regel leeren, da in diesen Fällen keine Mehrfachtrefferliste geschlossen wird.

#### Scenario: Einzelner Treffer
- **WHEN** eine Suchanfrage genau eine Folge findet
- **THEN** wird diese Folge direkt in der Episodenansicht angezeigt

#### Scenario: Mehrere Treffer erscheinen unter der Suchleiste
- **WHEN** eine Suchanfrage mehrere Folgen findet
- **THEN** werden die Treffer als anklickbare Liste direkt unter der Suchleiste angezeigt

#### Scenario: Lange Trefferliste
- **WHEN** die Trefferliste mehr Einträge enthält, als in den verfügbaren Anzeigebereich passen
- **THEN** bleibt die Liste durch vertikales Scrollen bedienbar

#### Scenario: Mehrere Treffer auswählen
- **WHEN** eine Suchanfrage mehrere Folgen findet und der Benutzer einen Treffer auswählt
- **THEN** wird die ausgewählte Folge in der Episodenansicht angezeigt, die Trefferliste geschlossen und das Suchfeld geleert

#### Scenario: Klick außerhalb der Trefferliste
- **WHEN** eine Trefferliste geöffnet ist und der Benutzer außerhalb der Liste klickt
- **THEN** wird die Trefferliste geschlossen und das Suchfeld geleert

#### Scenario: Nach dem Schließen eine neue Suche beginnen
- **WHEN** der Benutzer nach dem Schließen der Trefferliste eine neue Suche eingibt
- **THEN** beginnt die Suche mit dem leeren Suchfeld und zeigt bei erfüllter Mindestlänge die aktuellen Treffer