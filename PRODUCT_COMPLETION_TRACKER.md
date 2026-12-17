# Zenventora Product Completion Tracker

**Last updated:** 2026-12-17
**Repository audited:** `Zenventora/zenventora_beta`
**Current milestone:** E-menu first, then POS, Site Radar, Hospital Management, Restaurant Management, then shared header/footer.

## Mandatory project-wide rules

- Every HTML page must have a same-directory, same-basename Markdown companion. See [Page Documentation Standard](PAGE_DOCUMENTATION_STANDARD.md).
- Maintain [Page Registry](PAGE_REGISTRY.md).
- Preserve existing page flows and established desktop hover/mobile click dropdown behaviour.
- Complete one product before starting the next, except isolated critical defects.
- Never publish unverified features, prototype pricing, fake testimonials or unsupported product claims.
- Use authentic-quality imagery; real screenshots for product UI. Generated images are illustrative and must never be misrepresented as real photography/customer evidence.
- A product is complete only after implementation, QA, merge and live verification.

## Sequence and status

### 1. E-menu — ACTIVE
- [x] Existing overview page found.
- [x] Existing E-menu product marketing source reviewed.
- [x] Existing product CTA/session script reviewed.
- [x] Page-level Markdown specification created.
- [ ] Five-page experience complete: Overview, Features, Pricing, Request Demo, Sign Up.
- [ ] Verify active product app source, deployment and backend feature truth.
- [ ] Verify Free and Standard plan prices/entitlements.
- [ ] Finish copy, authentic screenshots and photorealistic supporting imagery.
- [ ] Finish all links, forms, signup/login and responsive QA.
- [ ] SEO, sitemap and live deployment verification.

### 2. ZenVentora POS — PENDING
- [ ] Locate active POS repository, deployment and backend.
- [ ] Audit implemented features and distinguish Retail vs Restaurant workflows.
- [ ] Document product page and five-page IA.
- [ ] Verify Free / Standard plans and entitlements.
- [ ] Implement pages, visuals, signup/demo/pricing flows.
- [ ] QA, merge and live verify.

### 3. Site Radar — PENDING
- [ ] Locate active repository/deployment/backend.
- [ ] Preserve exact brand spelling: Site Radar.
- [ ] Audit actual feature implementation.
- [ ] Document product page and five-page IA.
- [ ] Verify Free / Standard plans.
- [ ] Implement, QA, merge and live verify.

### 4. Hospital Management — PENDING
- [ ] Locate product source and establish live vs planned status.
- [ ] Audit modules, workflows, roles and data integrations.
- [ ] Define product page IA and content.
- [ ] Implement only approved and supportable claims.
- [ ] QA, merge and live verify.

### 5. Restaurant Management — PENDING
- [ ] Locate product source and establish live vs planned status.
- [ ] Audit modules and distinguish from E-menu and Zoho POS for Restaurants.
- [ ] Define product page IA and content.
- [ ] Implement only approved and supportable claims.
- [ ] QA, merge and live verify.

### 6. Shared website — FINAL PHASE
- [ ] Audit every header/footer variant and page route.
- [ ] Preserve desktop hover dropdown and mobile click/tap pattern.
- [ ] Validate navigation, CTA destinations and cross-product links.
- [ ] Responsive/accessibility/performance regression.
- [ ] Sitemap, robots, llms.txt, canonical, schema and social metadata.
- [ ] Final deployment and live route verification.

## Current HTML inventory in this repository

- `index.html` → [index.md](index.md)
- `emenu/index.html` → [emenu/index.md](emenu/index.md)
- `contact.html` → [contact.md](contact.md)
- `privacy-policy.html` → [privacy-policy.md](privacy-policy.md)
- `terms-and-conditions.html` → [terms-and-conditions.md](terms-and-conditions.md)

## Completion reporting format

For every product, report:
1. Pages completed / total pages.
2. Features verified in the active application.
3. Pricing and entitlement verification.
4. Images/assets completed and provenance.
5. Forms/auth/CTA tests.
6. Responsive/accessibility/SEO tests.
7. PR and merge commit.
8. Live URLs tested and test date.
9. Remaining defects and explicit blockers.

Do not use a single “done” label when any release gate remains open.
