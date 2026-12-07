# Website Driftwood Folk Revival

## Wat zit erin

- `index.html` – de website (ontwerp B, "Kampvuur").
- `content/site.json` – alle teksten, foto's, links, lettertypes, kleur en logo. Dit bestand wijzig je via Pages CMS.
- `uploads/` – hier komen de foto's die je via Pages CMS uploadt.
- `.pages.yml` – vertelt Pages CMS welke velden je kunt bewerken.

De agenda komt automatisch uit **Bandsintown**.

---

## Eenmalig instellen (ongeveer een half uur)

### 1. Bandsintown
1. Maak een gratis account aan op Bandsintown for Artists en claim of maak jullie artiestenpagina.
2. Zet jullie optredens erin (dat kan ook met de app op je telefoon).
3. Controleer dat de artiestnaam precies "Driftwood Folk Revival" is. Is dat anders, pas het dan later in Pages CMS aan bij "Artiestnaam op Bandsintown".

### 2. GitHub (hier staat de website)
1. Maak een gratis account aan op github.com.
2. Maak een nieuwe repository, bijvoorbeeld `driftwood-website`.
3. Kies "uploading an existing file" en sleep alle bestanden en mappen uit deze map erin, ook `.pages.yml`.
   (Je ziet `.pages.yml` niet? Zet dan in je bestandsverkenner "verborgen bestanden tonen" aan.)
4. Klik op "Commit changes".

### 3. Cloudflare Pages (de gratis hosting)
1. Maak een gratis account aan op cloudflare.com.
2. Ga naar Workers & Pages → Create → Pages → "Connect to Git" en kies je repository.
3. Kies bij framework "None", laat het build-commando leeg en de output directory leeg (of `/`). Klik op Deploy.
4. Je site staat nu op een adres dat eindigt op `.pages.dev`.

### 4. Jullie eigen domein koppelen
1. Ga in Cloudflare Pages naar je project → Custom domains → "Set up a custom domain".
2. Voor het hoofddomein (zonder www) vraagt Cloudflare je om de nameservers bij je domeinregistrar
   aan te passen. Volg de stappen op het scherm. Het kan een paar uur duren voordat het werkt.
3. Let op: heb je al e-mail op je domein? Neem dan de MX-records over naar Cloudflare (Cloudflare doet
   meestal een voorstel). Zo blijft je e-mail werken.

### 5. Pages CMS (inloggen om de site aan te passen)
1. Ga naar app.pagescms.org en log in met je GitHub-account.
2. Kies de repository `driftwood-website`.
3. Nodig andere bandleden uit via hun e-mailadres. Zij hebben geen GitHub nodig.

---

## Daarna: de site aanpassen

- **Agenda:** in de Bandsintown-app of op de website van Bandsintown. Het verschijnt vanzelf op de site.
- **Al het andere:** log in op app.pagescms.org → "Website-inhoud" → aanpassen → Save.
  Na een minuut of twee staat het live.
