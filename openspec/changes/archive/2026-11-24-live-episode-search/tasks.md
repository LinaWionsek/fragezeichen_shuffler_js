## 1. Suchoberfläche vorbereiten

- [x] 1.1 Den separaten Suchen-Button entfernen und einen Ergebnisbereich direkt unter der Suchleiste vorsehen; im Browser prüfen, dass die Suchleiste ohne Button und mit darunterliegendem Ergebnisbereich angezeigt wird.
- [x] 1.2 Eingabe- und Ergebnisbereich mit passenden Beschriftungen und nativen, tastaturbedienbaren Treffer-Elementen zugänglich machen; per Tastatur prüfen, dass Suchfeld und Treffer erreichbar und aktivierbar sind.

## 2. Live-Suche umsetzen

- [x] 2.1 Die Suche an Eingabeänderungen binden und Mindestlängen für numerische (ein Zeichen) und andere (zwei Zeichen) Eingaben prüfen; im Browser je einen Fall unter und ab der Mindestlänge testen und sicherstellen, dass unterhalb der Mindestlänge die bisherige Ansicht erhalten bleibt.
- [x] 2.2 Bestehende Trefferlogik für exakte numerische Folgenummern und nichtnumerische, groß-/kleinschreibungsunabhängige Titelsuche wiederverwenden; mit einer Nummer und einem Titel mit unterschiedlicher Groß-/Kleinschreibung überprüfen.

## 3. Trefferzustände anzeigen

- [x] 3.1 Einen einzelnen Treffer direkt in der bestehenden Episodenansicht öffnen und bei mehreren Treffern eine anklickbare Liste unter der Suchleiste rendern; beide Zustände im Browser mit passenden Suchanfragen prüfen.
- [x] 3.2 Eine verständliche Meldung für Suchanfragen ohne Treffer anzeigen; im Browser mit einer Anfrage ohne passenden Titel oder Nummer überprüfen.
- [x] 3.3 Die Auswahl eines Treffers in die bestehende Episodenanzeige führen und danach die Liste schließen; prüfen, dass Cover, Episodendaten und vorhandene Spotify-Aktion wie zuvor in derselben Ansicht erscheinen.

## 4. Trefferliste bedienbar machen

- [x] 4.1 Die Trefferliste bei vielen Einträgen auf eine passende Höhe begrenzen und vertikales Scrollen ermöglichen; mit einer Anfrage mit vielen Treffern überprüfen, dass alle Einträge erreichbar sind.
- [x] 4.2 Die Liste bei einem Klick außerhalb schließen, den Suchtext erhalten und sie bei weiterem Tippen erneut mit aktuellen Treffern anzeigen; den Ablauf im Browser einschließlich Klick auf das Suchfeld prüfen.

## 5. Änderungen prüfen

- [x] 5.1 Die Suche und Auswahl in der vollständigen Shuffler-Ansicht durchspielen und sicherstellen, dass Leerraum sowie Eingaben unterhalb der Mindestlänge die bisherige Ergebnisansicht nicht verändern.
- [x] 5.2 Den Änderungsumfang prüfen und bestätigen, dass `Serie.json` und Shuffle-Funktionen unverändert sind und kein Build-Tool oder externe Abhängigkeit hinzugekommen ist.
