# Definere søgeresourcer i en profil

Vejledning til at konfigurere hvilke ressourcer (adresser, ejendomme, planer osv.) brugeren kan søge i for en given profil.

---

## Hvor styrer man det?

**Fil:** `config/organisations/<org>/configurations/<profil>/config.yml`  
**Sektion:** `controller.searchers`

Listen under `controller.searchers` bestemmer hvilke søgekilder der kører, når brugeren skriver i søgefeltet. Hver linje peger på en søger med `_ref: $.searchers.xxx` eller `_ref: $.tingbog.searcher` osv.

---

## Tilføje en søgeresource

1. **Tjek import** – Søgeren skal være tilgængelig. Se i `import.sections` øverst i config.yml. Fx kræver POI-søgning at `standardkommune` importeres (det gør de fleste). S4 Index kræver `name: s4index`. ArcGIS kræver `name: arcgis`.

2. **Tilføj til listen** – Indsæt en ny linje i `controller.searchers`:

```yaml
  searchers:
    - _ref: $.searchers.dawa
    - _ref: $.searchers.gsearch
    - _ref: $.searchers.poi          # ny søger tilføjet
```

3. **Genstart serveren** – Ændringer træder først i kraft ved genstart.

---

## Fjerne en søgeresource

Udkommentér linjen med `#`:

```yaml
  searchers:
    - _ref: $.searchers.dawa
    - _ref: $.searchers.gsearch
  #- _ref: $.searchers.poi           # POI-søgning deaktiveret
```

---

## Tilgængelige søgeresourcer

| Søger | Ressource | Import påkrævet |
|-------|-----------|-----------------|
| `$.searchers.dawa` | Adresser, veje (DAWA) | standardkommune |
| `$.searchers.gsearch` | Jordstykker (matrikel) | standardkommune |
| `$.searchers.ejendomme` | Ejendomme | standardkommune |
| `$.searchers.plansystem` | Planer | standardkommune |
| `$.searchers.cvr` | Virksomheder (CVR) | standardkommune |
| `$.searchers.poi` | Steder, institutioner (POI) | standardkommune |
| `$.searchers.bbr` | Bygninger (BBR) | standardkommune |
| `$.searchers.stednavne` | Stednavne | standardkommune |
| `$.searchers.skoledistrikter` | Skoledistrikter | standardkommune |
| `$.searchers.kommunaleproduktionsenhed` | Kommunale produktionsenheder | params (med kommunalePEnheder_url) |
| `$.searchers.qgis` | QGIS-lag (defineret lokalt) | – |
| `$.tingbog.searcher` | Tingbog/tinglysning | tingbog |
| `$.searchers.s4Index` | Spatial Suite (s4 Index) | s4index |
| `$.searchers.arcgis_*` | ArcGIS-lag | arcgis |
| `$.guide.guideSearcher` | Hjælpetekster | guide |

---

## Rækkefølge

Rækkefølgen i listen påvirker visningen i søgeresultatlisten. Flyt linjer op eller ned for at ændre prioriteringen.

---

## Eksempel: Minimal profil

For en simpel profil med kun adresser og søgning i gsearch:

```yaml
  searchers:
    - _ref: $.searchers.dawa
    - _ref: $.searchers.gsearch
```

Sørg for at `standardkommune` og `params` stadig importeres i `import.sections`.

---

## Fejlsøgning

| Problem | Tjek |
|---------|------|
| Søgeren vises ikke | Er linjen udkommenteret? Er _ref korrekt? |
| Fejl ved opstart | Er den tilsvarende import tilføjet, og findes den angivne fil? |
| Søgeren kører ikke | Genstart serveren efter ændringer |

Se [config-config.yml](Konfiguration-config) og [config-redigering-guide](config-redigering-guide.md) for mere information.
