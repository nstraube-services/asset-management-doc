# BSI IT-Grundschutz Audit v2 — IT Asset Management System

Audit-Datum: 02.03.2026 02:59 MEZ | Prüfer: Antigravity AI  
Prüfumfang: Vollständige Codebasis (Backend + Frontend + Keycloak-Integration)

---

## Zusammenfassung

| Kategorie | Anzahl |
|-----------|--------|
| ✅ Konform | 13 |
| ⚠️ Nur Produktionsrelevant | 3 |
| 🔧 Empfehlung (nicht-kritisch) | 2 |

**Gesamtbewertung:** Die Anwendung erfüllt die wesentlichen BSI-Anforderungen für eine Entwicklungsumgebung. Für den Produktivbetrieb sind 3 infrastrukturelle Maßnahmen erforderlich.

---

## Geprüfte Dateien

| Datei | Zeilen | Rolle |
|-------|--------|-------|
| [main.py](file:///home/hostadm/asset-management/backend/main.py) | 459 | API-Endpunkte, Middleware, Audit |
| [auth.py](file:///home/hostadm/asset-management/backend/auth.py) | 149 | JWT-Validierung, RBAC, User-Sync |
| [schemas.py](file:///home/hostadm/asset-management/backend/schemas.py) | 124 | Eingabevalidierung (Pydantic) |
| [models.py](file:///home/hostadm/asset-management/backend/models.py) | 63 | Datenbankschema |
| [database.py](file:///home/hostadm/asset-management/backend/database.py) | 20 | DB-Verbindung |
| [config.py](file:///home/hostadm/asset-management/backend/config.py) | 16 | Umgebungskonfiguration |
| [auth.service.ts](file:///home/hostadm/asset-management/frontend/src/app/auth.service.ts) | 132 | OAuth2/OIDC-Client |
| [auth.config.ts](file:///home/hostadm/asset-management/frontend/src/app/auth.config.ts) | 14 | OIDC-Konfiguration |
| [auth.guard.ts](file:///home/hostadm/asset-management/frontend/src/app/auth.guard.ts) | 16 | Route-Schutz |
| [role.guard.ts](file:///home/hostadm/asset-management/frontend/src/app/role.guard.ts) | 22 | Rollenbasierter Route-Schutz |
| [auth.interceptor.ts](file:///home/hostadm/asset-management/frontend/src/app/auth.interceptor.ts) | 19 | Bearer-Token-Injection |

---

## APP.3.1 — Webanwendungen und Webservices

### ✅ A1: Authentifizierung
- OpenID Connect (Authorization Code Flow) über Keycloak
- Keine lokale Passwortverwaltung — Keycloak ist der einzige Identity Provider
- Token-Validierung via RS256 mit Keycloak JWKS Public Keys
- Keine Secrets im Frontend-Code

### ✅ A2: Zugriffssteuerung (RBAC)
- 3-stufiges Rollenmodell: `viewer`, `editor`, `admin`
- **Viewer**: Sieht ausschließlich eigene zugewiesene Assets (DB-Filterung auf `assigned_to_user_id`)
- **Editor**: Kann Assets bearbeiten, zuweisen, zurücknehmen
- **Admin**: Vollzugriff inkl. Erstellen und Löschen
- Backend-Enforcement via `Depends()`:
  - `get_current_active_user` → Basis-Authentifizierung
  - `require_editor_role` → Editor + Admin
  - `require_admin_role` → Nur Admin
- Frontend-Enforcement via `authGuard` und `roleGuard`
- URL-Manipulation wird serverseitig abgefangen (403)

### ✅ A4: Kontrollierte Einbindung von Daten (Eingabevalidierung)
- Pydantic-Schemas validieren alle eingehenden Daten mit Typprüfung
- `max_length=100` auf Asset-Name gegen Buffer-Overflow-Angriffe
- `@validator` wandelt leere Strings in `None` um (verhindert DB-Constraint-Konflikte)
- SQLAlchemy ORM verhindert SQL-Injection durch parametrisierte Queries
- Status-Transitions werden serverseitig validiert (kein manuelles Setzen von `assigned`)

### ✅ A14: Session-Management
- **Token-Revokation**: `/auth/revoke` Endpoint ruft Keycloak OIDC Revocation auf
- **Cross-Tab Logout**: `sessionChecksEnabled: true` + Event-Listener auf `session_terminated`
- **Automatic Silent Refresh**: Token wird im Hintergrund erneuert
- **OIDC-Callback-Bereinigung**: URL-Parameter (code, state) werden nach Login entfernt

### ✅ A11: HTTP-Sicherheitsheader
Alle 7 Header werden via Middleware auf jeder API-Response gesetzt:

| Header | Status |
|--------|--------|
| `Strict-Transport-Security` | ✅ `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | ✅ `nosniff` |
| `X-Frame-Options` | ✅ `DENY` |
| `X-XSS-Protection` | ✅ `1; mode=block` |
| `Content-Security-Policy` | ✅ `default-src 'self'` |
| `Referrer-Policy` | ✅ `strict-origin-when-cross-origin` |
| `Cache-Control` | ✅ `no-store, no-cache, must-revalidate` |

---

## ORP.4 — Identitäts- und Berechtigungsmanagement

### ✅ A1: Regelung für die Einrichtung und Löschung von Benutzern
- User-Sync aus Keycloak: Automatische Erstellung bei erstem Login
- Rollenänderungen in Keycloak werden bei jedem Request synchronisiert
- `is_active`-Flag unterstützt Deaktivierung ohne Löschung

### ✅ A2: Vergabe von Zugriffsrechten
- Least-Privilege: Standardrolle ist `viewer` (geringstes Recht)
- Rollenprüfung bei jedem API-Aufruf (kein clientseitiger Trust)
- Kein Endpoint erlaubt einem Nutzer, seine eigene Rolle zu ändern

### 🔧 A9: Regelung des Passwortgebrauchs
- Passwortverwaltung liegt vollständig bei Keycloak
- **Empfehlung**: Keycloak-Realm-Policies prüfen (Mindestlänge, Komplexität, Rotation)

---

## OPS.1.1.3 — Patch- und Änderungsmanagement

### ✅ JWKS-Schlüsselrotation
- Cache-TTL: 5 Minuten mit Fallback auf stale Cache
- Automatisches Re-Fetch bei unbekanntem `kid` (Key-ID)
- JWT Audience-Verifikation: `verify_aud: True` mit `audience: "account"`

---

## OPS.1.1.5 — Protokollierung

### ✅ Audit-Logging
- Aktionen: `CREATE`, `UPDATE`, `DELETE`, `ASSIGN`, `RETURN`, `LOCK`, `UNLOCK`
- Jeder Eintrag enthält: Aktion, Benutzer-ID, Zeitstempel, Detail-JSON
- Detaillierte Änderungs-Diffs (Alt → Neu) für Updates
- Zugriff ausschließlich für Editor/Admin (Viewer blockiert via RBAC)
- Audit-Logs können nicht durch reguläre API-Aufrufe gelöscht werden

### 🔧 Empfehlung: Audit-Log-Archivierung
- Derzeit wachsen Logs unbegrenzt in SQLite
- **Empfehlung**: Rotation oder Export nach 90 Tagen implementieren

---

## CON.3 — Datensicherungskonzept

### ⚠️ Datenbankdatei (Nur Produktion)
- SQLite-Datei liegt unter `backend/asset_db.sqlite3`
- **Kein Backup-Mechanismus** konfiguriert
- **Empfehlung**: `chmod 600`, regelmäßige Backups, oder Migration zu PostgreSQL

---

## OPS.1.1.4 — Schutz vor Schadprogrammen

### ⚠️ HTTPS / TLS (Nur Produktion)
- Entwicklungsumgebung läuft über `http://localhost`
- `requireHttps: false` und `strictDiscoveryDocumentValidation: false` in der Frontend-Config
- HSTS-Header ist aktiv (wird bei HTTPS wirksam)
- **Empfehlung**: TLS-Zertifikat, Reverse-Proxy (nginx), `requireHttps: true`

---

## APP.3.2 — Webserver

### ✅ CORS-Konfiguration
- Origin strikt auf `http://localhost:4200` beschränkt
- Credentials erlaubt (`allow_credentials=True`)
- **Empfehlung für Produktion**: Origin auf die tatsächliche Domain ändern

### ⚠️ Swagger/OpenAPI-Dokumentation (Nur Produktion)
- Swagger UI ist unter `/docs` öffentlich erreichbar
- **Empfehlung**: In Produktion deaktivieren via `app = FastAPI(docs_url=None, redoc_url=None)`

---

## DER.1 — Detektion sicherheitsrelevanter Ereignisse

### ✅ Frontend-Sicherheit
- HTTP-Interceptor injiziert Bearer-Token nur für Backend-Anfragen (nicht für Keycloak-Realm-Endpoints)
- Auth-Guard verhindert unbefugten Zugriff auf geschützte Routen
- Role-Guard erzwingt rollenbasierte Seitensteuerung
- Token-Parsing im Frontend dient nur zur UI-Anzeige (keine sicherheitskritische Entscheidung)

---

## Prüfmatrix nach BSI-Bausteinen

| BSI-Baustein | Anforderung | Status |
|-------------|-------------|--------|
| APP.3.1 | A1 Authentifizierung | ✅ |
| APP.3.1 | A2 Zugriffssteuerung | ✅ |
| APP.3.1 | A4 Eingabevalidierung | ✅ |
| APP.3.1 | A11 Security Headers | ✅ |
| APP.3.1 | A14 Session-Management | ✅ |
| APP.3.2 | CORS-Konfiguration | ✅ |
| APP.3.2 | API-Dokumentation | ⚠️ Produktion |
| ORP.4 | A1 Benutzerverwaltung | ✅ |
| ORP.4 | A2 Berechtigungsvergabe | ✅ |
| ORP.4 | A9 Passwortrichtlinien | 🔧 Keycloak prüfen |
| OPS.1.1.3 | Schlüsselrotation | ✅ |
| OPS.1.1.5 | Audit-Logging | ✅ |
| OPS.1.1.5 | Log-Archivierung | 🔧 Empfehlung |
| CON.3 | Datensicherung | ⚠️ Produktion |
| OPS.1.1.4 | TLS/HTTPS | ⚠️ Produktion |
| DER.1 | Frontend-Absicherung | ✅ |
| DER.1 | Token-Handling | ✅ |
| DER.1 | Route-Schutz | ✅ |
