# Zenventora Beta

Single-page responsive website template for **Zenventora**, a product-focused partnership agency for SaaS startups, software product companies, and digital solution providers.

## What is included

- Responsive one-page landing page (`index.html`)
- Mobile-first styling (`styles.css`)
- Mobile menu behavior (`script.js`)
- SEO metadata, canonical URL, Open Graph, Twitter Card, Organization schema, ContactPoint schema, and FAQ schema
- Partner company placeholder cards for logo, company name, category, and description
- Zoho Forms contact page (`contact.html`) embedded through a responsive iframe
- Contact page: `contact.html`
- Legal pages: `privacy-policy.html` and `terms-and-conditions.html`
- Relative interlinking for same-folder hosting
- `robots.txt`, `sitemap.xml`, `llms.txt`, `site.webmanifest`
- Zenventora logo, SVG favicon, Apple touch icon, partner logo assets, social links, and social sharing OG image

## Placeholder areas to replace

1. Logo / brand assets in `assets/zenventora-logo.svg`, `assets/favicon.svg`, and `assets/og-image.svg`
2. Partner company logos, names, categories, and descriptions in the `#partners` section
3. Phone / WhatsApp number `9360782707`
4. Email addresses `support@zenventora.in` and `sales@zenventora.in`
5. Zoho Forms iframe URL in `contact.html` if the form changes
6. Privacy Policy and Terms & Conditions content/details if your legal team provides final wording
7. Social links in the footer and organization schema if handles change
8. `assets/og-image.svg` if a branded social image is available

## Local preview

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173` in a browser.


## Page-level documentation and AI-readable specifications

Every HTML page must have a matching Markdown companion in the same directory and with the same basename. This is mandatory for all new and existing pages.

- Read [PAGE_DOCUMENTATION_STANDARD.md](PAGE_DOCUMENTATION_STANDARD.md) before making website changes.
- Use [PAGE_REGISTRY.md](PAGE_REGISTRY.md) to find the page inventory and product sequence.
- Track product completion in [PRODUCT_COMPLETION_TRACKER.md](PRODUCT_COMPLETION_TRACKER.md).
- Current page companions: [index.md](index.md), [emenu/index.md](emenu/index.md), [contact.md](contact.md), [privacy-policy.md](privacy-policy.md), and [terms-and-conditions.md](terms-and-conditions.md).

Update the HTML and its companion Markdown together in the same pull request. Markdown documents the intended behaviour and QA evidence; it does not replace browser testing or prove that a feature is implemented.
