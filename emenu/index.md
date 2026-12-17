# E-menu Product Overview Page

- **HTML:** `emenu/index.html`
- **Route:** `/emenu/`
- **Canonical/product destination shown in source:** `https://emenu.zenventora.in/`
- **Role:** Product marketing overview for E-menu by Zenventora.
- **Status:** Existing overview; five-page product experience not yet complete.
- **Last audited:** 2026-12-17.

## Current source observations

- Title: `Free QR Menu for Restaurants, Cafés & Hotels | E-menu by Zenventora`.
- Description says businesses can create QR menus manually or use an existing-menu file-upload path, update availability where applicable, choose a style for item-based menus and share a permanent QR code.
- Current sections include overview hero, workflow, menu editor, Today's Menu, permanent QR code, customer preview, existing-menu upload, free plan, templates/style, day-to-day menu updates, local-business benefits, testimonials, FAQs and CTAs.
- Shared dependencies: `../styles.css`, `../script.js`, `emenu.css`, `emenu.js`.
- Auth session check in `emenu.js`: `GET https://emenu.zenventora.in/api/auth/me` with credentials; CTA is rendered as Access Now when authenticated, otherwise Get Started Free and Sign In.
- The product marketing page is not the product application itself.

## Five-page E-menu information architecture

The requested five-page experience must be delivered as five clearly linked pages/routes. Proposed page set (confirm routes against the active application before implementation):
1. **Overview** — `/emenu/`: value proposition, target businesses, workflow, benefits, screenshots, trust and CTAs.
2. **Features** — `/emenu/features/`: detailed, grouped capabilities and accurate limitations.
3. **Pricing** — `/emenu/pricing/`: Free and Standard plan comparison, plan limits, billing terms and upgrade flow. Publish only after backend entitlements and approved prices are verified.
4. **Request Demo** — `/emenu/request-demo/`: demo explanation, form, privacy consent, confirmation and follow-up.
5. **Sign Up** — current product signup destination is `https://emenu.zenventora.in/?signup=true`; preserve the product application's existing authentication/signup flow. Do not create a duplicate static signup form.

## Feature inventory to verify against the active application

The marketing source currently describes:
- Item-based menu editor.
- Existing menu file upload path.
- Menu templates/styles for item-based menus.
- Today's Menu / availability updates where supported.
- Permanent QR code.
- Customer preview.
- Upload, remove, replace or add menu files in the file-based path.
- Live menu link / publishing workflow.

Do not claim features such as multi-branch management, analytics, table ordering, payments, POS integration, custom domains, multi-language support, staff roles or automated billing unless the active production application and backend prove them.

## Important workflow distinction

There are two menu creation paths:
- **Item-based menu editor:** manual item/category management, templates/styles and availability features where implemented.
- **Existing-menu file upload:** upload and manage menu files. Do not imply that template editing, item availability or structured item editing automatically applies to uploaded files.

Keep these two workflows visually and verbally distinct throughout all pages.

## Pricing and plan truth

The current marketing page has a Free plan section. Prior review found Free / Standard / Premium price values in a prototype, but the prototype was not established as the active production billing implementation. Therefore:
- Free plan claims must match production limits.
- Standard price and entitlements remain **unverified / approval required** until checked against production configuration and billing logic.
- Do not publish Premium or prototype prices as live.
- Pricing CTA must map to the actual signup/upgrade path.
- State taxes, renewal, cancellation, usage limits and support terms clearly once approved.

## Imagery and product demonstration

Use real screenshots from the active E-menu product for interface demonstrations. Use photorealistic restaurant/café imagery for atmosphere and context. Generated photos may be used as illustrative lifestyle imagery but must not be presented as real customer venues, real testimonials or actual product screenshots. Do not use generated text-heavy mock UI as a substitute for authentic screenshots.

## Navigation and CTA behaviour

- Overview, Features, Pricing, Request Demo and Sign Up must be reachable with consistent product navigation.
- Sign Up / Get Started Free uses the existing authenticated CTA logic.
- Sign In goes to the actual product login route.
- Request Demo must use the approved demo form endpoint and provide success/error feedback.
- Keep global desktop hover dropdown and mobile menu behaviour unchanged.

## QA checklist

- [ ] Confirm active application repository, deployment and source branch.
- [ ] Verify every marketed feature in active frontend and backend.
- [ ] Complete five-page navigation and cross-linking.
- [ ] Verify Free and Standard limits/prices against backend.
- [ ] Test auth session CTA as signed-in and signed-out users.
- [ ] Test signup and sign-in without changing existing auth/session logic.
- [ ] Test demo form safely in a non-production/test context.
- [ ] Verify permanent QR and both menu workflows.
- [ ] Verify responsive layout, keyboard operation and accessibility.
- [ ] Use authentic screenshots and high-quality, rights-cleared imagery.
- [ ] Verify SEO, schema, sitemap and live deployment.
- [ ] Record evidence and update this Markdown file.

## Change log

- 2026-12-17: Initial E-menu specification created from the current marketing-page source and existing CTA/session script.
