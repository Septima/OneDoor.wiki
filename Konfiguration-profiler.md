# Profiler

Ved at opdele OneDoor i profiler kan man styrer hvilke data og funktioner der er tilgængelige på hver konfiguration, samt hvilke kilder der kan søges i.

Styringen af profilen foregår i den enkelte profil. Her kan du se hvordan man opretter og fjerne profiler.

---

## Mappestruktur

### organisations

Organisationer ligger i:

**Sti:** `config/organisations/`

Hver undermappe bliver én organisation og vises som overskrift i OneDoor-træet.

| Mappe | Effekt |
|-------|--------|
| `config/organisations/septima/` | Organisation "Septima" |
| `config/organisations/septima 2/` | Organisation "Septima 2" |

![Organisationsmapper](https://github.com/user-attachments/assets/33c01e07-448e-4eb2-9c89-f4742c1eb8d2)

Disse mapper giver tilsvarende overskrifter i brugergrænsefladen:

![Træ med organisationer](https://github.com/user-attachments/assets/9c6259aa-4f2d-4d30-851c-7603c54dad40)



---

### configurations

I hver organisation findes en mappe `configurations/`. Her ligger profilerne.

**Sti:** `config/organisations/<organisation>/configurations/`

| Eksempel | Beskrivelse |
|----------|-------------|
| `config/organisations/septima/configurations/01-plus/` | Profil "01-plus" |
| `config/organisations/septima/configurations/02-basis/` | Profil "02-basis" |
| `config/organisations/septima/configurations/03-search/` | Profil "01.search" |

![Configurations-mapper](https://github.com/user-attachments/assets/be3f2f28-6bda-43cc-9349-e8c3cdb8396b)

---

## Oprette ny profil

1. Opret mappe under `config/organisations/<org>/configurations/<profilnavn>/`
2. Tilføj `config.yml`, `config.json` eller `config.js` med søgere og import
3. Genstart serveren – profilen vises i træet under den valgte organisation

---

## Eksempel – fuld sti

For `https://onedoor.demo.septima.dk/` med organisationerne Septima og Septima 2:
