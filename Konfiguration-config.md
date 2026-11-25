# Konfiguration: config.yml

`config.yml` er hovedkonfigurationsfilen for hver profil under `config/organisations/<org>/configurations/<profil>/`. Den definerer metadata, importer, søgning (controller/searchers) og detaljehandlers (faner ved klik).

**Denne vejledning tager udgangspunkt i profilen 01-plus** (`config/organisations/septima/configurations/01-plus/`). Den indeholder en fuld opsætning med adresser, jordstykker, ejendomme, planer, høringsliste, hjælp, DMP-konfliktanalyse og QGIS. Andre profiler kan skæres ned eller udvides fra dette grundlag.

---

## Placering

| Kontekst | Placering |
|----------|-----------|
| 01-plus (eksempel) | `config/organisations/septima/configurations/01-plus/config.yml` |
| Andre profiler | `config/organisations/<org>/configurations/<profil>/config.yml` |
| OneDoor-frontend (auth, admin) | `config/onedoor/config.yml` – anden fil, se [config-config.json](config-config.json.md) |

**Tip:** Kopier mappen `01-plus` som udgangspunkt for en ny profil.

---

## Overordnet struktur (01-plus)

01-plus har fem hovedblokke i rækkefølge:

```yaml
metadata:          # linje 1–4
import:            # linje 5–31
controller:        # linje 31–61
searchers:         # linje 62–338
detailhandlers:    # linje 339–493
```

`metadata` vises i profilvælgeren. `import` henter params, standardkommune, tingbog, dmp m.fl. `controller.searchers` bestemmer hvilke søgere der kører. `searchers` tilpasser eller tilføjer søgere. `detailhandlers` definerer fanerne ved klik på et resultat.

---

## metadata

I 01-plus (linje 1–4):

```yaml
metadata:
  displayname: OneDoor Plus
  description: OneDoor plus demo
  homepage: http://septima.dk/search
```

| Felt | I 01-plus | Betyder |
|------|-----------|---------|
| `displayname` | OneDoor Plus | Navn i profilvælgeren |
| `description` | OneDoor plus demo | Kort beskrivelse |
| `homepage` | http://septima.dk/search | Link til hjælpeside |

---

## import.sections

I 01-plus (linje 5–31) importeres 7 aktive sektioner:

| Rækkefølge | name | dir | Fil i 01-plus |
|------------|------|-----|---------------|
| 1 | hearinglist | $.env.configDir | hearinglist.yml |
| 2 | guide | $.env.configDir | guide.yml |
| 3 | ejerservice | $.env.configDir | ejerservice.yml |
| 4 | params | $.env.configDir | params.yml |
| 5 | standardkommune | $.env.libDir/lib/standardkommune | lib/standardkommune/standardkommune.yml |
| 6 | tingbog | $.env.libDir/lib/standardkommune | lib/standardkommune/tingbog.yml |
| 7 | dmp | $.env.configDir | dmp.yml |

Tinglysning, s4index og arcgis er udkommenteret – aktiver ved at fjerne `#` og sikre at den tilsvarende fil findes.

### dir-værdier

| dir | Betyder | I 01-plus: |
|-----|---------|------------|
| `$.env.configDir` | Samme mappe som config.yml | 01-plus/hearinglist.yml, params.yml osv. |
| `$.env.libDir/lib/standardkommune` | Delt bibliotek | lib/standardkommune/tingbog.yml |

**OBS:** Hvis en angivet fil ikke findes, fejler serveren ved opstart. Sørg for at alle aktive imports har en tilsvarende .yml-fil i mappen.

---

## controller

I 01-plus (linje 31–61) står controller med:

```yaml
controller:
  _type: Septima.Search.Controller
  _options:
    blankBehavior: search
  searchers:
    - _ref: $.searchers.dawa
    - _ref: $.searchers.gsearch
    - _ref: $.searchers.qgis
    - _ref: $.searchers.plansystem
    # ... flere
    - _ref: $.guide.guideSearcher
```

`searchers` er den vigtigste liste – den bestemmer hvilke søgninger der kører. Rækkefølgen påvirker visning i resultatlisten.

### Sætte søgere til/fra

I 01-plus er s4Index og arcgis udkommenteret (linje 45–50). For at fjerne fx POI-søgning:

```yaml
  #- _ref: $.searchers.poi
```

Tilføj `#` foran linjen. For at tilføje en søger: fjern `#` og sørg for at den tilsvarende import findes (fx s4index skal importeres for `$.searchers.s4Index`).

---

## searchers

I 01-plus (linje 62 ff.) er de fleste søgere referencer til standardkommune, men nogle er lokalt defineret.

### Søgere i 01-plus

| Searcher | Kilde | I 01-plus |
|----------|-------|-----------|
| dawa | standardkommune | Linje 131: `_ref: $.standardkommune.dawa` + egne detailhandlers (ejere, beboere, cowiGadefoto m.fl.) |
| gsearch | standardkommune | Tilsvarende |
| qgis | lokalt | Linje 63–77: OWS-Searcher med Mergin-URL |
| plansystem | standardkommune | Tilsvarende |
| kommunaleproduktionsenhed | lokalt | Linje 79–127: DataSearcher med CVR-data fra params |
| poi, ejendomme, bbr, stednavne | standardkommune | Med tilpassede detailhandlers |
| tingbog.searcher | tingbog.yml | Linje 52 |
| geometrysearcher, geometrysearcher_point | lokalt | Linje 284–329 |
| dmp.natur_features m.fl. | dmp.yml | Linje 56–60 |
| guide.guideSearcher | guide.yml | Linje 61 |

### Tilpasning via detailhandlers

01-plus overstyrer fx DAWA med høringsliste og Cowi-gadefoto:

```yaml
dawa:
  _ref: $.standardkommune.dawa
  detailhandlers:
    - _ref: $.detailhandlers.omHusnummeret
    - _type: Septima.Search.VejInfoProvider
    - _ref: $.detailhandlers.tilstoedendeEjendomme
    - _ref: $.hearinglist.ejere
    - _ref: $.hearinglist.beboere
    - _ref: $.detailhandlers.cowiGadefoto
    - _ref: $.standardkommune.detailhandlers.skraafoto
    # ... flere
```

For at tilføje en fane: indsæt en ny `- _ref: $.xxx`-linje. For at fjerne: udkommentér eller slet linjen.

---

## detailhandlers

I 01-plus (linje 339–493) defineres detailhandlers der bruges fra searchers. De vises som faner når brugeren klikker på et søgeresultat.

### Detailhandlers i 01-plus

| Handler | targets | Bruges af |
|---------|---------|------------|
| omHusnummeret | adresse | dawa |
| omVej | vej | dawa |
| tilstoedendeEjendomme | vej | dawa |
| omJordstykket | matrikelnumre | gsearch |
| skraafoto | * | flere søgere |
| cowiGadefoto | – | dawa |
| filarkiv | – | omHusnummeret, omJordstykket |

### Eksempel fra 01-plus: omHusnummeret (linje 357–403)

```yaml
omHusnummeret:
  _type: Septima.Search.ComposedDetailsHandler
  _options:
    targets: [{source: '*', typeId: 'adresse'}]
    id: omhusnummer
    more: true
    buttonText: 'Om husnummeret'
  detailhandlers:
    - _ref: $.detailhandlers.filarkiv
    - _type: Septima.Search.HusnummerInfoProvider
      _options:
        geosearcher:
          _ref: $.searchers.gsearch
        fields:
          - postadresse
          - antaladdresser
          - matrikelnr
    - _ref: $.standardkommune.detailhandlers.bygningerForHusnummerJordstykke
    # ... flere
```

- `targets` – handleren vises kun for adresser (`typeId: 'adresse'`)
- `buttonText` – fanen hedder "Om husnummeret"
- `detailhandlers` – under-faner (filarkiv, HusnummerInfoProvider, bygninger osv.)

---

## parameters

I 01-plus kommer parametre fra `params.yml` (importeret som `name: params`). De refereres med `_ref: $.parameters.xxx`, fx:

- `$.parameters.kommunekode` – i params.yml
- `$.parameters.skraafoto.token`
- `$.parameters.kommunalePEnheder_url` – bruges af kommunaleproduktionsenhed-søgeren (linje 99)

---

## Arbejdsgang: Ny profil ud fra 01-plus

1. Kopier mappen `config/organisations/septima/configurations/01-plus/` til fx `min-kommune/`.
2. Rediger `config.yml`:
   - `metadata.displayname` og `description`
   - Fjern imports du ikke skal bruge (fx hearinglist, guide, dmp)
   - Udkommentér tilsvarende searchers i `controller.searchers`
3. Opdater `params.yml` med kommunekode og credentials (se [params.yml](config-params-yml.md)).
4. Genstart serveren og test.

## Andre profiler (sammenligning med 01-plus)

| Profil | Forskelle fra 01-plus |
|--------|----------------------|
| 02-basis | Mangler qgis, hearinglist.ejere/beboere i nogle searchers |
| 03-search | Bruger `search.yml` med egne detailhandlers |


---

## Fejlsøgning

| Fejl | Mulig årsag |
|------|-------------|
| "doesn't exist" ved opstart | En fil i import.sections findes ikke |
| Manglende searcher | Forkert _ref eller searcher ikke importeret |
| Manglende fane | Detailhandler fjernet eller targets matcher ikke |
| YAML-fejl | Tjek indrykning, kolon og anførselstegn |

Genstart serveren efter ændringer. For generelle YAML-redigeringsregler, se [Vejledning: Redigering af YAML](config-redigering-guide.md).
