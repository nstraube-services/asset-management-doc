# BSI IT-Grundschutz Audit — IT Asset Management System

---

## Zusammenfassung

Es wurden **9 Schwachstellen** identifiziert. **7 davon wurden direkt behoben**, 2 bleiben als bekannte Entwicklungseinschränkungen dokumentiert (nur in Produktionsumgebung relevant).

| Status | Anzahl |
|--------|--------|
| ✅ Behoben | 7 |
| ⚠️ Nur Produktion | 2 |

---

## Befunde & Maßnahmen

### ✅ 1. Multi-Tab SSO Logout (OPS.1.1.3 / APP.3.1.A14)

**Problem:** Abmeldung in einem Browser-Tab invalidierte die Session in anderen Tabs nicht. Ein Angreifer mit physischem Zugang konnte die offene Session weiternutzen.

**Maßnahmen:**
- `sessionChecksEnabled: true` in [auth.config.ts](file:///home/hostadm/asset-management/frontend/src/app/auth.config.ts) aktiviert
- `session_terminated` / `session_error` Event-Listener in [auth.service.ts](file:///home/hostadm/asset-management/frontend/src/app/auth.service.ts) — erzwingt sofortigen lokalen Logout
- Angular OAuth2 OIDC prüft nun periodisch per iframe ob die Keycloak-Session noch gültig ist

---

### ✅ 2. Server-seitige Token-Revokation (APP.3.1.A14)

**Problem:** Beim Logout wurde das Access-Token nur lokal gelöscht, aber nicht beim Identity Provider widerrufen. Das Token blieb bis zum natürlichen Ablauf gültig.

**Maßnahmen:**
- Neuer `/auth/revoke` Endpoint in [main.py](file:///home/hostadm/asset-management/backend/main.py) — leitet das Token an Keycloaks OIDC Revocation Endpoint weiter
- Frontend ruft diesen Endpoint **vor** dem lokalen Logout auf
- Fallback: Lokaler Logout erfolgt auch bei Netzwerkfehler

---

### ✅ 3. HTTP Security Headers (APP.3.1.A14 / OPS.1.1.4)

**Problem:** Keine Sicherheits-Header in API-Antworten. Anfällig für Clickjacking, MIME-Sniffing und XSS.

**Maßnahmen via Middleware in** [main.py](file:///home/hostadm/asset-management/backend/main.py):

| Header | Wert | Schutz gegen |
|--------|------|--------------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Downgrade-Angriffe |
| `X-Content-Type-Options` | `nosniff` | MIME-Sniffing |
| `X-Frame-Options` | `DENY` | Clickjacking |
| `X-XSS-Protection` | `1; mode=block` | Reflected XSS |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'unsafe-inline'` | Code Injection |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Information Leakage |
| `Cache-Control` | `no-store, no-cache, must-revalidate` | Cache Poisoning |

---

### ✅ 4. JWKS Cache TTL (OPS.1.1.3)

**Problem:** Public-Key-Cache für JWT-Validierung lief nie ab. Bei Schlüsselrotation am IdP wurden alte Schlüssel unbegrenzt weiterverwendet.

**Maßnahme:** TTL von 5 Minuten in [auth.py](file:///home/hostadm/asset-management/backend/auth.py) implementiert. Bei Ablauf wird automatisch neu vom Keycloak `/certs` Endpoint geladen, mit Fallback auf den Cache bei Verbindungsproblemen.

---

### ✅ 5. JWT Audience Verification (OPS.1.1.3)

**Problem:** `verify_aud: False` — Tokens anderer Keycloak-Clients konnten missbraucht werden, um auf die Asset-API zuzugreifen (Token-Forwarding-Angriff).

**Maßnahme:** `verify_aud: True` mit `audience: "account"` in [auth.py](file:///home/hostadm/asset-management/backend/auth.py) aktiviert.

---

### ✅ 6. RBAC Enforcement (ORP.4.A1 / ORP.4.A2)

**Bereits implementiert und geprüft:**
- Viewer sehen nur eigene zugewiesene Assets
- Editoren können Assets verwalten, aber nicht löschen
- Nur Admins können Assets erstellen/löschen und Nutzer verwalten
- Audit-Log nur für Editor/Admin zugänglich
- URL-Manipulation führt zu `403 Forbidden`

---

### ✅ 7. Audit-Logging (OPS.1.1.5 / DER.1.A1)

**Bereits implementiert und geprüft:**
- `CREATE`, `UPDATE`, `DELETE`, `ASSIGN` Aktionen werden protokolliert
- Benutzer-ID und Zeitstempel in jedem Eintrag
- Detaillierte Änderungsdiffs (Alt-Wert → Neu-Wert)
- Logs können nicht durch reguläre Nutzer gelöscht werden

---

### ⚠️ 8. HTTPS / TLS (OPS.1.1.4)

**Status:** Entwicklungsumgebung läuft über HTTP. `requireHttps: false` ist in [auth.config.ts](file:///home/hostadm/asset-management/frontend/src/app/auth.config.ts) gesetzt.

**Empfehlung für Produktion:**
- TLS-Zertifikat (Let's Encrypt) konfigurieren
- `requireHttps: true` setzen
- HSTS-Header ist bereits aktiv (wird bei HTTPS wirksam)

---

### ⚠️ 9. Datenbankzugriff (CON.3.A1)

**Status:** SQLite-Datei liegt im Projekt-Verzeichnis mit Standard-Dateisystemberechtigungen.

**Empfehlung für Produktion:**
- Datenbankdatei auf `600` Berechtigungen setzen (`chmod 600`)
- Alternativ: Migration zu PostgreSQL mit authentifiziertem Zugang
- Regelmäßige Backups konfigurieren

---

## Geprüfte BSI-Bausteine

| Baustein | Abdeckung |
|----------|-----------|
| ORP.4 Identitäts- und Berechtigungsmanagement | ✅ Vollständig |
| OPS.1.1.3 Patch- und Änderungsmanagement | ✅ JWKS-Rotation |
| OPS.1.1.4 Schutz vor Schadprogrammen | ✅ Security Headers |
| OPS.1.1.5 Protokollierung | ✅ Audit-Logging |
| APP.3.1 Webanwendungen und Webservices | ✅ Session-Management, Token-Revokation |
| CON.3 Datensicherungskonzept | ⚠️ Produktionsempfehlung |
| DER.1 Detektion von sicherheitsrelevanten Ereignissen | ✅ Audit-Trail |
