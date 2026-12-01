# Sint-Joris Sporttoer – instructies voor Claude

Statische website (GitHub Pages) van de fietstoertocht van de Sint-Jorisschool Menen.
Lees eerst `README.md`: daar staan de bestanden, de hosting en de SEO-afspraken.

## Belangrijk

- **Een push naar `main` staat binnen een minuut live** op https://sint-jorissporttoer.be.
  Werk daarom op een aparte branch en maak een pull request. Push nooit rechtstreeks naar `main`, tenzij ik dat expliciet vraag.
- Verwijder of hernoem nooit `CNAME`, `.nojekyll` of `google52d7d830d9411f84.html`.
- Geen build-stap en geen dependencies: alles (HTML, CSS, JS) zit in `index.html`.

## Werkwijze

- Teksten zijn in het Nederlands (Vlaams).
- Bij een wijziging aan datum, editie of prijzen: pas ook de `<title>`, de meta-beschrijvingen, de Open Graph-tags, de JSON-LD (`SportsEvent`) en `lastmod` in `sitemap.xml` aan.
- Controleer na een wijziging dat `index.html` nog geldige HTML is en dat de GPX-links naar bestaande bestanden in `gpx/` wijzen.
- Commitberichten: kort en in het Nederlands, zoals de bestaande historiek.
