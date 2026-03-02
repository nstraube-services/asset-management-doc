# Infrastruktur-Architektur

Dieses Dokument beschreibt die Produktions-Deployment-Architektur für das Asset-Management-System.

## Überblick

Das System ist auf zwei Hauptserver-Umgebungen aufgeteilt, die über einen sicheren VPN-Tunnel verbunden sind. Diese Trennung stellt sicher, dass der Identity Provider (Keycloak) isoliert ist und unabhängig von den Anwendungsdiensten verwaltet werden kann.

## Architektur-Diagramm

```mermaid
graph TD
    subgraph "Öffentliches Internet"
        User["Benutzer Browser"]
    end

    subgraph "Cloud Server (Keycloak Host)"
        KC_FW["Virtuelle Firewall"]
        KC_Docker["Docker Engine"]
        KC["Keycloak Container"]
        WG1["Wireguard Peer A"]
        
        KC_FW --> KC_Docker
        KC_Docker --> KC
        KC <--> WG1
    end

    subgraph "Application Server (Docker Host)"
        APP_FW["Virtuelle Firewall"]
        APP_Docker["Docker Engine"]
        API["FastAPI Backend Container"]
        UI["Angular Frontend Container"]
        DB[("SQLite Datenbank")]
        WG2["Wireguard Peer B"]

        APP_FW --> APP_Docker
        APP_Docker --> UI
        APP_Docker --> API
        API <--> DB
        API <--> WG2
    end

    User -- HTTPS/443 --> KC_FW
    User -- HTTPS/443 --> APP_FW
    
    WG1 == "Sicherer Wireguard Tunnel" ==> WG2
```

## Komponentendetails

### 1. Cloud Server (Keycloak)
- **Rolle**: Dediziertes Identity und Access Management (IAM).
- **Sicherheit**: 
    - Geschützt durch eine **virtuelle Firewall**, die nur HTTPS (443) aus dem Internet und Wireguard-Traffic vom Application Server zulässt.
    - Hostet Keycloak innerhalb eines Docker-Containers.

### 2. Application Server
- **Rolle**: Primärer Host für die Anwendung.
- **Komponenten**:
    - **Frontend**: Angular Standalone-Anwendung, ausgeliefert über Nginx/Docker.
    - **Backend**: FastAPI (Python) Dienst.
    - **Datenbank**: Persistentes SQLite-Volume, das in den Backend-Container gemountet ist.
- **Sicherheit**:
    - Geschützt durch eine **virtuelle Firewall**, die HTTPS (443) für das Frontend und die API zulässt.
    - Kommuniziert mit Keycloak ausschließlich über den **Wireguard-Tunnel**.

### 3. Konnektivität (Wireguard)
- Ein **Wireguard VPN-Tunnel** bietet einen sicheren, verschlüsselten "virtuellen Cross-Connect" zwischen den beiden Servern.
- Dies ermöglicht der Backend-API, Token sicher gegen den Keycloak-Issuer zu validieren, ohne die internen Administrationsschnittstellen von Keycloak mehr als unbedingt nötig dem öffentlichen Web auszusetzen.

## Skalierbarkeit & Zukünftige Erwägungen
- Die SQLite-Datenbank kann durch eine verwaltete PostgreSQL-Instanz ersetzt werden, falls eine horizontale Skalierung des Backends erforderlich wird.
- Load Balancer können vor den virtuellen Firewalls eingeführt werden, um Hochverfügbarkeit zu gewährleisten.
