# IT Asset Management System

Ein vollständiges IT-Asset-Management-System mit Angular-Frontend und FastAPI-Backend, rollenbasierter Zugriffskontrolle (RBAC) via Keycloak SSO und lückenloser Revisionssicherheit (Audit-Logs).

## 1. Technischer Stack

| Schicht | Technologie |
|---------|------------|
| **Frontend** | Angular 19 (Standalone Components, Signals) |
| **Backend** | Python 3.12+, FastAPI (REST-API) |
| **Datenbank** | SQLite (ORM via SQLAlchemy) |
| **Validierung** | Pydantic |
| **Authentifizierung** | Keycloak (OpenID Connect, Authorization Code Flow) |
| **JWT-Validierung** | `python-jose` (RS256 via JWKS) |
| **HTTP-Client** | `httpx` (Token-Revokation) |

## 2. Funktionsumfang

### Asset-Verwaltung
- CRUD-Operationen für IT-Assets (Geräte, Lizenzen, Software)
- Felder: Name, Typ, Seriennummer, Marke, Modell, Status, Standort, Preis, Kaufdatum
- Status-Lifecycle: `available` → `assigned` → `available` / `in_repair` / `defective` / `locked` / `to_be_destroyed`
- Geschützte Status-Übergänge (z.B. kein manuelles Setzen von `assigned`)

### Zuweisungssystem (Assignments)
- Dual-Perspektive: Zuweisung nach **Gerät** oder nach **Nutzer** (umschaltbar)
- Durchsuchbare Autocomplete-Picker (statt nativer Dropdowns)
- Massenoperationen: Einem Nutzer mehrere Assets direkt zuweisen
- Revoke-Funktion: Zuweisungen entziehen
- Lock/Unlock: Assets vor versehentlicher Zuweisung schützen

### Sicherheit (BSI IT-Grundschutz konform)
- 3-stufiges RBAC: Viewer, Editor, Admin
- Viewer sehen ausschließlich eigene zugewiesene Assets
- 7 HTTP-Security-Header (HSTS, CSP, X-Frame-Options, etc.)
- Serverseitige Token-Revokation bei Logout
- Cross-Tab SSO-Logout-Synchronisation
- JWKS-Cache mit 5-Min-TTL für Schlüsselrotation
- Vollständiges Audit-Logging (CREATE, UPDATE, DELETE, ASSIGN, RETURN, LOCK, UNLOCK)

### Login-Screen
- SSO-Login über Keycloak
- Live-Status-Anzeige: Backend- und SSO-Verfügbarkeit mit Echtzeit-Polling

## 3. Installations- und Betriebsanleitung

### Voraussetzungen
- Python 3.12+ (inkl. `python3.12-venv`)
- Node.js >= 20.x + npm
- Docker (für Keycloak)
- Git

### Backend starten

```bash
# Repository klonen
git clone <repository_url>
cd asset-management

# Virtuelles Environment anlegen & aktivieren
python -m venv venv
source venv/bin/activate

# Abhängigkeiten installieren
pip install "fastapi[all]" uvicorn sqlalchemy pydantic pydantic-settings \
    "python-jose[cryptography]" httpx

# Server starten (Dev-Modus mit Hot-Reload)
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend starten

```bash
cd frontend
npm install
npm run start
```

### Keycloak starten

```bash
docker-compose -f docker-compose-keycloak.yml up -d
```

### Docker Deployment (alle Dienste)

```bash
# Alle 3 Container gleichzeitig starten (Backend, Frontend, Keycloak)
docker-compose up -d --build

# Logs ansehen
docker-compose logs -f

# Stoppen
docker-compose down
```

### Umgebungsvariablen

| Variable | Standard | Beschreibung |
|----------|----------|-------------|
| `DATABASE_URL` | `sqlite:///./backend/asset_db.sqlite3` | SQLAlchemy-Datenbank-URL |
| `KEYCLOAK_URL` | `http://localhost:8080` | Keycloak-URL (intern, für JWKS-Fetch) |
| `KEYCLOAK_PUBLIC_URL` | *(= KEYCLOAK_URL)* | Öffentliche Keycloak-URL (für JWT-Issuer-Validierung) |
| `KEYCLOAK_REALM` | `assetman` | Keycloak Realm-Name |
| `KEYCLOAK_CLIENT_ID` | `asset-frontend` | Keycloak Client-ID |

> [!IMPORTANT]
> In Docker muss `KEYCLOAK_PUBLIC_URL` auf die vom Browser erreichbare URL zeigen (z.B. `http://localhost:8080`), während `KEYCLOAK_URL` die Docker-interne Adresse nutzt (z.B. `http://keycloak:8080`).

### Zugänge

| Rolle | Benutzername | Passwort |
|-------|-------------|----------|
| Admin | georg.schmidt | georg |
| Editor | hans.peter | hans |
| Viewer | simon.mueller | simon |
| Viewer | herbert.maier | herbert |

### Endpunkte

| Dienst | URL |
|--------|-----|
| Frontend | http://localhost:4200 |
| Backend API | http://localhost:8000 |
| Swagger UI | http://localhost:8000/docs |
| Keycloak | http://localhost:8080 |

> [!NOTE]
> Bei erstmaligem Start wird die Datenbankdatei `backend/asset_db.sqlite3` automatisch mit allen Tabellen angelegt.

## 4. API-Übersicht

| Methode | Endpunkt | Rolle | Beschreibung |
|---------|----------|-------|-------------|
| GET | `/health` | — | Systemstatus |
| POST | `/auth/revoke` | — | Token-Revokation |
| GET | `/users` | Alle | Benutzerliste |
| GET | `/assets` | Alle* | Asset-Liste (*Viewer: nur eigene) |
| GET | `/assets/{id}` | Alle* | Asset-Detail |
| GET | `/assets/{id}/audit` | Editor+ | Audit-Trail |
| POST | `/assets` | Admin | Asset erstellen |
| PATCH | `/assets/{id}` | Editor+ | Asset bearbeiten |
| DELETE | `/assets/{id}` | Admin | Asset löschen |
| POST | `/assets/{id}/assign` | Editor+ | Asset zuweisen |
| POST | `/assets/{id}/return` | Editor+ | Zuweisung entziehen |
| POST | `/assets/{id}/lock` | Editor+ | Asset sperren |
| POST | `/assets/{id}/unlock` | Editor+ | Asset entsperren |

## 5. Projektstruktur

```
asset-management/
├── backend/
│   ├── main.py            # API-Endpunkte, Middleware, Audit
│   ├── auth.py            # JWT-Validierung, RBAC, User-Sync
│   ├── models.py          # SQLAlchemy Datenbankmodelle
│   ├── schemas.py         # Pydantic Eingabevalidierung
│   ├── database.py        # DB-Verbindung (konfigurierbar via DATABASE_URL)
│   ├── config.py          # Umgebungskonfiguration (Keycloak, DB)
│   ├── requirements.txt   # Gepinnte Python-Abhängigkeiten
│   ├── Dockerfile         # Multi-Stage Build (Python 3.12-slim)
│   ├── tests/             # pytest-Testsuiten (19 Tests)
│   └── asset_db.sqlite3   # SQLite-Datenbank (automatisch generiert)
├── frontend/
│   ├── Dockerfile         # Multi-Stage Build (Node 20 → nginx)
│   ├── nginx.conf         # SPA-Routing, API-Proxy, Security Headers
│   └── src/app/
│       ├── auth.service.ts       # OIDC Session-Management
│       ├── auth.config.ts        # Keycloak OIDC-Konfiguration
│       ├── auth.guard.ts         # Route-Schutz
│       ├── auth.interceptor.ts   # Bearer-Token-Injection
│       ├── role.guard.ts         # Rollenbasierter Route-Schutz
│       ├── asset.service.ts      # API-Client
│       ├── assignments/          # Zuweisungsseite (Dual-View)
│       ├── asset-list/           # Asset-Übersicht
│       ├── asset-detail/         # Asset-Detailseite + Audit-Log
│       ├── dashboard/            # Admin-Dashboard
│       └── login/                # Login mit SSO-Status
├── docs/                         # Projektdokumentation
├── docker-compose.yml            # Gesamt-Deployment (Backend + Frontend + Keycloak)
├── docker-compose-keycloak.yml   # Keycloak standalone
└── .dockerignore                 # Docker Build-Excludes
```

## 6. Dokumentation

| Dokument | Beschreibung |
|----------|-------------|
| [Architektur & Sicherheit](docs/architecture_and_security.md) | Systemarchitektur und Sicherheitskonzept |
| [Infrastruktur-Architektur](architecture.md) | Produktions-Deployment-Diagramm |
| [UML-Diagramme](docs/uml_diagrams.md) | Use-Case, Klassen-, Sequenzdiagramm |
| [Schutzbedarfsanalyse](docs/schutzbedarfsanalyse.md) | BSI-Schutzbedarf nach Grundwerten |
| [BSI Audit v1](docs/bsi_audit_01.md) | Erstaudit mit 9 Befunden |
| [BSI Audit v2](docs/bsi_audit_02.md) | Vollaudit (18 Prüfpunkte, 8 Bausteine) |
| [Testkonzept](docs/testing.md) | Teststrategie, 19 Tests, Fixtures, Ausführung |

## 7. Betriebs- und Wartungskonzept

- **Audit-Log**: Alle schreibenden API-Zugriffe werden protokolliert und sind via `/assets/{id}/audit` einsehbar
- **Patch-Management**: Abhängigkeiten regelmäßig aktualisieren (Dependabot/Renovate empfohlen)
- **Backup**: SQLite-Datei sichern oder PostgreSQL für Produktivbetrieb einsetzen
- **Produktion**: TLS aktivieren, Swagger UI deaktivieren, CORS-Origin anpassen
