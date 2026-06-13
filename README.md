# Gallardo's House & Carpet Cleaning Service

Landing page for **Gallardo's House & Carpet Cleaning Service**, a family business in San Diego, CA since 2010.

**Live site:** https://enriquetoscanoh94.github.io/gallardos-cleaning/

## Business

- **Phone:** (619) 315-8991
- **Email:** Gallardoscleaning555@gmail.com
- **Facebook:** https://www.facebook.com/carpetandjanitorialservices
- **Area:** San Diego County, CA

## Stack

Pure static site. No build step, no dependencies.

- HTML5 + CSS3 + Vanilla JavaScript (single file)
- Hosted on GitHub Pages
- Google Fonts: Playfair Display, Poppins
- SEO: Open Graph, Twitter Card, Schema.org `HouseCleaningService` JSON-LD

## Structure

```
.
├── index.html                  Main landing page
├── logo.png                    Brand logo (favicon + hero + footer)
├── robots.txt                  Search engine crawlers config
├── sitemap.xml                 Site map for Google
├── README.md                   This file
└── assets/
    └── images/                 All site images (descriptive names)
        ├── hero-*.jpg
        ├── house-*.jpg
        ├── office-*.jpg
        ├── carpet-*.jpg
        └── sofa-*.jpg
```

## How to edit common things

| Want to change... | Edit this |
|---|---|
| Phone number | Search `619` in `index.html` (4 places: topbar, CTA, contact, schema) |
| Email | Search `Gallardoscleaning555` (2 places) |
| Business hours | `openingHoursSpecification` in the JSON-LD block |
| A service item | `.services-card ul` in HTML + `hasOfferCatalog` in JSON-LD |
| Colors | `:root` CSS variables at the top of the `<style>` block |
| Add a photo | Drop it in `assets/images/` and add a `<button class="slide">` block to the right carousel |

## Local preview

Just open `index.html` in any browser. Or:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Any push to `main` is auto-published by GitHub Pages.

## License

© Gallardo's House & Carpet Cleaning Service. All rights reserved.
