# Opret en ny Profil

Kort, trin-for-trin guide til at oprette en ny profil under `config/organisations/<org>/configurations/`.

---

## Trin 1: Kopier en eksisterende konfiguration fra mappen configurations

Kopier en eksisterende mappe som udgangspunkt for den nye profil:

```
config/organisations/septima `(kan hedde noget andet)`/configurations/kopi af eksisterende mappe/
    → config/organisations/septima/configurations/min-nye-profil/
```
Eller brug en af [Eksemple på configurationerne i dette Github repo](github.com/Septima/OneDoor/tree/main/configuration%20examples)

---

## Trin 2: Rediger metadata

Åbn `config/min-profil/config.yml` og ændr øverst:

```yaml
metadata:
  displayname: Min nye Profil
  description: Beskrivelse af profilen
  homepage: https://...
```

---

## Trin 3: Sæt kommunekode og credentials (valgfrit)

Åbn `params.yml` og opdater:

- `kommunekode` – fx `"740"` for Silkeborg eller `"*"` for alle
- `datafordeler.username` og `password` – credentials til Datafordeleren
- `skraafoto.token` – hvis du bruger skråfoto

Se [params.yml](config-params-yml.md) for alle felter.

---

## Trin 4: Tilpas søgeresourcer (valgfrit)

I `config.yml` under `controller.searchers` – udkommentér søgere du ikke skal bruge:

```yaml
  searchers:
    - _ref: $.searchers.dawa
    - _ref: $.searchers.gsearch
  #- _ref: $.searchers.poi
  #- _ref: $.searchers.ejendomme
```

Fjern også de tilsvarende imports øverst, hvis du fjerner hearinglist, guide, dmp osv.

Se [søgeresourcer](config-søgeresourcer.md).

---

## Trin 5: Tilpas forsidetekst (valgfrit)

Rediger `assets/index-content.html` med din egen tekst.

Se [forsidetekst](config-forside-tekst.md).

---

## Trin 6: Registrer profilen

Sørg for at profilen findes under en organisation der er konfigureret. Tjek `config/config.json` og organisering i `config/organisations/`.

---

## Trin 7: Genstart og test

1. Genstart serveren
2. Åbn OneDoor og vælg den nye profil
3. Test søgning og faner

---

## Oversigt over filer i en konfiguration

| Fil | Formål |
|-----|--------|
| config.yml | Hovedkonfiguration – metadata, imports, søgere, faner |
| params.yml | Credentials, kommunekode, tokens |
| style.yml | Kortlag og symboler |
| assets/index-content.html | Forsidetekst |
| hearinglist.yml, guide.yml, dmp.yml | Valgfrie moduler |

---

## Fejlsøgning

| Fejl | Mulig årsag |
|------|-------------|
| Profilen vises ikke | Tjek at mappen hedder korrekt og ligger under en organisation |
| "doesn't exist" ved opstart | En fil i import.sections findes ikke – fjern eller opret den |
| Søgning virker ikke | Tjek kommunekode og datafordeler-credentials i params.yml |

Se [config-redigering-guide](config-redigering-guide.md) for flere tips.
