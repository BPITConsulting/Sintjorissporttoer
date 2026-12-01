# De Sint-Joris Sporttoer

Website van de fietstoertocht van de Sint-Jorisschool Menen (zondag 18 april 2027): family tour 12 km en cyclo 50, 70 en 100 km.

Gehost met GitHub Pages vanaf de branch `main` (map `/`): <https://sint-jorissporttoer.be>

Het domein staat bij GoDaddy: 4 A-records voor `@` naar de GitHub Pages-adressen (185.199.108-111.153) en een CNAME `www` naar `bpitconsulting.github.io`. Het bestand `CNAME` in deze repo koppelt het domein aan de site.

| Bestand / map | Wat |
|---|---|
| `index.html` | De volledige pagina (stijl, routekaart en script zitten erin) |
| `gpx/` | GPX-bestanden van de routes (download + routekaart) |
| `sponsors/` | Sponsorlogo's |
| `sint-jorisschool-logo.png` | Logo van de school (ook favicon) |
| `og-image.png` | Deelafbeelding (1200×630) voor Facebook, WhatsApp, LinkedIn |
| `robots.txt`, `sitemap.xml` | Voor zoekmachines |
| `google52d7d830d9411f84.html` | Verificatie voor Google Search Console; niet verwijderen |

## Aanpassen

Pas `index.html` aan, commit en push naar `main`. GitHub Pages zet de nieuwe versie binnen een minuut online.

Lokaal bekijken: open `index.html` in je browser.

## SEO

In de `<head>` van `index.html`: titel, beschrijving, canonical, Open Graph/Twitter-tags en gestructureerde data (`SportsEvent` in JSON-LD met datum, locatie, organisator en prijzen).

Bij een nieuwe editie: pas datum en editie aan in de tekst, de `<title>`, de beschrijvingen, de JSON-LD (`name`, `startDate`, prijzen), `og-image.png` en `lastmod` in `sitemap.xml`.
