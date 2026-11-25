# Opsætning af GSearch-ressourcer

Vejledning til at konfigurere hvilke geografiske inddelinger (jordstykker, kommuner, sogne osv.) GSearch-søgeren skal bruge i en profil.

---

## Hvor konfigureres det?

**Fil:** `params.yml`  
**Sti:** `config/organisations/<org>/configurations/<profil>/params.yml`

**Sektion:** `gsearch.targets`

---

## Sådan tilføjer du ressourcer

Rediger `params.yml` og udvid listen under `gsearch.targets`. Kun de linjer uden `#` er aktive.

**Eksempel – kun jordstykker (standard):**

```yaml
gsearch:
  targets:
    - matrikelnumre
```

**Eksempel – jordstykker + kommuner + sogne:**

```yaml
gsearch:
  targets:
    - matrikelnumre
    - kommuner
    - sogne
```

---

## Tilgængelige ressourcer

| Værdi | Beskrivelse |
|-------|-------------|
| `matrikelnumre` | Jordstykker (matrikulære numre) |
| `kommuner` | Kommuner |
| `sogne` | Sogne |
| `opstillingskredse` | Opstillingskredse |
| `politikredse` | Politikredse |
| `postdistrikter` | Postdistrikter |
| `regioner` | Regioner |
| `retskredse` | Retskredse |
| `matrikelnumre_udgaaet` | Udgåede jordstykker |

---

## Sådan fjerner du en ressource

Udkommentér linjen med `#`:

```yaml
gsearch:
  targets:
    #- kommuner
    - matrikelnumre
```

---

## Forudsætninger

- **params.yml** skal importeres i config.yml (`import.sections` med `name: params`)
- **standardkommune** skal importeres (gsearch er defineret der)
- **gsearch** skal stå i `controller.searchers` i config.yml

---

## Kommunekode

GSearch bruger `kommunekode` fra params.yml til at begrænse søgningen geografisk. Sæt fx:

```yaml
kommunekode: "101"           # Kun København
kommunekode: "101 157"       # København og Gentofte
kommunekode: "*"             # Alle kommuner
```

---

## Genstart

Genstart serveren efter ændringer i params.yml.

---

## Fejlsøgning

| Problem | Tjek |
|--------|------|
| GSearch returnerer ingen resultater | Er targets korrekt stavet? Er kommunekode sat? |
| Forkert ressourcer søges | Tjek at kun de ønskede targets er aktive (uden #) |

Se også [params.yml](config-params-yml.md) og [søgeresourcer](config-søgeresourcer.md).
