# coenvermeer.nl

Persoonlijke site van Coen Vermeer, developer & UX designer uit Castricum.
Live op [coenvermeer.nl](https://coenvermeer.nl).

Eén statische pagina (`index.html`) met alles inline: geen build-stap, geen
externe fonts of scripts. Met licht/donker-schakelaar en een easter egg
achter het CV-logo (tik 5 keer, of probeer de Konami-code).

## Nederlands en Engels

Beide talen staan in `index.html`, als paren `<span lang="nl">…</span><span lang="en">…</span>`;
CSS toont alleen de taal van `<html lang>`. Staat Nederlands in de taallijst van de
browser, dan opent de site in het Nederlands, anders in het Engels. De knop naast de
licht/donker-schakelaar wisselt en onthoudt de keuze (`cv-lang` in localStorage).

Bij een nieuw project hoort dus ook een Engelse tekst, en een van deze drie:

- Engelse versie op een eigen adres: `data-en="https://…"` op de link.
- Project op coenvermeer.nl dat zelf van taal wisselt: `data-lang-key="…"` met de
  localStorage-sleutel waarin dat project zijn taal bewaart (`nl` of `en`).
- Alleen Nederlands: `<span class="tag" lang="en">Dutch</span>` achter het label.

## Deployen

De site draait op de Lukraak-server (Apache, HTTPS via Let's Encrypt). De
map `/var/www/coenvermeer.nl/www` is van `beheer`, dus er is geen sudo nodig:

```bash
COPYFILE_DISABLE=1 tar -czf - index.html favicon.ico favicon.svg apple-touch-icon.png \
  | ssh beheer@134.209.201.232 'tar -xzf - -C /var/www/coenvermeer.nl/www'
```

`robots.txt` en `sitemap.xml` in de webroot zijn met de hand gezet (niet in deze
repo). Komt er een project bij op coenvermeer.nl, voeg het dan toe aan de sitemap.

De submappen op de server (`cbs/`, `destroy-therapy/`, `do-nothing-island/`,
`movienight/`, `film-atlas/` enzovoort) horen bij andere projecten, worden door
hun eigen deploy neergezet en staan niet in deze repo. Overschrijf bij een deploy
van deze site dus alleen `index.html` (en eventueel de favicons).
