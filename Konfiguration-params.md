# Konfiguration: params.yml

`params.yml` indeholder parametre for en OneDoor-profil: credentials til Datafordeleren, tokens til tjenester, kommunekode og andre værdier som søgere og detailhandlers bruger. Filen ligger i hver konfiguration og importeres via `config.yml`.

**Placering:** `config/organisations/<organisation>/configurations/<profil>/params.yml`

**Eksempel:** [config/organisations/septima/configurations/01-plus/params.yml](https://github.com/Septima/onedoor-server/blob/main/config/organisations/septima/configurations/01-plus/params.yml)

---

## Hvad bruges filen til?

`params.yml` samler alle **parametre** for en profil ét sted. Søgere og andre moduler henviser til værdierne via `_ref: $.parameters.<nøgle>`. Det giver:

- **Centraliseret opsætning** – credentials og tokens ligger i én fil
- **Genbrug** – flere søgere kan bruge samme parameter
- **Profilspecifik tilpasning** – hver profil har sine egne værdier

---

## Sådan importeres params.yml

I `config.yml` for profilen skal `params` stå under `import.sections`:

```yaml
import:
  sections:
    - name: params
      dir: $.env.configDir
```

`dir: $.env.configDir` betyder at `params.yml` forventes i samme mappe som `config.yml`.

---

## Indstillinger

### kommunekode
- **Formål:** Begrænser søgning til bestemte kommuner. Bruges af mange searchere (DAWA, BBR, matrikel osv.).
- **Fil:** params.yml, linje 4
- **Værdier:**
  - `"*"` – alle kommuner
  - `"101"` – én kommune (fx København)
  - `"101 157"` – flere kommuner adskilt af mellemrum
- **Eksempel:** `kommunekode: "101"`
- **Kommentar i fil:** "101": København, "101 157": København og Gentofte

---

### datafordeler
- **Formål:** Credentials til Datafordeleren.

| Felt | Linje | Formål | Eksempel |
|------|-------|--------|----------|
| username | 8 | Bruger til Datafordeleren | `WJKYFPZASN` |
| password | 9 | Adgangskode | `fgd4Septima` |
| certifikat.passphrase | 11 | Passphrase til p12-certifikat | `"diAxyPb.w7g0"` |
| certifikat.dir | 12-13 | Mappe til certifikat (typisk org-mappen) | `_ref: $.env.organisationDir` |
| certifikat.filename | 14 | Certifikatfil (p12) | `"2023_OCES3_SEPTIMA_PS_DATAFORDELER.p12"` |

---

### skraafoto
- **Formål:** Token til Septimas skråfotoservice.

| Felt | Linje | Formål |
|------|-------|--------|
| token | 17 | API-token fra Septima |

---

### poi
- **Formål:** Parametre til POI-søgning (virksomheder, skoler osv.).

| Felt | Linje | Formål | Værdier |
|------|-------|--------|---------|
| token | 20 | API-token | Fra Septima |
| hovedtyper | 21 | Hovedkategorier | `['*']` for alle, `[]` for ingen |
| undertyper | 22 | Underkategorier | `['*']`, `[]` eller specifikke typer (fx `['grundskole','gymnasieskole']`) |

---

### gsearch
- **Formål:** Ressourcer i GSearch søgeren skal bruge.

| Felt | Linje | Formål | Mulige værdier |
|------|-------|--------|----------------|
| targets | 28-36 | Liste af enheder |`Adresser`, `Husnummer` `Stednavne`, `Navngiven vej` `matrikelnumre`, `kommuner`, `opstillingskredse`, `politikredse`, `postdistrikter`, `regioner`, `retskredse`, `sogne`, `matrikelnumre_udgaaet` |

---

### plansystem
- **Formål:** Planlag fra plansystem, der skal hentes og søges i.

| Felt | Linje | Formål | Mulige værdier |
|------|-------|--------|----------------|
| targets | 39-50 | Liste af plantyper | `vedtagetlokalplan`, `lokalplanforslag`, `kommuneplanramme`, `kommuneplantillaeg`, `kommuneplantillaeg_alle`, `byggefelt`, `delomraade`, `regionplan`, `zonestatus`, `kystnaerhedszone`, `vedtagetkloakopland`, `mulighedforudtraedenkloakopland`, `transportkorridor` |

---

### dagiInfo
- **Formål:** Hvilke DAGI-felter der vises i resultater (kommuner, sogne, kredse osv.).

| Felt | Linje | Formål | Mulige værdier |
|------|-------|--------|----------------|
| fields | 53-57 | Felter der returneres | `kommuner_result`, `sogne_result`, `opstillingskredse_result`, `politikredse_result`, `retskredse_result` |

---

### offentligeLinksForAdresseJordstykke
- **Formål:** Hvilke eksterne links der vises for adresser og jordstykker.

| Felt | Linje | Formål | Mulige værdier |
|------|-------|--------|----------------|
| links | 60 | Liste af link-typer | `jfa`, `bbrmeddelelse`, `bbrejendom`, `boligejer.dk`, `vurdering`, `bbkort`, `ois`, `geokoder`, `retbbr`, `skraafoto`, `skraafoto_js`, `skraafoto_dataforsyningen`, `sdfekort`, `plankort` |

---

### planInfo
- **Formål:** Hvilke felter der vises for lokalplaner (lp) og kommuneplantillaeg (kpl).

| Felt | Linje | Formål | Eksempel |
|------|-------|--------|----------|
| fields.lp | 63 | Lokalplan-felter | `plannr`, `plannavn`, `anvendelsegenerel`, `doklink`, `anvspec`, `datovedt`, `datoforsl` |
| fields.kpl | 64 | Kommuneplantillaeg-felter | `plannr`, `plannavn`, `distrikt`, `anvendelsegenerel`, `notbebygom`, `notat`, `datovedt`, `datoforsl` |

---

### tinglysning_dk
- **Formål:** Certifikat til tinglysning. Kan referere til datafordeler-certifikat via `_ref`.

```yaml
tinglysning_dk:
  certifikat:
    passphrase:
      _ref: $.parameters.datafordeler.certifikat.passphrase
    certificateDir:
      _ref: $.parameters.datafordeler.certifikat.dir
    certificateFilename:
      _ref: $.parameters.datafordeler.certifikat.filename
```

---

### geoPartner tinglysning
- **Formål:** Credentials til GeoPartner.

| Felt | Linje | Formål |
|------|-------|--------|
| userName | 76 | Brugernavn |
| passWord | 77 | Adgangskode |

---

### s4Index
- **Formål:** Forbindelse til Spatial Suite / S4-index (bruges hvis s4index importeres).

| Felt | Linje | Formål | Eksempel |
|------|-------|--------|----------|
| host | 25 | S4 API-URL | `http://spatialsuite440.kpc.asus:8080` eller `https://kbhkort.kk.dk` |
| datasources | 26 | Datakilder | `"*"` for alle |

---

### kommunalePEnheder_url
- **Formål:** URL til kommunale produktionseenheder. Bruges af searchere der viser P-enheder.
- **Fil:** params.yml, linje 5
- **Eksempel:** `"https://data-api.septima.dk/postgrest/produktionsenhed_detaljer?token=...&cvrnummer=eq.29189854"`

---

## Sådan ændrer du i params.yml

1. **Åbn filen** i `config/organisations/<org>/configurations/<profil>/params.yml`
2. **Ret værdierne** under `parameters:` – YAML-indrykning skal overholdes
3. **Gem** og genstart serveren – ændringer træder i kraft ved næste request til profilen

**Tips:**
- Brug `_ref: $.parameters.xxx` for at referere til andre parametre (fx at tinglysning genbruger Datafordelerens certifikat i stedet for at duplikere indstillingerne)
- `$.env.organisationDir` peger på organisation-mappen; certifikater ligger ofte der
- Kun tilføj de parametre din profil bruger – se `_ref` i config.yml og importerede searchere for at finde ud af hvilke

---

## Eksempel – minimal params.yml

```yaml
parameters:
  kommunekode: "*"
  datafordeler:
    username: DIN_BRUGER
    password: DIN_ADGANGSKODE
    certifikat:
      passphrase: "CERT_PASSPHRASE"
      dir:
        _ref: $.env.organisationDir
      filename: "dit-certifikat.p12"
  skraafoto:
    token: DIT_SKRAAFOTO_TOKEN
  poi:
    token: DIT_POI_TOKEN
    hovedtyper: ['*']
    undertyper: []
  gsearch:
    targets:
      - matrikelnumre
  plansystem:
    targets:
      - vedtagetlokalplan
      - lokalplanforslag
```
