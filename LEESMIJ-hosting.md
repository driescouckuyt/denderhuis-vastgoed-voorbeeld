# De voorbeeldsite op Render zetten

_Fictief voorbeeld voor de opleiding 'Je kantoor in de AI-cockpit' (ImmoParse). Personen, adressen en gegevens zijn verzonnen._

De site is statisch: alleen HTML, CSS en SVG. Er is geen build-stap. Render publiceert de bestanden zoals ze in deze map staan.

## Wat je nodig hebt

- Een account op render.com.
- Een Git-repository (GitHub, GitLab of Bitbucket) met de inhoud van deze map `website\`.

## Stappen met de Blueprint (render.yaml)

1. **Repository vullen.** Zet de inhoud van `website\` in de root van een nieuwe repository: `index.html`, de andere pagina's, `assets\`, `robots.txt` en `render.yaml`. Commit en push.
2. **Blueprint aanmaken.** Kies in het Render Dashboard **New > Blueprint** en koppel de repository.
3. **Naam en branch.** Geef de Blueprint een naam, kies de branch (meestal `main`). Laat het pad naar het bestand op `render.yaml` staan.
4. **Nakijken en starten.** Render toont de service `denderhuis-vastgoed` van het type static site. Klik op **Deploy Blueprint**.
5. **Testen.** Na een minuut staat de site op `https://denderhuis-vastgoed.onrender.com` (of een variant met een achtervoegsel als de naam bezet is). Open een paar pagina's en kijk of de afbeeldingen laden.

## Staat de site in een submap van de repository?

Voeg dan in `render.yaml` onder `name` de regel `rootDir: pad/naar/website` toe, en zet `render.yaml` in de root van de repository. Kies je in stap 3 een ander pad voor het bestand, vul het dan in bij **Blueprint Path**.

## Zonder Blueprint

Kies **New > Static Site**, koppel de repository en vul in:

| Veld | Waarde |
|---|---|
| Build Command | leeg laten, of `echo "Geen build nodig"` |
| Publish Directory | `.` (of de submap met de site) |

## Goed om te weten

- **Vindbaarheid.** Elke pagina heeft `<meta name="robots" content="noindex, nofollow">` en `render.yaml` zet dezelfde instructie als header (`X-Robots-Tag`). `robots.txt` laat alles toe, zodat ChatGPT en Claude de site kunnen ophalen. Er is geen sitemap.
- **Links.** Alle links zijn relatief. De site werkt dus ook op een eigen domein of in een submap.
- **Formulier.** Het formulier op `waardebepaling.html` verstuurt niets. De knop toont alleen een melding.
- **Aanpassen.** De pagina's en illustraties worden gemaakt met `build.py` in `01_Voorbeeldkantoor\_bron\website\`. Pas de tekst daar aan en draai `python build.py`. De stijl staat in `assets\style.css`.
- **Documentatie van Render** (nagekeken op 28 november 2026): render.com/docs/blueprint-spec en render.com/docs/static-sites.
