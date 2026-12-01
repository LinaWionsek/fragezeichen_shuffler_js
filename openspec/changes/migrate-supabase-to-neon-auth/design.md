## Context

Siehe `proposal.md` für die Motivation und `specs/auth-session-flow/spec.md` für das gewünschte Verhalten. Die Anwendung besteht aus statischen HTML-Dateien mit JavaScript direkt in den Seiten; aktuell wird Supabase über ein Script-Tag geladen. Es gibt kein Build-Tool und kein eigenes Backend. Die Neon-Dokumentation beschreibt `@neondatabase/neon-js` über npm und Modulimporte in einem React/Vite-Quickstart. Die geprüften Quellen dokumentieren keine direkte Script-Tag-Einbindung für Vanilla-HTML/JavaScript.

## Goals / Non-Goals

**Goals:**
- Die bestehende Seitenstruktur und den verständlichen, direkten JavaScript-Stil möglichst beibehalten.
- Die Login-, Logout-, Session- und Redirect-Anforderungen aus der Spec erfüllen.
- Nur Integrationsschritte verwenden, die durch offizielle Neon-Dokumentation belegt sind.
- Die Integrationsentscheidung und alle benötigten Neon-Konfigurationswerte nachvollziehbar dokumentieren.

**Non-Goals:**
- Eine Registrierung hinzufügen.
- Ein eigenes Backend, einen API-Proxy oder einen Build-Prozess ohne bestätigte Notwendigkeit und Zustimmung einführen.
- `Serie.json` oder die Shuffler-Seriendaten ändern.
- Neon-SDK-URLs, Browser-Unterstützung oder Auth-Session-Eigenschaften annehmen, die in den herangezogenen offiziellen Quellen nicht beschrieben sind.

## Decisions

- **Die Umstellung beginnt mit einer Dokumentations- und Machbarkeitsprüfung.** Die React/Vite-Dokumentation zeigt `npm install @neondatabase/neon-js@latest` und den Import `createAuthClient` aus `@neondatabase/neon-js/auth`. Sie ist kein Beleg für die Einbindung per Script-Tag in den vorhandenen Seiten. Vor einer Änderung an `index.html` oder `login.html` muss daher festgestellt werden, ob Neon einen offiziellen Weg ohne Build-Tool dokumentiert. Eine nicht dokumentierte CDN-Datei oder globale Browser-API wird nicht erfunden.
- **Kein Build-Tool oder eigenes Backend wird stillschweigend eingeführt.** Falls die Recherche ergibt, dass Neon für diesen Anwendungsfall keinen dokumentierten Weg ohne Build-Tool anbietet, wird die Implementierung angehalten und die Wahl zwischen zusätzlichem Build-Schritt und einer anderen Architektur mit dem Benutzer geklärt.
- **Die vorhandene Oberfläche bleibt die Verhaltensreferenz.** Die Integration ersetzt nur den Auth-Anbieter. Auf `index.html` muss die Sitzung geprüft werden, bevor `Serie.json` geladen wird; Logout führt zu `login.html`, und eine bestehende Sitzung auf `login.html` führt zu `index.html`.
- **Konfiguration wird nicht vorweggenommen.** Die Neon Auth Base URL wird gemäß Neon Console/Dokumentation bezogen. Wo und wie sie in statischen Seiten bereitgestellt wird, ist anhand des gewählten offiziellen Integrationswegs zu entscheiden; keine geheimen Schlüssel oder zusätzlichen Serverkonfigurationen werden ohne dokumentierte Grundlage ergänzt.
- **Einfachheit ist wichtiger als zusätzliche Abstraktion.** Falls die Integration mit der bestehenden Struktur kompatibel ist, sollen die Auth-Aufrufe und Zustandsübergänge für Junior-Entwickler direkt nachvollziehbar bleiben.

## Risks / Trade-offs

- [Kein dokumentierter Script-Tag-Weg für das Neon-SDK in den geprüften Neon-Seiten] → Vor dem Implementierungsbeginn die offizielle SDK-Referenz und Beispiele gezielt prüfen; falls dort kein Vanilla-/Browser-Weg beschrieben ist, keine Einbindung behaupten und die Architekturentscheidung offenlegen.
- [Die Auth-Base-URL oder Client-Sitzungsdetails könnten eine Konfiguration erfordern, die nicht zur statischen Bereitstellung passt] → Nur die für den ausgewählten dokumentierten Weg angegebenen Werte und Abläufe verwenden und diese vor dem Umbau verifizieren.
- [Eine Änderung könnte versehentlich Seriendaten betreffen] → `Serie.json` explizit aus den Implementierungsaufgaben ausschließen und als unverändert prüfen.

## Migration Plan

1. Offizielle Neon-Dokumentation und SDK-Referenz auf einen für Vanilla-HTML/JavaScript geeigneten, build-tool-freien Client-Weg prüfen.
2. Falls kein solcher Weg dokumentiert ist, stoppen und die Entscheidung über einen Build-Schritt oder eine andere Architektur einholen.
3. Nach bestätigter Integrationsentscheidung Neon Auth konfigurieren und die vorhandenen Auth-Aufrufe in den HTML-Seiten ersetzen.
4. Login, bestehende Sitzung, geschützten Zugriff, Logout und Redirects manuell prüfen; außerdem sicherstellen, dass `Serie.json` unverändert blieb.
5. Bei Problemen die Auth-Codeänderungen zurücknehmen und den vorherigen Supabase-Stand wiederherstellen, ohne Änderungen an `Serie.json` vorzunehmen.

## Open Questions

- Bietet die offizielle Neon-Dokumentation einen unterstützten Weg, `@neondatabase/neon-js` ohne Build-Tool direkt in Vanilla-HTML/JavaScript einzubinden? Die geprüften Overview- und React-Quickstart-Seiten belegen keinen solchen Weg. Wenn auch die offizielle SDK-Referenz und Beispiele keinen passenden Weg nennen, muss vor der Implementierung entschieden werden, ob ein Build-Tool eingeführt wird oder eine andere Architektur gewünscht ist.
- Welche konkrete Neon Auth Base URL wird für dieses Projekt in der Neon Console bereitgestellt? Sie ist erforderlich, bevor eine dokumentierte Client-Konfiguration umgesetzt werden kann.