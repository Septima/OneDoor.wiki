# Sådan skifter du logo i OneDoor

Logoet vises i overskriften øverst i OneDoor-grænsefladen. Denne vejledning beskriver, hvordan du ændrer eller erstatter det.

---

## Filplacering

**Fil:** `config/organisations/<organisation>/configurations/<profil>/assets/title-content.html`


---

## Metode 1: Logo som billedfil (SVG, PNG)

Hvis du har dit logo som fil (fx kommunelogo.svg), gør sådan:

1. **Gem logo-filen** i config-mappen, fx:
   - `assets/mit-logo.svg`

2. **Rediger** `title-content.html` og brug en `<img>`-tag med korrekt URL (dette er et eksempel fra OneDoor demo. Url vil se anderledes ud i dit miljø):

```html
<img src="/api/onedoor/v1/organisations/septima/configurations/01-plus/assets/OneDoor-plus-logo-light.svg" class="logoimg" aria-hidden="true" alt="Mit logo"/>
<span class="logotext hidden">OneDoor – Min Organisation</span>



```



---

## Metode 2: Logo fra ekstern URL

Hvis logoet ligger på et andet website:

```html
<img src="https://min-organisation.dk/logo.svg" class="logoimg" aria-hidden="true" alt="Kommunelogo"/>
<span class="logotext hidden">OneDoor – Min Kommune</span>
```

**Bemærk:** Eksterne URLs kan give problemer med CORS eller nedetid.

---

## Klassen `logoimg`

Hold klassen `class="logoimg"` på logo-elementet – den bruges af OneDoor til styling og layout.

---

## Teksten under logoet (logotext)

`<span class="logotext hidden">...</span>` vises som skjult tekst, fx til søgemaskiner. Du kan ændre teksten til din kommunes navn eller produktbeskrivelse.

---

## Anbefalede logoformater

| Format | Anbefaling |
|--------|------------|
| **SVG** | Bedst – skalerbart, skarpt på alle skærmstørrelser |
| **PNG** | OK – brug høj opløsning (fx 2x) til retina-skærme |
| **JPG** | Ikke anbefalet – ofte for pixeleret til logo |

---

## Genstart

Ændringer vises ved opdatering i browseren (evt. hard refresh med Ctrl+F5). Servergenstart er ikke nødvendig.

---

## Ny profil

Hvis du opretter en ny konfiguration, kopier `assets`-mappen fra en eksisterende profil og rediger derefter `title-content.html` og evt. tilføj din logo-fil.
