## Context

Siehe `proposal.md` für die Motivation und `specs/episode-search/spec.md` für das gewünschte Verhalten. Die Suche arbeitet im bestehenden Shuffler mit der bereits geladenen Episodenliste und öffnet Folgen in der vorhandenen Episodenansicht. Die Umsetzung nutzt direktes HTML, CSS und JavaScript ohne Build-Schritt.

## Goals / Non-Goals

**Goals:**

- Die bestehende Suchlogik bei jeder Eingabeänderung mit dem passenden Mindestlängenverhalten ausführen.
- Trefferliste und Episodenansicht als leicht verständliche, getrennte UI-Zustände behandeln.
- Die bestehende Episodenanzeige als einzigen Weg zum Rendern einer ausgewählten Folge weiterverwenden.

**Non-Goals:**

- Episodendaten, Shuffle-Verhalten oder die bestehende Datenquelle verändern.
- Ein Framework, eine Abhängigkeit oder einen Build-Prozess einführen.
- Eine neue Episodendetailansicht schaffen.

## Decisions

- **Die Suchleiste reagiert auf das Eingabeereignis.** Die Mindestlänge wird vor dem Durchsuchen geprüft: eine vollständig numerische Eingabe benötigt ein Zeichen, jede andere Eingabe zwei. So bleibt die Logik unmittelbar und es ist kein zusätzlicher Button oder Timer nötig. Eine verzögerte Suche wäre bei der bereits geladenen Liste unnötig und würde die geforderte direkte Aktualisierung erschweren.
- **Die vorhandene Episodenanzeige bleibt für Einzel- und ausgewählte Treffer zuständig.** Bei einem Treffer wird sie direkt aufgerufen; mehrere Treffer werden als separate Liste unter der Suchleiste angeboten. Das vermeidet doppelte Renderlogik und hält die Änderung lokal.
- **Die Trefferliste wird bei Überlauf begrenzt und scrollbar dargestellt.** Eine maximale Höhe mit vertikalem Scrollen hält auch längere Listen bedienbar, ohne die restliche Ansicht zu verdrängen.
- **Ein Dokument-Klickhandler schließt eine geöffnete Liste bei jedem Klick außerhalb der Trefferliste, auch beim Klick auf die Suchleiste.** Der Suchtext bleibt dabei erhalten; eine anschließende Eingabe löst die Suche erneut aus und zeigt die aktuelle Trefferliste. Ein Treffer wird als aktivierbares Bedienelement umgesetzt und schließt die Liste bei Auswahl.
- **Die Logik wird in kleine, benannte Funktionen aufgeteilt.** Eine Funktion klassifiziert und prüft die Eingabe, eine filtert die geladene Liste, und vorhandene Anzeige-/DOM-Funktionen aktualisieren Ergebnisansicht und Trefferliste. Damit bleiben Zustandswechsel für Einsteiger nachvollziehbar.

## Risks / Trade-offs

- [Klick-außerhalb-Logik kann die Treffer-Auswahl versehentlich schließen] → Auswahlereignis gezielt behandeln und sicherstellen, dass ein Listeneintrag vor dem Schließen gerendert wird.
- [Viele Treffer können die Ansicht überdecken] → Liste auf eine verfügbare Maximalhöhe begrenzen und vertikales Scrollen aktivieren.
- [Unterschiedliche Ereignisbehandlung kann Maus- und Tastaturbedienung auseinanderlaufen lassen] → Treffer als native aktivierbare HTML-Elemente umsetzen und deren Aktivierung denselben Auswahlpfad verwenden lassen.
