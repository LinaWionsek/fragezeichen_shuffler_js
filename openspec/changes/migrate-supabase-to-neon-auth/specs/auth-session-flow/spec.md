## Purpose

Diese Capability beschreibt den Authentifizierungsablauf des Shufflers mit Neon Auth. Sie schützt den Zugriff auf den Shuffler und erhält die derzeitigen Login-, Logout- und Weiterleitungsabläufe.

## ADDED Requirements

### Requirement: Login-Seite authentifiziert Benutzer
Die Anwendung MUST Benutzern ermöglichen, sich auf `login.html` mit E-Mail-Adresse und Passwort über Neon Auth anzumelden. Bei erfolgreicher Anmeldung MUST die Anwendung zu `index.html` weiterleiten. Bei fehlgeschlagener Anmeldung MUST die Login-Seite eine verständliche Fehlermeldung anzeigen und benutzbar bleiben.

#### Scenario: Erfolgreiche Anmeldung
- **WHEN** ein Benutzer gültige Zugangsdaten absendet
- **THEN** wird die Sitzung über Neon Auth hergestellt und der Browser zu `index.html` weitergeleitet

#### Scenario: Fehlgeschlagene Anmeldung
- **WHEN** Neon Auth die Anmeldung ablehnt
- **THEN** bleibt der Benutzer auf `login.html` und erhält eine verständliche Fehlermeldung

### Requirement: Shuffler ist nur mit aktiver Sitzung zugänglich
Die Anwendung MUST vor dem Laden der Seriendaten eine Neon-Auth-Sitzung prüfen. Ohne aktive Sitzung MUST sie zu `login.html` weiterleiten und darf die Seriendaten nicht laden.

#### Scenario: Sitzung fehlt
- **WHEN** ein nicht angemeldeter Benutzer `index.html` öffnet
- **THEN** wird zu `login.html` weitergeleitet, bevor `Serie.json` geladen wird

#### Scenario: Sitzung ist vorhanden
- **WHEN** ein angemeldeter Benutzer `index.html` öffnet
- **THEN** wird der Shuffler wie bisher initialisiert und kann seine Seriendaten laden

### Requirement: Benutzer kann sich abmelden
Die Anwendung MUST die aktuelle Sitzung über Neon Auth beenden und anschließend zu `login.html` weiterleiten.

#### Scenario: Abmeldung
- **WHEN** ein angemeldeter Benutzer die Logout-Aktion ausführt
- **THEN** wird die Sitzung beendet und der Browser zu `login.html` weitergeleitet

### Requirement: Bereits angemeldete Benutzer werden von der Login-Seite weitergeleitet
Die Anwendung MUST eine bestehende Neon-Auth-Sitzung auf `login.html` prüfen und angemeldete Benutzer zu `index.html` weiterleiten.

#### Scenario: Login-Seite bei bestehender Sitzung
- **WHEN** ein Benutzer `login.html` mit einer aktiven Sitzung öffnet
- **THEN** wird der Browser zu `index.html` weitergeleitet