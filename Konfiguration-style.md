# Konfiguration: style.yml

`style.yml` styrer kortvisning, lag, symboler og kontroller i OneDoor. Filen læses **ikke** via `config.yml` import, men hentes separat af frontend via API (`/api/onedoor/v1/organisations/.../configurations/.../style`).

**Denne vejledning tager udgangspunkt i 01-plus** (`config/organisations/septima/configurations/01-plus/style.yml`).

---

## Placering og kaskade

| Niveau | Placering |
|--------|-----------|
| Base | `config/onedoor/style.yml` |
| Organisation | `config/organisations/<org>/style.yml` |
| Profil (01-plus) | `config/organisations/septima/configurations/01-plus/style.yml` |

Stylet kaskaderes: base → organisation → configuration. Senere nivauer **udvider eller overstyrer** tidligere.

---

## Overordnet struktur (01-plus)

01-plus style.yml har tre hovedsektioner:

```yaml
maps:           # Kortdefinitioner med lag og kontroller
  - name: defaultmap
  - name: base

mapConfigs:     # Hvilke kortvisninger der tilbydes + OWS/QGIS

details:        # Om hver detaljefane vises på kortet
```

`types` (symboler for resultattyper) findes typisk i base-stilen (`config/onedoor/style.yml`). Configurationer kan tilføje eller overstyre types.

---

## maps

Definerer kort med lag, view og kontroller. I 01-plus findes `defaultmap` og `base`.

### maps[].config.map

| Felt | Beskrivelse |
|------|-------------|
| `view.zoomLevel`, `x`, `y` | Startudsnit |
| `maxZoomLevel`, `minZoomLevel` | Zoomgrænser |
| `layer` | Liste over kortlag |

### Lagtyper

| Type | Eksempel | Beskrivelse |
|------|----------|-------------|
| `namedlayer` | `#septima_poi`, `#dk_luftfoto` | Septima/Kortforsyningen-named layers |
| `type: WMS` | matrikelskel, adresse | WMS-tjenester |
| `features: true` | poi-bus, sfe | Vektordata (WFS, API, PostgREST) |

### Lag med features (vektordata)

Typisk struktur:

```yaml
- id: poi-bus
  name: Busstoppested
  namedlayer: "#septima_poi"
  relation: "vt"
  visible: true
  features: true
  params:
    token: ...
    undertype: bus
    bbox: "<%= bbox[0] %>,<%= bbox[1] %>,<%= bbox[2] %>,<%= bbox[3] %>"
  features_style:
    - svg: '<svg ...>'
      imgSize: "[28,28]"
      fillcolor: rgba(90,126,158,1)
      scale: 0.6
      yOffset: 14
```

- `features_host` / `params` – datakilde (WFS-URL, PostgREST, osv.)
- `features_style` – hvordan punkter/ geometrier tegnes (symbol, svg, farver, tekst)
- `<%= bbox[0] %>` osv. – EJS-skabeloner, udfyldes dynamisk

### features_style – typiske felter

| Felt | Eksempel | Betyder |
|------|----------|---------|
| `symbol` | circle, square | Grundform |
| `radius` | 9, 14 | Størrelse |
| `fillcolor` | rgba(90,126,158,1) | Fyldfarve |
| `strokecolor`, `strokewidth` | kant |
| `svg` | inline SVG | Ikon |
| `imgSize` | "[28,28]" | SVG-størrelse |
| `text` | `<%= navn %>` | Etiket fra data |
| `textFont`, `textFillcolor` | tekststil |
| `namedstyle` | "#004" | Reference til named style |

### maps[].config.controls

Kontroller på kortet. I 01-plus bl.a.:

| Kontrol | Beskrivelse |
|---------|-------------|
| `layerswitchDMP` | Lagvælger med DMP-lag |
| `print` | Udskriv kort |
| `measure` | Mål afstand/areal |
| `locate` | Find placering (fx via husnummerid i URL) |
| `overviewmap` | Oversigtskort |
| `routing` | Ruteberegning |
| `drawadvanced` | Tegn geometri (husnumre, ejendom, planer m.fl.) |
| `fullextent` | Zoom til fuld udstrækning |
| `fullscreen` | Fuldskærm |
| `profile` | Højdeprofil |
| `conflict` | Isokroner/køretid |

---

## mapConfigs

Vælger hvilke kortvisninger der tilbydes brugeren og kan tilføje lag fra OWS (fx QGIS).

I 01-plus:

```yaml
mapConfigs:
  - name: base
    title: PLUS
    layers_from_ows_servers:
      - url: https://mergin-qgis.k8s-test-127.septima.dk/ows?...
        preview: https://...
    keepZoom: false
    wktsearch:
      disable: false
      enable_draw_tool: false
    morebutton:
      text: Se mere om udpeget punkt
      skraafoto:
        disable: false
      cowigadefoto:
        disable: false
        username: 
        projectname: 
        projectid: ...
```

- `name` – matcher `maps[].name`
- `layers_from_ows_servers` – QGIS/OWS-lag hentes dynamisk fra URL og tilføjes til kortet
- `morebutton` – konfiguration for "Se mere"-knap, skraafoto, Cowi-gadefoto

---

## types

Definerer symboler og farver for konkrete resultattyper (`source` + `type`). Bruges når søgeresultat vises på kortet.

Strukturen findes primært i `config/onedoor/style.yml`. I configurations kan du tilføje eller overstyre:

```yaml
types:
  - source: Dawa
    type: adresse
    style:
      strokecolor: 'rgba(0,70,132,1)'
      fillcolor: 'rgba(0,134,170,0.25)'
      svg: '<svg ...>'
  - source: Kortforsyningen
    type: matrikelnumre
    style:
      strokecolor: 'rgba(255,85,81,1)'
      fillcolor: 'rgba(255,85,81,0.15)'
      svg: '<svg ...>'
  - source: plansystem
    type: vedtagetlokalplan
    layer:
      namedlayer: "urn:dmp:ds:lokalplaner-vedtaget"
    style:
      strokecolor: rgba(245,85,0,1)
      fillcolor: rgba(245,85,0,0.15)
      svg: '<svg ...>'
```

- `layer` – hvis typen har eget lag (fx planer fra DMP)
- `style` – farver og ikon til popup/valgt tilstand

---

## details

Styrer om hver detaljefane (fra config.yml) viser sine resultater på kortet.

```yaml
details:
  - id: ejere
    visibleInMap: false
  - id: ejendomme_close
    visibleInMap: true
  - id: jordstykker
    visibleInMap: false
  - id: bygninger
    visibleInMap: true
```

`id` matcher detailhandler-`id` i config.yml. `visibleInMap: true` gør at faneens geometrier tegnes på kortet.

---

## EJS-skabeloner

I style.yml bruges EJS (`<%= ... %>`) til dynamiske værdier:

| Skabelon | Betyder |
|----------|---------|
| `<%= bbox[0] %>`, `bbox[1]`, `bbox[2]`, `bbox[3] %>` | Aktuelle kortgrænser |
| `<%= navn %>` | Felt fra feature (fx POI-navn) |
| `<%= id %>` | Feature-id |
| `husnummerid` | Fra URL-param (locate) |

---

## X-prefix

Som i andre YAML-filer bruges `X` foran nøgler til at deaktivere uden at slette:

```yaml
Xstrokecolor: rgba(0, 0, 0, 0)
Xfillcolor: rgba(0, 0, 0, 0)
```

---

## Arbejdsgang: Tilpas style i 01-plus

1. **Ændre farve/symbol for en type**  
   Tilføj eller opdater under `types` med matchende `source` og `type`.

2. **Skjule/vise detaljer på kortet**  
   Rediger `details` og sæt `visibleInMap: true/false`.

3. **Tilføje WMS-lag**  
   Tilføj et nyt lag under `maps[].config.map.layer` med `type: WMS`, `host`, `layername`.

4. **Ændre standard-view**  
   Rediger `view.zoomLevel`, `x`, `y` for det relevante map.

5. **Deaktivere en kontrol**  
   Sæt `disable: true` på kontrolobjektet (fx `measure`, `routing`).

Genstart ikke nødvendigt – style hentes ved hver forespørgsel. Opdater siden i browseren (evt. hard refresh).

---

## Fejlsøgning

| Symptom | Mulig årsag |
|---------|-------------|
| Kort vises ikke | Tjek at style.yml er valid YAML |
| Lag mangler | `layers_from_ows_servers` URL utilgængelig, eller OWS returnerer ingen lag |
| Forkerte symboler | `source`/`type` i types matcher ikke søgeresultat |
| Geometrier vises ikke | `visibleInMap: true` for den relevante detailhandler |
| WMS-lag tomt | Tjek `host`, `layername`, credentials |

Se også [Vejledning: Redigering af YAML](config-redigering-guide.md).
