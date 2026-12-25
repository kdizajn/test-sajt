<!-- kdizajn-seo commit=066e983c009aefc15ce6bb948544594208959fff -->
Provera pred objavu: 2026-12-24T22:14:45

# Zadatak: SEO popravke za test-sajt
Tip projekta: astro. Produkcioni domen: https://kdizajn.top

## Pravila
- Menjaj izvorne fajlove (src/, public/), nikad dist/.
- Ne izmišljaj podatke o firmi. Ako nešto fali, pitaj me.
- Zajedničke stvari reši u layout-u, ne na svakoj stranici posebno.
- Na kraju napiši šta si izmenio, a šta nisi.

## Problemi na nivou sajta
- [warning] favicon: Nedostaje favicon.
- [warning] 404: Nedostaje 404 stranica.
- [critical] robots.txt: Nedostaje robots.txt
- [critical] sitemap.xml: Nije pronađen sitemap fajl.

## Pojedinačni problemi po stranicama

### /
Izvor: src/pages/index.astro
Očekivani canonical i og:url: https://kdizajn.top/
- [critical] Nedostaje meta description
- [warning] Nedostaje canonical
- [warning] Nedostaje viewport meta tag
- [warning] Nedostaju Open Graph oznake: og:title, og:description, og:image, og:url

## Gotovo rešenje: sitemap i robots.txt
Sitemap (Astro 4.16.19): npm install @astrojs/sitemap@3.2.1; u astro.config dodaj site: 'https://kdizajn.top' i sitemap() u integrations. Ako sitemap već postoji, samo ga ispravi.
public/robots.txt treba da sadrži:
User-agent: *
Allow: /

Sitemap: https://kdizajn.top/sitemap-index.xml

## Pitaj me pre izmene
Nema JSON-LD podataka. Pitaj me za naziv firme, delatnost, adresu, telefon i radno vreme, pa dodaj odgovarajući tip (npr. LocalBusiness).

## Ručne provere (radi ih čovek, ne AI)
- [ ] HTTPS radi; www i non-www vode na jednu adresu (301)
- [ ] Stare adrese sajta preusmerene (301), ako menjaš postojeći sajt
- [ ] Search Console potvrđen i sitemap prijavljen
- [ ] Kontakt forma stvarno šalje poruku
- [ ] Sajt proveren na telefonu i u PageSpeed Insights
- [ ] GA4 beleži posete (i saglasnost za kolačiće, ako je potrebna)
