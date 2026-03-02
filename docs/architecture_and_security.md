# Systemarchitektur & Sicherheitskonzept

Diese Dokumentation beschreibt die Systemarchitektur und das Sicherheitskonzept des IT Asset Management Systems.

## 1. Systemarchitektur (Komponentenübersicht)

Das System basiert auf einer Dreischicht-Architektur mit einem Angular-Frontend, einem FastAPI-Backend und Keycloak als Identity Provider.

### 1.1 Architekturdiagramm

```mermaid
graph TD
    Browser["Angular Frontend<br/>(SPA, Port 4200)"] -->|REST API + Bearer Token| API["FastAPI Backend<br/>(Port 8000)"]
    Browser -->|OpenID Connect<br/>Authorization Code Flow| KC["Keycloak IdP<br/>(Port 8080)"]
    API -->|JWKS Validation<br/>+ Token Revocation| KC
    API -->|Read / Write| DB[("SQLite Datenbank<br/>asset_db.sqlite3")]

    subgraph "Security Middleware"
        API --> Headers["HTTP Security Headers"]
        API --> RBAC["RBAC Enforcement"]
        API --> Audit["Audit Logging"]
    end
```

### 1.2 Die Komponenten im Detail

#### Frontend (Angular 19)
- **Standalone Components** mit Angular Signals für reaktive UI
- **Routing Guards**: `authGuard` (Authentifizierung), `roleGuard` (Autorisierung)
- **HTTP Interceptor**: Injiziert Bearer-Token automatisch bei API-Aufrufen
- **OIDC Session Checks**: Cross-Tab-Logout via iframe-basiertes Session-Monitoring
- **Seiten**: Login, Dashboard, Asset-Liste, Asset-Detail, Zuweisungen (Dual-View)

#### Backend (FastAPI)
- **`main.py`**: REST-API mit 13 Endpunkten, Security-Header-Middleware, Audit-Logging
- **`auth.py`**: JWT-Validierung gegen Keycloak JWKS, User-Sync, RBAC-Dependencies
- **`schemas.py`**: Pydantic-Modelle für Eingabevalidierung (Typprüfung, Feldlängen, Leerstring-Bereinigung)
- **`models.py`**: SQLAlchemy-ORM (User, Asset, Assignment, AuditLog)
- **`config.py`**: Umgebungsvariablen via `pydantic-settings`

#### Datenbank (SQLite + SQLAlchemy)
- 4 Tabellen: `users`, `assets`, `assignments`, `audit_logs`
- Automatische Schema-Erstellung beim Start (`Base.metadata.create_all`)
- ORM-basierte Queries verhindern SQL-Injection

#### Identity Provider (Keycloak)
- OpenID Connect Authorization Code Flow
- Realm: `assetman`, Client: `asset-frontend`
- 3 Rollen: `viewer`, `editor`, `admin`
- JWKS-Endpoint für Public-Key-Verteilung

#### Docker-Container-Deployment
- **3 Services** via `docker-compose.yml`: `backend`, `frontend`, `keycloak`
- **Backend**: Multi-Stage Build (Python 3.12-slim), exponiert Port 8000
- **Frontend**: Multi-Stage Build (Node 20 → nginx Alpine), exponiert Port 80 (→ 4200)
- **nginx**: SPA-Routing (`try_files`), API-Reverse-Proxy (`/api/` → Backend), Security Headers
- **Keycloak**: Offizielles Image mit Realm-Import

#### Umgebungskonfiguration

| Variable | Beschreibung |
|----------|-------------|
| `DATABASE_URL` | SQLAlchemy DB-URL (Standard: `sqlite:///./backend/asset_db.sqlite3`) |
| `KEYCLOAK_URL` | Interne Keycloak-URL für JWKS-Fetch (Docker: `http://keycloak:8080`) |
| `KEYCLOAK_PUBLIC_URL` | Öffentliche URL für JWT-Issuer-Validierung (Docker: `http://localhost:8080`) |
| `KEYCLOAK_REALM` | Realm-Name (Standard: `assetman`) |
| `KEYCLOAK_CLIENT_ID` | Client-ID (Standard: `asset-frontend`) |

> **Hinweis:** Die Trennung von `KEYCLOAK_URL` und `KEYCLOAK_PUBLIC_URL` löst das Docker-Netzwerk-Problem: Der Browser erhält Tokens mit Issuer `http://localhost:8080`, aber der Backend-Container muss intern über `http://keycloak:8080` kommunizieren.

---

## 2. Sicherheitskonzept

### 2.1 Authentifizierung (OpenID Connect)

```mermaid
sequenceDiagram
    participant User as Browser
    participant FE as Angular Frontend
    participant KC as Keycloak
    participant API as FastAPI Backend

    User->>FE: Öffnet Anwendung
    FE->>KC: Authorization Code Request (PKCE)
    KC->>User: Login-Formular
    User->>KC: Credentials eingeben
    KC->>FE: Authorization Code
    FE->>KC: Token Exchange (Code → JWT)
    KC->>FE: Access Token + ID Token
    FE->>API: API Request + Bearer Token
    API->>API: JWT Validierung (RS256, JWKS)
    API->>API: Rolle extrahieren, RBAC prüfen
    API->>FE: Response
```

- Keine lokale Passwortverwaltung — ausschließlich Keycloak
- Token-Validierung via RS256 mit Keycloak JWKS Public Keys (5-Min-Cache-TTL)
- JWT Audience-Verifikation (`verify_aud: True`)
- Automatischer Silent Token Refresh im Hintergrund

### 2.2 Autorisierung (Rollensystem)

| Aktion | Viewer | Editor | Admin |
|--------|--------|--------|-------|
| Assets sehen (eigene) | ✅ | ✅ | ✅ |
| Assets sehen (alle) | ❌ | ✅ | ✅ |
| Assets bearbeiten | ❌ | ✅ | ✅ |
| Assets zuweisen/entziehen | ❌ | ✅ | ✅ |
| Assets sperren/entsperren | ❌ | ✅ | ✅ |
| Assets erstellen | ❌ | ❌ | ✅ |
| Assets löschen | ❌ | ❌ | ✅ |
| Audit-Log einsehen | ❌ | ✅ | ✅ |

- Backend-Enforcement via FastAPI `Depends()`:
  - `get_current_active_user` → Basis-Authentifizierung
  - `require_editor_role` → Editor + Admin
  - `require_admin_role` → Nur Admin
- Frontend-Enforcement via Angular Guards (`authGuard`, `roleGuard`)
- URL-Manipulation wird serverseitig mit HTTP 403 abgefangen

### 2.3 Session-Management

- **Logout**: Token wird serverseitig bei Keycloak revoziert (`/auth/revoke` Endpoint)
- **Cross-Tab Sync**: OIDC Session Checks (iframe) erkennen Logout in anderen Tabs
- **Event-Handling**: `session_terminated` → sofortiger lokaler Logout ohne Keycloak-Redirect
- **Token-Bereinigung**: OIDC-Callback-Parameter werden nach Login aus der URL entfernt

### 2.4 HTTP-Sicherheitsheader (Middleware)

| Header | Wert | Schutz |
|--------|------|--------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Downgrade |
| `X-Content-Type-Options` | `nosniff` | MIME-Sniffing |
| `X-Frame-Options` | `DENY` | Clickjacking |
| `X-XSS-Protection` | `1; mode=block` | Reflected XSS |
| `Content-Security-Policy` | `default-src 'self'` | Code Injection |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Info Leakage |
| `Cache-Control` | `no-store, no-cache, must-revalidate` | Cache Poisoning |

### 2.5 Audit-Logging

- Protokollierte Aktionen: `CREATE`, `UPDATE`, `DELETE`, `ASSIGN`, `RETURN`, `LOCK`, `UNLOCK`
- Jeder Eintrag enthält: Aktion, Benutzer-ID, Zeitstempel, Detail-JSON (Änderungs-Diff)
- Append-Only: Einträge können über die API nicht gelöscht oder verändert werden
- Zugriff nur für Editor/Admin (Viewer via RBAC blockiert)

### 2.6 Eingabevalidierung

- Pydantic-Schemas für alle API-Eingaben (Typen, Pflichtfelder, Feldlängen)
- `@validator`: Leere Strings → `None` (verhindert DB-Constraint-Konflikte)
- SQLAlchemy ORM: Parametrisierte Queries gegen SQL-Injection
- Status-Übergänge serverseitig validiert (z.B. kein manuelles `assigned`)

### 2.7 CORS

- Origin strikt auf `http://localhost:4200` beschränkt
- Credentials erlaubt für Cookie/Token-Übertragung
- Für Produktion: Origin auf die tatsächliche Domain ändern
