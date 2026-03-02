# Quick Start & Demo-Zugänge

## Dienste starten

```bash
# 1. Keycloak (Identity Provider)
docker-compose -f docker-compose-keycloak.yml up -d

# 2. Backend (FastAPI, Port 8000)
source venv/bin/activate
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000

# 3. Frontend (Angular, Port 4200)
cd frontend && npm run start
```

## Endpunkte

| Dienst | URL |
|--------|-----|
| Frontend | http://localhost:4200 |
| Backend API | http://localhost:8000 |
| Swagger UI | http://localhost:8000/docs |
| Keycloak Admin | http://localhost:8080 |

## Demo-Zugänge (Keycloak Realm: `assetman`)

| Rolle | Benutzername | Passwort | Berechtigung |
|-------|-------------|----------|-------------|
| Admin | georg.schmidt | georg | Vollzugriff (CRUD, Zuweisungen, Audit) |
| Editor | hans.peter | hans | Bearbeiten, Zuweisen, Audit lesen |
| Viewer | simon.mueller | simon | Nur eigene zugewiesene Assets sehen |
| Viewer | herbert.maier | herbert | Nur eigene zugewiesene Assets sehen |

## Funktionstest-Ablauf

1. **Login**: Öffne http://localhost:4200, klicke auf SSO Login, melde dich als `georg.schmidt` an
2. **Asset erstellen**: Dashboard → New Asset → Pflichtfelder ausfüllen → Speichern
3. **Asset zuweisen**: Assignments → "By Asset" → Asset suchen → Assign → User suchen → Bestätigen
4. **Audit prüfen**: Asset-Detailseite → Audit-Tab → Alle Aktionen mit Zeitstempel
5. **Viewer testen**: Neues Incognito-Fenster → Login als `simon.mueller` → Sieht nur zugewiesene Assets
6. **Logout testen**: In einem Tab abmelden → Anderer Tab wird automatisch ausgeloggt
