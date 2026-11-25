# OneDoor teknisk arkitektur

Denne dokumentation er målrettet IT-afdelingen. 

Den beskriver OneDoor fra et infrastruktur-, netværks- og driftsperspektiv uden tekniske udviklerdetaljer.

---

## 1. Deployment-overblik


### Diagram

```mermaid
flowchart TB
    subgraph users [Brugere]
        Browser[Webbrowser]
    end
    subgraph customer [Infrastruktur]
        ReverseProxy[Reverse proxy / load balancer]
        OneDoor[OneDoor Server]
    end
    subgraph external [Eksterne tjenester]
        Datafordeler[Datafordeleren]
        OWS[OWS/WMS/WFS kortlag]
        Septima[Septima tjenester]
    end
    Browser --> ReverseProxy
    ReverseProxy --> OneDoor
    OneDoor --> Datafordeler
    OneDoor --> OWS
    OneDoor --> Septima
```

### Deployment-typer

OneDoor kan køres på flere måder:

| Type | Beskrivelse |
|------|-------------|
| **Standalone** | OneDoor kører direkte på en server og lytter på en port (fx 3000). Brugere tilgår serveren direkte. |
| **Bag reverse proxy** | OneDoor kører bag en reverse proxy (fx Apache, nginx, Traefik). Proxyen håndterer SSL/TLS, load balancing og terminerer på port 80/443. |
| **IIS** | På Windows kan OneDoor køres under Internet Information Services (IIS) via iisnode. Se hoved-README for web.config. |

### Trafikflow

1. **Brugere** – Åbner OneDoor i webbrowser. Trafikken går til OneDoor server (direkte eller via reverse proxy).
2. **OneDoor Server** – Modtager HTTP/HTTPS-requests, serverer webapplikationen og API'et.
3. **Eksterne tjenester** – OneDoor initierer udgående forbindelser til Datafordeleren, OWS-kilder og evt. Septima-tjenester for at hente data.

OneDoor er en **single-node** applikation. For høj tilgængelighed anbefales load balancer foran flere instanser.

---

## 2. Netværkskrav

Porte, firewall og udgående forbindelser for OneDoor.

### Diagram

```mermaid
flowchart LR
    subgraph inbound [Indgående trafik]
        Users[Brugere]
        Users -->|HTTP/HTTPS| OneDoor[OneDoor Server]
    end
    subgraph outbound [Udgående trafik fra OneDoor]
        OneDoor --> Datafordeler[Datafordeleren]
        OneDoor --> OWS[OWS/WMS/WFS]
        OneDoor --> CDN[cdn.jsdelivr.net]
        OneDoor --> Frontend[one-door-ng.septima.dk]
        OneDoor --> Septima[Septima API]
    end
```

### Indgående trafik

| Retning | Port | Beskrivelse |
|---------|------|-------------|
| Brugere → OneDoor | Konfigurerbar (fx 3000, 80, 443) | HTTP eller HTTPS. Ved reverse proxy typisk 80/443. |

OneDoor lytter på den port, der angives i `config.json` (fx `"port": 3000`).

### Udgående trafik

OneDoor skal kunne lave udgående HTTPS-forbindelser til følgende:

| Tjeneste | Formål | Påkrævet |
|----------|--------|----------|
| **Datafordeleren** | Matrikel, BBR, ejendomsdata | Ja, hvis Datafordeler-integration bruges |
| **OWS/WMS/WFS** | Kortlag og geodata | Ja, afhænger af konfiguration |
| **one-door-ng.septima.dk** | Frontend JavaScript (webapp) | Ja, standard setup |
| **cdn.jsdelivr.net** | Chart.js og andre biblioteker | Ja, standard setup |
| **Septima API** (skåfoto, POI m.fl.) | Valgfrie tjenester | Kun hvis konfigureret |
| **Azure AD** | Autentificering | Kun hvis Azure SSO bruges |
| **LDAP/AD** | Gruppebaserede tilladelser | Kun hvis LDAP er aktiveret |
| **PostgreSQL** | Admin-panel data | Kun hvis admin er aktiveret |

### Firewall-whitelist

IT-afdelingen bør sikre udgående HTTPS (port 443) til:

- `*.datafordeler.dk` eller den konkrete Datafordeler-URL
- Egne eller tredjeparts OWS-/WMS-/WFS-servere
- `one-door-ng.septima.dk`
- `cdn.jsdelivr.net`
- Evt. `*.septima.dk` for Septima-tjenester

### CORS

Hvis OneDoor bruges fra andre domæner (embed, iframe), skal `allow_origins` i konfigurationen inkludere de tilladte origins.

---

## 3. Integration-overblik

OneDoor henter data fra forskellige eksterne kilder. Denne oversigt beskriver, hvad der integreres med, og hvilke credentials der typisk kræves.

### Diagram

```mermaid
flowchart TB
    OneDoor[OneDoor Server]
    OneDoor --> Datafordeler[Datafordeleren]
    OneDoor --> OWS[OWS/WMS/WFS]
    OneDoor --> Septima[Septima tjenester]
    OneDoor --> PostgreSQL[(PostgreSQL)]
    Datafordeler -.->|"Certifikat + brugernavn/adgangskode"| OneDoor
    Septima -.->|"Token"| OneDoor
    PostgreSQL -.->|"Admin-panel only"| OneDoor
```

### Datakilder

| Tjeneste | Formål | Credentials |
|----------|--------|--------------|
| **Datafordeleren** | Matrikel, BBR, ejendomsdata, jordstykkeoplysninger m.m. | OCES-certifikat + brugernavn og adgangskode. Leveres af Geodatastyrelsen. |
| **OWS/WMS/WFS** | Kortlag, geodata (til kortvisning og søgning) | Typisk offentligt tilgængelige. Evt. brugernavn/adgangskode hvis krævet af kilden. |
| **Septima (skåfoto, POI m.fl.)** | Valgfrie tjenester | API-token. Leveres af Septima. |
| **PostgreSQL** | Admin-panel: OWS-servere, lag, ejere | Kun når admin-panelet er aktiveret. Database-credentials i konfiguration. |

### Hvad IT skal sikre

- **Datafordeleren**: Eget OCES-certifikat og credentials skal være tilgængelige for OneDoor. Certifikatet placeres typisk i konfigurationsmappen.
- **OWS/WMS/WFS**: URL'er konfigureres pr. organisation/konfiguration. IT skal sikre netværksadgang til de angivne servere.
- **Septima**: Hvis Septima-tjenester bruges, skal API-tokens konfigureres. Kontakt Septima for tokens.
- **PostgreSQL**: Hvis admin bruges, skal en PostgreSQL-database stilles til rådighed og forbindelsesoplysninger angives.

### Konfigurationsplacering

Integrationer konfigureres i YAML-filer under `config/organisations/<org>/configurations/<config>/`. Credentials og tokens placeres typisk i `params.yml` med reference til miljøvariabler eller hemmelige filer, hvor det er muligt.

---

## 4. Systemkrav

Hardware-, software- og driftskrav til OneDoor Server.

### Software

| Krav | Version / beskrivelse |
|------|------------------------|
| **Node.js** | 18 eller nyere (se package.json `engines`) |
| **pnpm** | Anbefales til installation ([pnpm.io](https://pnpm.io)) |
| **Operativsystem** | Windows eller Linux |

### Hardware (anbefaling)

| Ressource | Anbefaling |
|-----------|------------|
| **Hukommelse** | Minimum 512 MB, anbefales 1 GB+ |
| **Diskplads** | Afhænger af konfiguration. Konfigurationsfiler, certifikater og evt. logfiler. Mindst få hundred MB. |
| **CPU** |  Minimalt |

### Windows – IIS

Hvis OneDoor kører under IIS, skal følgende være installeret:

- **IIS** (Internet Information Services)
- **IIS ARR** (Application Request Routing)
- **IIS URL Rewrite**
- **iisnode** – Node.js hosting til IIS


### Installation

OneDoor installeres som npm-pakke:

```bash
pnpm add @septima/onedoor-server
```

Der skal være adgang til Septima NPM-registry og have logget ind. Credentials leveres af Septima.

### Konfiguration

- **CONFIG_PATH** – Miljøvariabel der peger på mappen med konfigurationsfiler.
- **config/config.json** – Hovedkonfiguration: port, servernavn, publicEndpoint, logLevel, uiDevMode m.fl.

### Drift

- OneDoor kører som en enkelt Node.js-proces.
- Logging sker via Pino. Logniveau konfigureres i config.json.
- Ved IIS: iisnode håndterer process lifecycle og genstart ved ændringer i watched files.

---

## 5. Sikkerhed og autentificering

OneDoor understøtter flere autentificeringsmetoder. IT-afdelingen skal konfigurere den valgte metode i overensstemmelse med gældende politikker.

### Diagram

```mermaid
flowchart TB
    User[Bruger]
    User -->|"1. Request"| OneDoor[OneDoor Server]
    OneDoor -->|"2. Identifikation"| AuthSource[Auth-kilde]
    AuthSource -.->|"3. Bruger + grupper"| OneDoor
    OneDoor -.->|"4. Tilladelser"| Response[Svar til bruger]
    subgraph AuthSource [Mulige kilder]
        Bearer[Bearer token]
        Azure[Azure AD]
        IIS[IIS/LDAP]
    end
```

### Understøttede metoder

| Metode | Beskrivelse | Anvendelse |
|--------|-------------|------------|
| **Anonym** | Ingen login. Alle får de tilladelser, der er angivet for anonyme brugere. | Udvikling, demo, offentlige installationer. |
| **Bearer token** | Statiske tokens konfigureres i config. Header `Authorization: Bearer <token>`. | Automatiserede kald, integrationspartnere. |
| **Azure AD** | Bruger Azure Static Web Apps eller tilsvarende. Bruger-info via header `x-ms-client-principal`. | SSO med Microsoft 365 / Azure AD. |
| **IIS / Windows-auth** | Bruger Windows-integrated auth via IIS. `x-iisnode-logon_user` indeholder brugeren. | On-premise, Active Directory. |
| **LDAP-grupper** | Ved IIS-auth kan brugerens grupper hentes fra LDAP/AD. Tilladelser mappes til grupper. | Gruppebaseret adgangskontrol med AD. |

### Konfiguration

Autentificering styres i `config/onedoor/config.yml` under `auth`:

- `enabled: true/false` – Aktiverer eller deaktiverer auth.
- `azure: true/false` – Bruger `x-ms-client-principal` fra Azure.
- `iis: true/false` – Bruger `x-iisnode-logon_user` fra IIS.
- `ldap_groups: true/false` – Henter grupper fra LDAP ved IIS-auth.
- `tokens` – Liste over Bearer-tokens med tilhørende tilladelser.
- `groups` – Mapping fra LDAP-gruppe til tilladelser.
- `ldap` – LDAP/AD-forbindelsesoplysninger (url, base, dn, password).


### Tilladelser

Tilladelser angives som stier, f.eks. `server`, `server/septima/01-plus`, eller med udelukkelser som `server/.../!skraafoto`. Konfigurationen definerer præcis hvilke kilder og detaljer hver bruger/gruppe må tilgå.
