# Main Zenventora Website

- **HTML:** `index.html`
- **Route:** `/`
- **Canonical:** `https://zenventora.in/`
- **Page role:** Main brand website introducing Zenventora's services, product partnerships and routes into individual products.
- **Status:** Existing page; full content, visual, navigation and responsive QA pending.
- **Last audited:** 2026-12-17.

## Current source observations

- Title: `Zenventora | Affordable Website, SEO & Business Growth Services`.
- Description positions Zenventora around website development, maintenance, SEO, AI search visibility, digital marketing and social media.
- Current sections include product-company positioning, web presence, services, E-menu, partner network, partnership services, process, FAQ and contact CTA.
- Current visible product-related sections include E-menu and partner/product discovery.
- Shared stylesheet: `styles.css`; shared script: `script.js`.
- Main navigation has a menu container with ID `nav-menu`.

## Required content direction

The homepage should clearly explain Zenventora as a digital products and business solutions ecosystem, without mixing unrelated workflows or presenting planned products as live. Each product must link to its own dedicated product website/pages and describe only verified capabilities.

## Required section specification

1. Hero: concise value proposition, audience, primary CTA and secondary product discovery CTA.
2. Product ecosystem: dedicated cards/links for E-menu, POS, Site Radar, Hospital Management and Restaurant Management. Show availability accurately (live, beta, planned).
3. Services: website/web app development, maintenance, SEO/AEO and digital growth, with distinct service detail routes where approved.
4. Partner ecosystem: only verified partners, accurate descriptions and approved logos.
5. How Zenventora works: transparent discovery, scope, demo, proposal, delivery and support process.
6. Proof: real customer testimonials/case studies only with permission and substantiated claims.
7. FAQ: concise answers consistent with actual product and service terms.
8. Contact CTA: clear route to contact page and working contact channels.

## Design and imagery

Use high-quality, authentic-looking business photography and genuine product screenshots where available. If generated images are used, they must be newly created, photorealistic, context-appropriate and not represented as real customer/product photography. Avoid fake logos, fake customer proof, distorted UI text and generic AI-looking collages. Each image needs meaningful alt text and optimized dimensions.

## Interaction and dependencies

- Preserve the established shared header, footer, dropdown, navigation and mobile menu behaviour.
- Check every in-page anchor and route.
- Verify product CTAs resolve to the correct product domain and flow.
- Check all social, phone, email and WhatsApp links.
- Keep existing form integrations intact unless a separately approved migration is underway.

## SEO and AEO

Maintain unique title and description, canonical URL, Open Graph/Twitter metadata, semantic heading order, Organization schema and FAQ schema only where visible FAQ content supports it. Update `llms.txt` and sitemap only when product/page destinations are confirmed.

## Acceptance criteria

- [ ] Product ecosystem accurately distinguishes live vs planned.
- [ ] Every product card links to the correct destination.
- [ ] All sections have final approved copy and no placeholder content.
- [ ] All images are authentic-quality, licensed/owned, optimized and have alt text.
- [ ] Desktop/tablet/mobile and keyboard navigation pass.
- [ ] No broken links, images, console errors or layout overflow.
- [ ] Existing header/footer/dropdown behaviour remains unchanged.
- [ ] SEO metadata and structured data pass validation.
- [ ] Companion Markdown is updated with test evidence.

## Change log

- 2026-12-17: Initial page specification created from current main-branch source audit.
