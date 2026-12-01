## Purpose

Diese Capability ermöglicht es, Folgen des Shufflers gezielt anhand ihrer Nummer oder ihres Titels zu finden und die ausgewählte Folge in der Shuffler-Ansicht aufzurufen.

## ADDED Requirements

### Requirement: Folgen nach Nummer oder Titel suchen

Der Shuffler MUST die geladene Episodenliste anhand der Suchleiste durchsuchen. Eine vollständig numerische Eingabe MUST mit der Episodennummer als exakter Zahlenwert verglichen werden, auch wenn die Eingabe als Text vorliegt. Jede andere nichtleere Eingabe MUST als Teiltext im Titel gesucht werden, ohne Groß-/Kleinschreibung zu beachten.

#### Scenario: Exakte Nummer als Texteingabe

- **WHEN** ein Benutzer eine numerische Folgenummer in die Suche eingibt
- **THEN** wird nur die Folge mit genau diesem Nummernwert als Treffer gewertet

#### Scenario: Titel enthält Suchtext

- **WHEN** ein Benutzer einen nichtnumerischen Text eingibt, der in einem oder mehreren Titeln vorkommt
- **THEN** werden alle Folgen angezeigt, deren Titel den Text unabhängig von Groß-/Kleinschreibung enthält

#### Scenario: Suche ohne Treffer

- **WHEN** eine nichtleere Suchanfrage weder eine passende Nummer noch einen passenden Titel findet
- **THEN** zeigt der Shuffler eine verständliche Meldung, dass keine Folge gefunden wurde

#### Scenario: Leere Suche

- **WHEN** die Suche leer ist oder nur Leerraum enthält
- **THEN** wird keine Suche ausgeführt und die bestehende Ergebnisansicht bleibt unverändert

### Requirement: Suchtreffer öffnen

Der Shuffler MUST einen einzelnen Treffer direkt anzeigen. Bei mehreren Treffern MUST er eine auswählbare Liste anzeigen; die Auswahl eines Eintrags MUST die betreffende Folge in derselben Ergebnisansicht wie beim Shuffeln öffnen.

#### Scenario: Einzelner Treffer

- **WHEN** eine Suchanfrage genau eine Folge findet
- **THEN** wird diese Folge direkt in der Episodenansicht angezeigt

#### Scenario: Mehrere Treffer auswählen

- **WHEN** eine Suchanfrage mehrere Folgen findet und der Benutzer einen Treffer auswählt
- **THEN** wird die ausgewählte Folge in der Episodenansicht angezeigt

### Requirement: Episodendetails aus Suchtreffern anzeigen

Die Episodenansicht MUST das Cover aus `links.cover`, die Nummer und den Titel im Format „Nummer: Titel“, die Beschreibung sowie, sofern vorhanden, einen anklickbaren Spotify-Link aus `links.spotify` anzeigen.

#### Scenario: Folge mit vollständigen Anzeigedaten

- **WHEN** eine Folge aus der Suche oder dem Shuffler angezeigt wird
- **THEN** werden Cover, „Nummer: Titel“, Beschreibung und ein Spotify-Link angezeigt, sofern die jeweiligen Daten vorhanden sind

#### Scenario: Folge ohne Spotify-Link

- **WHEN** eine angezeigte Folge keinen Spotify-Link enthält
- **THEN** werden die übrigen Episodendetails ohne einen leeren oder fehlerhaften Spotify-Link angezeigt
