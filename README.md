# ImóvelIA

**Live:** https://imovelia.vercel.app

An independent guide to new residential developments in São Paulo, for people buying without a broker. It covers 87 developments from 14 of the city's main builders, and each one gets an editorial score, FipeZAP price data for the neighborhood, eligibility for Minha Casa Minha Vida 2026 (Brazil's subsidized housing program), and the infrastructure around it. Free.

The interface is in Portuguese because the audience is Brazilian homebuyers.

## What you can do

- **Search by profile.** Pick "live in", "invest" or "use FGTS" (Brazil's severance fund, often used for a down payment) and the ranking changes with it.
- **Personalized score.** Answer three questions (goal, optional monthly income) and every development is re-scored for you. Without income, it uses the profile average.
- **Filter and compare.** Neighborhood, price, bedrooms, parking and housing program, plus a side-by-side comparison of several developments.
- **Map view.** Every development on a Leaflet map, and a CEP (postal code) lookup through ViaCEP.
- **Saved searches.** Up to five, kept in the browser.
- **Typo-tolerant search.** "Did you mean…?" suggestions using Levenshtein distance.

## How it is built

A single-page app in plain HTML, CSS and JavaScript, with no framework and no build step. The development data ships with the page, so the site keeps working when the API is down. A separate backend (private repository) serves the same data over an API.

Work that went into it:

- **Accessibility:** WCAG 2.2 AA contrast tokens, keyboard support for every clickable element, `aria-current`, `aria-expanded` and `aria-pressed` states, and an accessible mobile menu.
- **Security:** every value coming from the database or the user is escaped before it reaches the DOM, and `localStorage` access is wrapped so private browsing in Safari does not break the app.
- **SEO and sharing:** Open Graph and Twitter cards, a Schema.org `WebApplication` block, a canonical URL, `robots.txt` and `sitemap.xml`.
- **Performance:** a preloaded WebP hero, cover images resized to 800 px with lazy loading, explicit image sizes to avoid layout shift, deferred map loading and debounced search.

## Running locally

There is nothing to install. Serve the folder with any static server:

```bash
npx serve .
```

Deployed on Vercel as a static site.

## Related

- [imovelia-landing](https://github.com/bruno-dotcom12/imovelia-landing): a scroll-driven landing page for the same product (Vite, TypeScript, GSAP).
