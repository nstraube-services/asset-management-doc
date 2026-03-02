# UML-Diagramme — IT Asset Management System

Zentrale Diagramme zur Veranschaulichung der Systemarchitektur und Geschäftsprozesse.

## 1. Use-Case-Diagramm

```mermaid
graph TD
    subgraph Akteure
        V["👤 Viewer"]
        E["👤 Editor"]
        A["👤 Admin"]
    end

    subgraph "Asset Management System"
        UC1["Assets anzeigen (eigene)"]
        UC2["Assets anzeigen (alle)"]
        UC3["Assets bearbeiten"]
        UC4["Assets zuweisen / entziehen"]
        UC5["Assets sperren / entsperren"]
        UC6["Assets erstellen"]
        UC7["Assets löschen"]
        UC8["Audit-Log einsehen"]
        UC9["Dashboard anzeigen"]
    end

    V --> UC1
    V --> UC9

    E --> UC1
    E --> UC2
    E --> UC3
    E --> UC4
    E --> UC5
    E --> UC8
    E --> UC9

    A --> UC1
    A --> UC2
    A --> UC3
    A --> UC4
    A --> UC5
    A --> UC6
    A --> UC7
    A --> UC8
    A --> UC9
```

---

## 2. Klassendiagramm (Datenbankmodelle)

```mermaid
classDiagram
    class User {
        +Integer id
        +String username
        +String email
        +String role
        +Boolean is_active
    }

    class Asset {
        +Integer id
        +String name
        +String typ
        +String seriennummer
        +String marke
        +String modell
        +String status
        +String standort
        +Float preis
        +Date kaufdatum
        +DateTime created_at
        +DateTime updated_at
    }

    class Assignment {
        +Integer id
        +Integer asset_id
        +Integer assigned_to_user_id
        +Integer assigned_by_user_id
        +DateTime assigned_at
        +DateTime returned_at
    }

    class AuditLog {
        +Integer id
        +String action
        +String entity_type
        +Integer entity_id
        +Integer user_id
        +DateTime timestamp
        +String details_json
    }

    User "1" -- "0..*" Assignment : empfängt (assigned_to_user_id)
    User "1" -- "0..*" Assignment : weist zu (assigned_by_user_id)
    Asset "1" -- "0..*" Assignment : wird zugewiesen
    User "1" -- "0..*" AuditLog : löst aus
```

---

## 3. Status-Lifecycle (Asset)

```mermaid
stateDiagram-v2
    [*] --> available : Asset erstellt

    available --> assigned : POST /assign
    available --> locked : POST /lock
    available --> in_repair : PATCH status=in_repair
    available --> defective : PATCH status=defective
    available --> to_be_destroyed : PATCH status=to_be_destroyed

    assigned --> available : POST /return
    assigned --> in_repair : PATCH status=in_repair (nach Return)

    in_repair --> available : PATCH status=available
    in_repair --> assigned : POST /assign

    locked --> available : POST /unlock

    defective --> available : PATCH status=available
    to_be_destroyed --> [*] : DELETE
```

---

## 4. Sequenzdiagramm: Authentifizierung & API-Request

```mermaid
sequenceDiagram
    participant Browser as Angular Frontend
    participant KC as Keycloak (OIDC IdP)
    participant API as FastAPI Backend
    participant DB as SQLite Datenbank

    %% Authentifizierung
    Browser->>KC: Authorization Code Request (PKCE)
    KC-->>Browser: Login-Formular
    Browser->>KC: Anmeldedaten
    KC-->>Browser: Authorization Code
    Browser->>KC: Token Exchange
    KC-->>Browser: Access Token (JWT) + ID Token

    %% API-Aufruf
    Browser->>API: PATCH /assets/42<br/>Header: Bearer <Token>

    activate API
    API->>API: JWT-Signatur prüfen (RS256, JWKS)
    API->>API: Issuer + Audience validieren
    API->>API: Rolle extrahieren & RBAC prüfen

    alt Rolle unzureichend
        API-->>Browser: 403 Forbidden
    else Token ungültig/abgelaufen
        API-->>Browser: 401 Unauthorized
    else Autorisierung erfolgreich
        API->>DB: UPDATE assets SET ... WHERE id = 42
        DB-->>API: OK
        API->>DB: INSERT INTO audit_logs (...)
        DB-->>API: OK
        API-->>Browser: 200 OK (Aktualisiertes Asset)
    end
    deactivate API
```

---

## 5. Sequenzdiagramm: Logout (Cross-Tab)

```mermaid
sequenceDiagram
    participant Tab1 as Browser Tab 1
    participant Tab2 as Browser Tab 2
    participant API as FastAPI Backend
    participant KC as Keycloak

    Tab1->>API: POST /auth/revoke {token}
    API->>KC: POST /revoke (Token Revocation)
    KC-->>API: 200 OK
    API-->>Tab1: {revoked: true}
    Tab1->>KC: End Session (logOut)
    KC-->>Tab1: Redirect → Login

    Note over Tab2: OIDC Session Check (iframe)
    Tab2->>KC: check_session_iframe
    KC-->>Tab2: session_terminated Event
    Tab2->>Tab2: logOut(true) — nur lokal
    Tab2->>Tab2: Navigate → /login
```
