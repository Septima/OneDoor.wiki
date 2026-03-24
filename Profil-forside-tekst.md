# Ændre teksten på forsiden

Kort vejledning til at ændre forsideteksten for en configuration.

---

## Filplacering

**Fil:** `config/organisations/<org>/configurations/<profil>/assets/index-content.html`

**Eksempel (01-plus):** `config/organisations/septima/configurations/01-plus/assets/index-content.html`

---

## Redigering

Åbn filen og rediger HTML-teksten. Strukturen kan fx være:

```html
<h3>Din overskrift</h3>
<h4>Underskrift</h4>
<p class="subheader">Din tekst her. Du kan indsætte links i dette format <a href="https://...">links</a>.</p>
```

---

## Ny profil

Kopier mappen `01-plus` som udgangspunkt, og rediger derefter `assets/index-content.html` i den nye mappe.

---

## Genstart

Ikke nødvendig – ændringer vises ved opdatering i browseren (evt. hard refresh med Ctrl+F5).
