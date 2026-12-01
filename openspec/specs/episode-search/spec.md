# episode-search Specification

## Purpose

Diese Capability ermöglicht es, Folgen des Shufflers gezielt anhand ihrer Nummer oder ihres Titels zu finden und die ausgewählte Folge in der Shuffler-Ansicht aufzurufen.

## Requirements

### Requirement: Folgen nach Nummer oder Titel suchen
Der Shuffler MUST die geladene Episodenliste bei jeder Änderung des Suchtexts durchsuchen, ohne dass ein separater „Suchen“-Button erforderlich oder angezeigt wird. Eine vollständig numerische Eingabe MUST mit der Episodennummer als exakter Zahlenwert verglichen werden, auch wenn die Eingabe als Text vorliegt. Jede andere Eingabe ab zwei Zeichen MUST als Teiltext im Titel gesucht werden, ohne Groß-/Kleinschreibung zu beachten. Für eine vollständig numerische Eingabe genügt ein Zeichen. Unterhalb der jeweiligen Mindestlänge MUST keine Suche ausgeführt und die bisherige Ergebnisansicht unverändert beibehalten werden. Eine leere Eingabe oder eine Eingabe nur aus Leerraum MUST ebenfalls keine Suche ausführen und die bestehende Ergebnisansicht unverändert lassen.

#### Scenario: Ein Ziffernzeichen löst eine Suche aus
- **WHEN** ein Benutzer ein einzelnes numerisches Zeichen in die Suchleiste eingibt
- **THEN** sucht der Shuffler sofort nach Folgen mit genau diesem Nummernwert

#### Scenario: Exakte Nummer als Texteingabe
- **WHEN** ein Benutzer eine numerische Folgenummer in die Suche eingibt
- **THEN** wird nur die Folge mit genau diesem Nummernwert als Treffer gewertet

#### Scenario: Suche während der Eingabe
- **WHEN** ein Benutzer Suchtext eingibt, der die jeweilige Mindestlänge erreicht
- **THEN** aktualisiert der Shuffler die Suchergebnisse sofort während der Eingabe und benötigt keinen separaten Suchen-Klick

#### Scenario: Titel enthält Suchtext
- **WHEN** ein Benutzer mindestens zwei nichtnumerische Zeichen eingibt, die in einem oder mehreren Titeln vorkommen
- **THEN** werden alle Folgen angezeigt, deren Titel den Text unabhängig von Groß-/Kleinschreibung enthält

#### Scenario: Eingabe unterhalb der Mindestlänge
- **WHEN** der Suchtext kürzer als ein Zeichen bei numerischer Eingabe oder kürzer als zwei Zeichen bei anderer Eingabe ist
- **THEN** wird keine Suche ausgeführt und die bisherige Ergebnisansicht bleibt unverändert

#### Scenario: Suche ohne Treffer
- **WHEN** eine Suchanfrage die jeweilige Mindestlänge erreicht, aber weder eine passende Nummer noch einen passenden Titel findet
- **THEN** zeigt der Shuffler eine verständliche Meldung, dass keine Folge gefunden wurde

#### Scenario: Leere Suche
- **WHEN** die Suche leer ist oder nur Leerraum enthält
- **THEN** wird keine Suche ausgeführt und die bestehende Ergebnisansicht bleibt unverändert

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

### Requirement: Episodendetails aus Suchtreffern anzeigen
Die Episodenansicht MUST das Cover aus `links.cover`, die Nummer und den Titel im Format „Nummer: Titel“, die Beschreibung sowie, sofern vorhanden, einen anklickbaren Spotify-Link aus `links.spotify` anzeigen.

#### Scenario: Folge mit vollständigen Anzeigedaten
- **WHEN** eine Folge aus der Suche oder dem Shuffler angezeigt wird
- **THEN** werden Cover, „Nummer: Titel“, Beschreibung und ein Spotify-Link angezeigt, sofern die jeweiligen Daten vorhanden sind

#### Scenario: Folge ohne Spotify-Link
- **WHEN** eine angezeigte Folge keinen Spotify-Link enthält
- **THEN** werden die übrigen Episodendetails ohne einen leeren oder fehlerhaften Spotify-Link angezeigt