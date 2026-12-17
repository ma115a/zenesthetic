# Zen — studio website

Website for **Zen**, a beauty and aesthetics studio run by one specialist with 10+ years of experience, offering face and body treatments with advanced devices.

The site has three jobs: build trust, show the treatments and technology, and turn a visitor into an enquiry (contact form or Instagram) or a product order. There is no online booking, cart or payment.

- **Language:** Serbian, Latin script, ijekavian. There is no English version.
- **Currency:** KM, written `45,00 KM`.
- **Stack:** [Astro 5](https://astro.build), static output, no server. It runs on ordinary shared hosting.

> **Status: pre-launch.** All body copy, names, prices, contact details and photos are placeholders. See [Before launch](#before-launch).

## Getting started

Requires Node 18.20.8, 20.3+ or 22+ (Astro 5's minimum).

```sh
npm install
npm run dev       # dev server at http://localhost:4321
npm run build     # static build into dist/
npm run preview   # serve the built dist/ locally
```

## Pages

| Route | Page |
| --- | --- |
| `/` | Početna (home) |
| `/tretmani` | Treatment menu, split into Lice / Tijelo |
| `/tretmani/[slug]` | One page per treatment |
| `/galerija` | Gallery and before/after results |
| `/proizvodi` | Product catalogue |
| `/proizvodi/[slug]` | One page per product |
| `/narudzba` | Order form. `?proizvod=<slug>` preselects a product |
| `/o-meni` | About the specialist, devices, certificates |
| `/kontakt` | Contact details and enquiry form |
| `/privatnost` | Privacy policy |
| `/404` | Not found |

## Project structure

```
src/
  data/site.ts     All content: studio info, nav, treatments, products, gallery,
                   before/after pairs, testimonials, FAQ, devices, certificates
  pages/           One file per route; [slug].astro pages are generated from site.ts
  layouts/Base.astro  HTML shell, meta, header/footer, scroll-reveal script
  components/      Header, Footer, TreatmentMenu, ProductCard, BeforeAfter,
                   Certificates, Testimonials, EnquiryBand, OrderSteps, VisitSteps, ...
  scripts/forms.ts Client-side validation for every form[data-validate]
  styles/
    tokens.css     Design tokens (generated from the design system's tokens.json)
    zen.css        Design-system component classes (zn-btn, zn-heading, zn-card, ...)
    global.css     Fonts, base styles, layout helpers
public/            Favicons, web manifest, logo
```

### Editing content

Treatments, products, gallery items and the rest all live in `src/data/site.ts`. The pages read from it, so adding a treatment or product only takes a new entry in the matching array. Its page is generated at build time from the `slug`.

Photos are Unsplash IDs passed through the `unsplash(id, width, height?)` helper. Once the client's own photos arrive, put them in `public/` and swap the `unsplash()` calls for local paths.

Keeping content in one structured file means a Git-based CMS (Decap or Pages CMS) can be added later without a rewrite.

## Design system

The visual direction is fixed: light and airy, clinical-clean, white and pale-sage grounds, bold uppercase Manrope headings with one Bodoni Moda italic accent word, square corners everywhere.

- Brand colour: sage `#AED7A4`, chosen by the client.
- Tokens: `src/styles/tokens.css`. Don't hard-code colours or spacing; use the variables.
- The full spec is in `../DESIGN.md` and the design-system package in `../design-system/`. Product context and constraints are in `../PRODUCT.md`.

Accessibility rules: WCAG 2 AA contrast, a visible focus ring on every control, errors stated in words and not by colour alone, and all motion off under `prefers-reduced-motion`. Animations stay subtle, and the reveal-on-scroll effect only applies to content below the fold.



## Before launch

Everything below is still a placeholder:

- [ ] Studio details in `studio` (`site.ts`): owner name, phone, email, address, city, hours, Instagram link and handle
- [ ] Real treatments: names, durations, session counts, intervals, devices, descriptions
- [ ] Real products and prices
- [ ] Real photos to replace the Unsplash stand-ins (catalogued in `../placeholders/index.html`)
- [ ] Before/after pairs, **only with each client's written consent**. Set `placeholder: false` once they are real
- [ ] Certificates. Show the section only if real certificates exist. Scans can go under `public/certifikati/`
- [ ] Testimonials and FAQ
- [ ] All lorem ipsum body copy
- [ ] Every number except "10+ years" (the only figure the client has confirmed) must be real or removed
- [ ] Privacy policy text
- [ ] Wire up form sending (see [Forms](#forms))
- [ ] Domain, plus `site` in `astro.config.mjs` for canonical URLs and a sitemap

## Deployment

`npm run build` writes a fully static site to `dist/`. Upload the contents of `dist/` to the web root of the hosting. Pages are built in directory format (`/tretmani/index.html`), so clean URLs work without rewrite rules. The developer handles deployment; the client does not edit the site at launch.
