# Testkonzept — IT Asset Management System

Dieses Dokument beschreibt die Teststrategie, Testinfrastruktur und alle Testsuiten des Projekts.

## 1. Teststrategie

| Ebene | Werkzeug | Fokus |
|-------|----------|-------|
| **Unit-Tests** | pytest | API-Endpunkte, RBAC, Status-Übergänge |
| **Integration** | FastAPI TestClient | HTTP-Request/Response-Zyklen gegen In-Memory-DB |
| **Manuell** | Browser / Swagger UI | E2E-Workflow, SSO-Login, Cross-Tab-Logout |

## 2. Testinfrastruktur

### Konfiguration (`pytest.ini`)

```ini
[pytest]
pythonpath = .
testpaths = backend/tests
asyncio_mode = auto
```

### Test-Fixtures (`backend/tests/conftest.py`)

Die Testinfrastruktur verwendet **Dependency-Injection-Overrides**, um die Keycloak-Authentifizierung zu umgehen und verschiedene Rollen zu simulieren:

| Fixture | Beschreibung |
|---------|-------------|
| `setup_database` | Erstellt/löscht die SQLite-Testdatenbank (Session-scope) |
| `db_session` | Frische DB pro Test (Drop + Create aller Tabellen) |
| `client` | FastAPI `TestClient` mit überschriebener DB-Dependency |
| `mock_admin` | Simuliert Admin-Benutzer (alle Endpoints erlaubt) |
| `mock_editor` | Simuliert Editor (CRUD erlaubt, aber kein Create/Delete) |
| `mock_viewer` | Simuliert Viewer (nur eigene Assets, kein Schreibzugriff) |
| `cleanup_overrides` | Räumt nach jedem Test alle Dependency-Overrides auf (autouse) |

## 3. Testsuiten

### 3.1 Asset-Tests (`test_assets.py` — 6 Tests)

| Test | Prüft |
|------|-------|
| `test_read_assets_admin` | Admin sieht alle Assets |
| `test_read_assets_viewer_only_assigned` | Viewer sieht nur zugewiesene Assets |
| `test_create_asset_admin` | Admin kann Assets erstellen (inkl. Preis, Kaufdatum) |
| `test_create_asset_editor_fails` | Editor darf keine Assets erstellen (403) |
| `test_update_asset_editor` | Editor kann Assets bearbeiten |
| `test_read_asset_audit_viewer_fails` | Viewer hat keinen Zugriff auf Audit-Log (403) |

### 3.2 Assignment-Tests (`test_assignments.py` — 5 Tests)

| Test | Prüft |
|------|-------|
| `test_assign_asset` | Asset zuweisen → Status wird `assigned` |
| `test_return_asset` | Zuweisung entziehen → Status wird `available` |
| `test_lock_asset` | Asset sperren → Status wird `locked` |
| `test_unlock_asset` | Asset entsperren → Status wird `available` |
| `test_lock_asset_with_active_assignment` | Zugewiesenes Asset kann nicht gesperrt werden (400) |

### 3.3 Auth-Tests (`test_auth.py` — 4 Tests)

| Test | Prüft |
|------|-------|
| `test_require_editor_role_success` | Editor-Fixture hat korrekte Rolle |
| `test_require_admin_role_success` | Admin-Fixture hat korrekte Rolle |
| `test_require_admin_role_fails_for_editor` | Editor → Admin-Guard → 403 |
| `test_require_editor_role_fails_for_viewer` | Viewer → Editor-Guard → 403 |

### 3.4 Permission-Tests (`test_permissions.py` — 4 Tests)

| Test | Prüft |
|------|-------|
| `test_viewer_access_assigned_asset` | Viewer sieht eigenes zugewiesenes Asset (200) |
| `test_viewer_access_unassigned_asset` | Viewer sieht fremdes Asset nicht (403) |
| `test_viewer_access_other_users_asset` | Viewer sieht Asset eines anderen Nutzers nicht (403) |
| `test_editor_access_unassigned_asset` | Editor sieht alle Assets inkl. Audit (200) |

## 4. Tests ausführen

```bash
# Virtuelle Umgebung aktivieren
source venv/bin/activate

# Alle Tests ausführen
pytest

# Mit Verbose-Output
pytest -v

# Einzelne Suite ausführen
pytest backend/tests/test_assets.py

# Nur einen Test
pytest backend/tests/test_assignments.py::test_assign_asset
```

## 5. Test-Abdeckung

| Bereich | Abdeckung |
|---------|-----------|
| RBAC (Viewer/Editor/Admin) | ✅ Vollständig |
| Asset CRUD | ✅ Create, Read, Update |
| Status-Übergänge | ✅ assign, return, lock, unlock |
| Viewer-Isolation | ✅ Eigene/fremde/nicht-zugewiesene Assets |
| Audit-Log Zugriffskontrolle | ✅ Viewer blockiert |
| Geschäftsregeln | ✅ Lock bei Zuweisung, Editor-Create-Block |

> [!NOTE]
> Die Tests verwenden eine separate SQLite-Testdatenbank (`test.db`), die nach jedem Testlauf automatisch bereinigt wird. Es werden keine Produktionsdaten beeinflusst.
