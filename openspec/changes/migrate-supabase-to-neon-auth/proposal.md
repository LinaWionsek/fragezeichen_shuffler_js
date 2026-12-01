## Why

Der Shuffler soll seine bestehende Anmeldung von Supabase Auth auf Neon Managed Better Auth umstellen, ohne die einfache HTML/JavaScript-Anwendung oder das Verhalten der geschützten Shuffler-Seite unnötig zu verändern. Die offizielle Neon-Dokumentation zeigt SDK-Installation und Modulimporte für React/Vite, aber keinen Script-Tag-Weg für Vanilla-HTML/JavaScript; die konkrete Einbindung ohne Build-Tool muss deshalb vor der Umsetzung geklärt werden.

## What Changes

- Supabase Auth wird durch Neon Managed Better Auth ersetzt.
- Die vorhandene E-Mail-/Passwort-Anmeldung, Session-Prüfung, Abmeldung und Redirects zwischen `index.html` und `login.html` behalten ihr derzeitiges Verhalten.
- Eine Registrierung wird nicht neu eingeführt: Sie ist in den vorhandenen Seiten nicht implementiert und wurde für diesen Change aus dem Scope genommen.
- Die Machbarkeit einer SDK-Einbindung ohne Build-Tool wird anhand der offiziellen Neon-Dokumentation geprüft. Ist dafür ein Build-Schritt erforderlich oder nicht dokumentiert, bleibt die Entscheidung ein offener Punkt statt einer angenommenen Lösung.
- `Serie.json` und die darin enthaltenen Seriendaten bleiben unverändert.
- Die Authentifizierungsintegration soll in Code und Struktur für Junior-Entwickler verständlich bleiben.

## Capabilities

### New Capabilities
- `auth-session-flow`: Anmeldung, Session-Schutz und Abmeldung des Shufflers mit Neon Auth.

### Modified Capabilities

## Impact

- Betroffene Seiten: `login.html` und `index.html`.
- Betroffene externe Abhängigkeit: Supabase-JavaScript-SDK wird durch Neon Auth ersetzt, sofern ein dokumentierter und mit der Projektstruktur kompatibler Integrationsweg feststeht.
- Neon Managed Better Auth muss für das Projekt aktiviert und mit einer Auth Base URL konfiguriert werden. Die Ablage und Bereitstellung dieser Konfiguration ist im Design zu klären.
- Offizielle Referenzen: [Neon Auth overview](https://neon.com/docs/auth/overview), [Neon Auth about](https://neon.com/docs/auth/about), [React quick start](https://neon.com/docs/auth/quick-start/react).
- Die geprüften Neon-Seiten zeigen die Installation von `@neondatabase/neon-js` mit npm sowie Importe aus `@neondatabase/neon-js/auth` in einem React/Vite-Projekt. Sie beschreiben keine direkte Einbindung per Script-Tag und belegen nicht, dass die Auth-SDK-Nutzung ohne Build-Tool unterstützt wird.