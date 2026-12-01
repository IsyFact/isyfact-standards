# 4.4.0

### Hinweise & bekannte Probleme
- Siehe [isy-security CHANGELOG](./isy-security/CHANGELOG.md)

### Umgesetzte Tickets
- `IFS-5906`: [isy-logging] Performance Logging für Spring Data Repositories aktiviert

#### Bug Fixes
- `IFS-5784` isAlive-File des LoadBalancers in embedded Tomcat integrieren
- `IFS-5872`: [isy-security] Konfigurierbarkeit der OU pro Authentifizierung
- `IFS-5986`: [isy-ueberwachung] Spring-Security-Matcher für Custom-Servlet explizit konfiguriert, um mehrdeutige Servlet-Zuordnung zu vermeiden (Spring MvcRequestMatcher)

#### Interne Anpassungen
- keine

#### Dokumentation
- `IFS-5789`: Hinweis auf standardmäßig aktivierte Liquibase-Telemetrie in der Dokumentation ergänzt

### Durchzuführende Aktionen vor dem ersten Einsatz
- `IFS-5782`: Für die Nutzung des Performance-Loggings ist der Bau der nutzenden Anwendung anzupassen. Hierzu das Kapitel "Einbinden des Frameworks in der Anwendung" der Dokumentation von isy-logging beachten.
