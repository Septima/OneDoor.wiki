# Konfiguration: config.yml

`config.yml` er hovedkonfigurationsfilen for hver profil under `config/organisations/<org>/configurations/<profil>/`. Den definerer metadata, importer, søgning (controller/searchers) og detaljehandlers (faner ved klik).

---

## Placering

| Kontekst | Placering |
|----------|-----------|
| Profil-konfiguration | `config/organisations/<org>/configurations/<profil>/config.yml` |
| OneDoor-frontend (f.eks. auth, admin) | `config/onedoor/config.yml` – anden fil, se [config-config.json](config-config.json.md) for serveren |

Dokumenten her handler kun om profilernes config.yml i configurations-mapperne.

---

## Overordnet struktur

```yaml
metadata:
  displayname: Profilnavn
  description: Kort beskrivelse
  homepage: https://...

import:
  sections:
    - name: params
      dir: $.env.configDir
    # ... flere imports

controller:
  _type: Septima.Search.Controller
  _options:
    blankBehavior: search
  searchers:
    - _ref: $.searchers.dawa
    - _ref: $.searchers.gsearch
    # ...

searchers:
  dawa:
    _ref: $.standardkommune.dawa
    detailhandlers:
      - _ref: $.detailhandlers.omHusnummeret
  # ...

detailhandlers:
  omHusnummeret:
    _type: Septima.Search.ComposedDetailsHandler
    # ...
```

---

## metadata

| Felt | Type | Beskrivelse |
|------|------|-------------|
| `displayname` | streng | Navn på profilen (fx i profilvælger) |
| `description` | streng | Kort beskrivelse af profilen |
| `homepage` | URL | Link til hjælpeside / startside |

---

## import.sections

Liste over YAML-filer der **merges** ind i konfigurationen. Rækkefølgen betyder noget – senere filer overstyrer tidligere.

Hver sektion har:
- `name` – filnavn uden .yml (fx `params` → params.yml)
- `dir` – base-sti (se nedenfor)

**OBS:** Hvis en angivet fil ikke findes, fejler serveren ved opstart.

### dir-værdier

| dir | Betyder | Eksempel |
|-----|---------|----------|
| `$.env.configDir` | Samme mappe som config.yml | `<profil>/params.yml` |
| `$.env.organisationDir` | Organisation-mappen | `<org>/datafordeler.yml` |
| `$.env.libDir/lib/standardkommune` | Delt standardkommune-bibliotek | `lib/standardkommune/tingbog.yml` |

### Typiske imports

| name | Fil | Indhold |
|------|-----|---------|
| params | params.yml | Credentials, kommunekode, tokens |
| standardkommune | standardkommune.yml | DAWA, GSearch, BBR, POI, plansystem m.fl. |
| tingbog | tingbog.yml | Tingbog/tinglysning fra Septima |
| tinglysning | tinglysning.yml | Direkte tinglysning.dk + GeoPartner |
| dmp | dmp.yml | Konfliktanalyse mod DMP |
| hearinglist | hearinglist.yml | Hørings-/ejerlistefunktioner |
| guide | guide.yml | Hjælpetekster (søgbare) |
| ejerservice | ejerservice.yml | Ejerservice-integration |
| pgindex | pgindex.yml | PostgreSQL-søgning (fx fredede områder) |
| s4index | s4index.yml | Spatial Suite/s4 Index |
| arcgis | arcgis.yml | ArcGIS-søgning |
| search | search.yml | Alternativ detaljehandler-struktur (fx 03-search) |
| havn | havn.yml | Kajnumre/havne (fx Aarhus-Havn) |

---

## controller

Styrer hovedlogikken for søgningen.

| Felt | Beskrivelse |
|------|--------------|
| `_type` | Altid `Septima.Search.Controller` |
| `_options.blankBehavior` | Typisk `search` – hvad der sker ved tom søgning |
| `searchers` | Liste over searcher-referencer – disse er de søgninger der kører ved brugerens forespørgsel |

### Sætte søgere til/fra

Udkommentér med `#` for at slå en søger fra:

```yaml
searchers:
  - _ref: $.searchers.dawa
  - _ref: $.searchers.gsearch
  #- _ref: $.searchers.poi
  - _ref: $.searchers.ejendomme
```

---

## searchers

Map af søgere. Typisk bruges `_ref: $.standardkommune.xxx` til fælles søgere og lokale overstyringer via `detailhandlers`.

### Almindelige searcher-typer

| Searcher | Kilde | Beskrivelse |
|----------|-------|-------------|
| dawa | standardkommune | Adresser, veje (DAWA) |
| gsearch | standardkommune | Jordstykker (matrikel) |
| plansystem | standardkommune | Planer |
| stednavne | standardkommune | Geo-stednavne |
| cvr | standardkommune | CVR/virksomheder |
| kommunaleproduktionsenhed | lokalt/params | Kommunale p-enheder |
| poi | standardkommune | Steder (POI) |
| ejendomme | standardkommune | Ejendomme |
| bbr | standardkommune | Bygninger (BBR) |
| skoledistrikter | standardkommune | Skoledistrikter |
| tingbog.searcher | tingbog.yml | Tingbog/tinglysning |
| geometrysearcher | lokalt | Søgning på geometri (tegning) |
| geometrysearcher_point | lokalt | Søgning på punkt |
| qgis | lokalt | QGIS/OWSSearcher |
| s4Index | s4index.yml | Spatial Suite (fx København, Stenungsund) |
| arcgis_* | arcgis.yml | ArcGIS-lag (fx Varde) |
| guide.guideSearcher | guide.yml | Hjælpesøgning |
| dmp.natur_features m.fl. | dmp.yml | DMP-konfliktanalyse |

### Tilpasning via detailhandlers

Du kan overstyre detailhandlers for en searcher uden at ændre standardkommune:

```yaml
dawa:
  _ref: $.standardkommune.dawa
  detailhandlers:
    - _ref: $.detailhandlers.omHusnummeret
    - _ref: $.hearinglist.ejere
    - _ref: $.standardkommune.detailhandlers.skraafoto
```

---

## detailhandlers

Definerer faner og indhold når brugeren klikker på et resultat. Bruges både direkte under `detailhandlers` og som referencer i searchers.

### Typiske detailhandlers

| Handler | Targets | Beskrivelse |
|---------|---------|-------------|
| omHusnummeret | adresse | Oplysninger om husnummer |
| omJordstykket | matrikelnumre | Oplysninger om jordstykke |
| omVej | vej | Oplysninger om vej |
| omEjendommen | ejendom | Oplysninger om ejendom |
| tilstoedendeEjendomme | vej | Tilstødende ejendomme |
| skraafoto | * | Skråfoto-link |
| sqPlaner, sqHusnumre, sqEjendomme, sqJordstykker | * | Planer, husnumre, ejendomme, jordstykker (spatiale faner) |

### Struktur for en detailhandler

```yaml
omHusnummeret:
  _type: Septima.Search.ComposedDetailsHandler
  _options:
    id: omhusnummer
    more: true
    targets: [{source: '*', typeId: 'adresse'}]
    buttonText: 'Om husnummeret'
  detailhandlers:
    - _type: Septima.Search.HusnummerInfoProvider
      _options:
        geosearcher:
          _ref: $.searchers.gsearch
        fields:
          - postadresse
          - antaladdresser
          - matrikelnr
```

- `targets` – hvilke resultattyper handleren gælder for
- `buttonText` – fanetekst
- `detailhandlers` – under-handlere (flere faner eller sektioner)

---

## parameters (valgfrit)

Du kan have `parameters` direkte i config.yml eller via import af params.yml:

```yaml
parameters:
  kommunekode: "101"
  seS4Index:
    host: https://...
    datasources: "*"
```

Reference: `_ref: $.parameters.xxx`

---



## Fejlsøgning

| Fejl | Mulig årsag |
|------|-------------|
| "doesn't exist" ved opstart | En fil i import.sections findes ikke |
| Manglende searcher | Forkert _ref eller searcher ikke importeret |
| Manglende fane | Detailhandler fjernet eller targets matcher ikke |
| YAML-fejl | Tjek indrykning, kolon og anførselstegn |

Genstart serveren efter ændringer. Se også [config-redigering-guide](config-redigering-guide.md).
