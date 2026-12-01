## 1. Integrationsweg klären

- [ ] 1.1 Offizielle Neon Auth SDK-Referenz und offizielle Beispiele auf eine unterstützte Einbindung von `@neondatabase/neon-js` ohne Build-Tool in Vanilla-HTML/JavaScript prüfen; Fundstelle und Ergebnis dokumentieren und bei fehlendem dokumentiertem Weg vor jeder Codeänderung die Architekturentscheidung mit dem Benutzer klären.
- [ ] 1.2 Nach bestätigtem Integrationsweg die benötigte Neon Auth Base URL und deren Bereitstellung gemäß offizieller Neon-Dokumentation festlegen; keine undokumentierten SDK-URLs oder Konfigurationsannahmen verwenden.

## 2. Authentifizierung migrieren

- [ ] 2.1 Die Auth-Aufrufe in `login.html` mit dem bestätigten Neon-Client ersetzen und Login-Erfolg, Login-Fehler sowie Weiterleitung bei bestehender Sitzung manuell prüfen.
- [ ] 2.2 Die Auth-Aufrufe in `index.html` ersetzen und verifizieren, dass die Session vor dem Laden von `Serie.json` geprüft wird, Logout zu `login.html` führt und eine gültige Sitzung den Shuffler initialisiert.
- [ ] 2.3 Die geänderten Auth-Abläufe auf Junior-Verständlichkeit prüfen und unnötige Abstraktionen vermeiden; die geänderten HTML-Seiten auf Syntax- und Konsolenfehler prüfen.

## 3. Regressionen prüfen

- [ ] 3.1 Den Login-, Session-, Logout- und Redirect-Ablauf in einem Browser testen und verifizieren, dass `Serie.json` unverändert geblieben ist.