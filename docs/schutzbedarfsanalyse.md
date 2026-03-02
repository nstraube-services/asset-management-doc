# Schutzbedarfsanalyse für das IT Asset Management System

Das IT Asset Management System erfordert eine systematische Untersuchung des Schutzbedarfs der verarbeiteten und gespeicherten Informationen, um angemessene Sicherheitsvorkehrungen (nach BSI IT-Grundschutz) treffen zu können.

## 1. Schutzobjekte

Folgende Assets und Daten sind Bestandteil des Systems:

| Schutzobjekt | Beschreibung |
|-------------|-------------|
| **Asset-Stammdaten** | Name, Typ, Seriennummer, Marke, Modell, Status, Standort, Preis, Kaufdatum |
| **Benutzerkonten & Rollen** | Benutzernamen, E-Mail, Rollen (Viewer, Editor, Admin), Aktivitätsstatus |
| **Zuweisungen** | Zuordnung Mitarbeiter ↔ Asset, Zuweiser, Zeitstempel, Rückgabedatum |
| **Audit-Log** | Aktionen (CREATE, UPDATE, DELETE, ASSIGN, RETURN, LOCK, UNLOCK), Benutzer-ID, Zeitstempel, Änderungs-Details |
| **Systemkomponenten** | Angular Frontend, FastAPI Backend, SQLite Datenbank, Keycloak IdP |
| **Authentifizierungsdaten** | JWT Access-Tokens, ID-Tokens, JWKS Public Keys (extern bei Keycloak) |

## 2. Schutzbedarfsfeststellung (nach BSI)

Die Bewertung erfolgt für die drei Grundwerte der Informationssicherheit:

| Schutzobjekt | Vertraulichkeit | Integrität | Verfügbarkeit | Begründung |
| :--- | :--- | :--- | :--- | :--- |
| **Asset-Stammdaten** | **Normal** | **Hoch** | **Normal** | *Vertraulichkeit:* Interne Infrastrukturinformationen, keine streng geheimen Geschäftsgeheimnisse. <br>*Integrität:* Falsche Asset-Daten führen zu Fehlentscheidungen (Nachbestellungen, Abschreibungen, „verlorene" Hardware). <br>*Verfügbarkeit:* Ein kurzer Ausfall ist verkraftbar. |
| **Zuweisungen** | **Normal** | **Hoch** | **Normal** | *Integrität:* Eine fehlerhafte Zuordnung kann zur Fehlverwendung oder zum Verlust von Hardware führen. Die Zuweisungshistorie ist für die Revisionssicherheit essenziell. |
| **Audit-Logs** | **Normal** | **Hoch** | **Normal** | *Integrität:* Die Logs müssen fälschungssicher und verlässlich sein, um bei Vorfällen (z.B. Hardwareverlust) eine lückenlose Nachvollziehbarkeit zu gewährleisten. |
| **Benutzerverwaltung** | **Hoch** | **Hoch** | **Hoch** | Die Identitätsverwaltung liegt bei Keycloak. Ohne funktionierende und sichere Authentifizierung ist das System unbenutzbar oder potenziell kompromittierbar. |
| **JWT/Session-Daten** | **Hoch** | **Hoch** | **Normal** | *Vertraulichkeit:* Ein gestohlenes Token ermöglicht vollen Zugriff im Rahmen der Rolle. <br>*Integrität:* Manipulation eines Tokens könnte Rechteausweitung ermöglichen. |

**Gesamtschutzbedarf:** **Hoch** bezüglich Integrität, **Hoch** für Benutzerverwaltung/Authentifizierung, **Normal** für Vertraulichkeit und Verfügbarkeit der Asset-Daten.

---

## 3. Ableitung von BSI-Grundschutz-Bausteinen und Maßnahmen

### 3.1 ORP.4: Identitäts- und Berechtigungsmanagement

**Maßnahme:** Rollenbasierte Zugriffskontrolle (RBAC) mit Minimalprinzip.

**Umsetzung:**
- OpenID Connect via Keycloak als zentralen Identity Provider
- 3 Rollen: `viewer` (nur eigene Assets lesen), `editor` (Assets verwalten), `admin` (Vollzugriff)
- JWT-Token enthält Rollen-Claims; Backend prüft bei **jedem** API-Aufruf
- Serverseitige RBAC-Enforcement via FastAPI Dependency Injection (`require_editor_role`, `require_admin_role`)
- Frontend-Enforcement via Angular Route Guards (`authGuard`, `roleGuard`)
- Automatische User-Synchronisation aus Keycloak bei erstem Login
- Rollenänderungen in Keycloak werden bei jedem Request synchronisiert

### 3.2 APP.3.1: Webanwendungen und Webservices

**Maßnahme:** Umfassende Absicherung der Webanwendung.

**Umsetzung:**
- **Eingabevalidierung**: Pydantic-Schemas mit Typprüfung, Feldlängen (`max_length=100`), Leerstring-Bereinigung
- **SQL-Injection-Schutz**: SQLAlchemy ORM mit parametrisierten Queries
- **Session-Management**: Serverseitige Token-Revokation bei Logout über `/auth/revoke` Endpoint
- **Cross-Tab Logout**: OIDC Session Checks (iframe) + `session_terminated` Event-Listener
- **Automatischer Token-Refresh**: Silent Refresh im Hintergrund
- **Status-Übergangskontrolle**: Serverseitige Validierung aller Status-Transitionen (z.B. kein manuelles `assigned`)
- **7 HTTP-Security-Header** via Middleware:
  - Strict-Transport-Security, X-Content-Type-Options, X-Frame-Options
  - X-XSS-Protection, Content-Security-Policy, Referrer-Policy, Cache-Control

### 3.3 OPS.1.1.3: Patch- und Änderungsmanagement

**Maßnahme:** Sichere Schlüsselverwaltung und Änderungsnachvollziehbarkeit.

**Umsetzung:**
- JWKS-Cache mit 5-Minuten-TTL (statt unbegrenztem Cache)
- Automatisches Re-Fetch bei unbekanntem Key-ID (`kid`)
- Fallback auf stale Cache bei Verbindungsproblemen
- JWT Audience-Verifikation aktiviert (`verify_aud: True`)
- Git-Versionierung des gesamten Codes

### 3.4 OPS.1.1.5: Protokollierung

**Maßnahme:** Lückenlose Auditierung aller sicherheitsrelevanten Aktionen.

**Umsetzung:**
- Protokollierte Aktionen: `CREATE`, `UPDATE`, `DELETE`, `ASSIGN`, `RETURN`, `LOCK`, `UNLOCK`
- Jeder Eintrag enthält: Aktion, Benutzer-ID, Zeitstempel, Detail-JSON (Änderungs-Diff)
- Zugriff auf Audit-Logs: Nur Editor/Admin (Viewer via RBAC blockiert)
- Append-Only: Logs können nicht modifiziert oder über die API gelöscht werden
- Zuweisungsprotokoll: Username der zugewiesenen Person wird im Log gespeichert

### 3.5 SYS.1.1: Allgemeine Server

**Maßnahme:** Sichere Konfiguration und Isolierung.

**Umsetzung:**
- Konfigurationsparameter (Keycloak-URL, Realm, Client-ID) über Umgebungsvariablen / `.env`-Datei
- Backend in isolierter Python-Umgebung (`venv`) mit expliziten Abhängigkeiten
- CORS strikt auf Frontend-Origin beschränkt (`http://localhost:4200`)
- Keine sensiblen Daten in Exception-Messages (Information-Disclosure-Prävention)

### 3.6 CON.3: Datensicherungskonzept

**Maßnahme:** Sicherung der Datenbankintegrität.

**Umsetzung (Entwicklung):**
- SQLite-Datei im Projektverzeichnis
- Automatische Schema-Erstellung bei Start

**Empfehlung (Produktion):**
- Dateiberechtigungen auf `600` setzen
- Regelmäßige Backups oder Migration zu PostgreSQL
- TLS/HTTPS mit Let's Encrypt-Zertifikat
- Swagger UI deaktivieren (`docs_url=None, redoc_url=None`)
