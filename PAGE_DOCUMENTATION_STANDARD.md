# Page Documentation Standard

**Applies to:** Every current and future Zenventora website and product repository.
**Status:** Mandatory project rule.
**Owner:** Zenventora project maintainers.
**Last reviewed:** 2026-12-17.

## Core rule

Every HTML page must have a matching Markdown companion in the same directory, with the same basename.

Examples:
- `index.html` → `index.md`
- `contact.html` → `contact.md`
- `emenu/index.html` → `emenu/index.md`
- `pricing.html` → `pricing.md`

No HTML page is considered documented or ready for release until its companion Markdown file exists and is updated in the same change.

## What each page Markdown file must contain

1. **Page identity:** route, source HTML path, page purpose, intended audience, product/site owner.
2. **Status:** planned, in progress, implemented, QA pending, verified, or deprecated. Never mark verified without evidence.
3. **Content specification:** final approved page copy, section order, headings, feature explanations, FAQs and CTA labels.
4. **Design specification:** layout, responsive behaviour, typography, spacing, colours, image direction, accessibility requirements.
5. **Images and media:** asset path, subject, intended placement, alt text, licensing/source, status. Never label AI-generated imagery as original photography.
6. **Interactions:** every link, CTA, dropdown, tab, modal, form, validation rule, loading state, success/error state and redirect.
7. **Data and integrations:** API endpoints, auth/session assumptions, database tables, email provider, external embeds and ownership. Never include secrets, tokens, private keys or customer personal data.
8. **SEO/AEO:** title, description, canonical, robots, OG/Twitter, schema, internal links and indexability.
9. **Dependencies:** shared CSS/JS, components, assets, environment variables and upstream/downstream pages.
10. **Acceptance criteria:** testable desktop, tablet, mobile, keyboard, accessibility, link, form and regression checks.
11. **QA evidence:** date, environment, device/browser, steps, outcome, defects and evidence links.
12. **Change history:** date, summary, PR/commit reference.

## Source-of-truth and synchronization

- HTML is the rendered implementation; the paired Markdown is the human/AI-readable specification, change log and QA contract.
- Markdown does not automatically prove that HTML behaves correctly. Verify implementation against the spec in a browser and test real integrations safely.
- When implementation changes, update its companion Markdown in the same pull request.
- When the specification changes first, update the Markdown and mark implementation status as pending until the HTML matches.
- Never infer an implemented feature from marketing copy, mockups, prototypes or an inactive branch.
- Clearly distinguish **implemented and verified**, **implemented but unverified**, **planned**, **prototype only**, and **not implemented**.
- Keep pricing, plan entitlements and claims aligned with the actual billing/application logic. If not verified, label them proposed or pending approval.

## Required release gate

A page can be marked **Complete** only when:
- [ ] Matching Markdown exists and accurately describes the page.
- [ ] HTML matches the approved content and design.
- [ ] All internal and external links are checked.
- [ ] Every CTA and interactive element works.
- [ ] Forms are validated end-to-end without creating fake production leads.
- [ ] Desktop, tablet and mobile layouts are checked.
- [ ] Accessibility and keyboard interactions are checked.
- [ ] Images load, have meaningful alt text and appropriate rights/provenance.
- [ ] SEO metadata and canonical are correct.
- [ ] No console errors or broken assets are found.
- [ ] Regression checks pass.
- [ ] Changes are merged and the deployed URL is verified.
- [ ] QA evidence and this Markdown file are updated.

## New page checklist

Before adding an HTML file:
1. Create its companion Markdown specification.
2. Add the route to the page registry and sitemap when indexable.
3. Define its role in the user journey and its inbound/outbound links.
4. Define the content, feature truth, imagery and acceptance criteria.
5. Implement the HTML/CSS/JS.
6. Test and update status/evidence.
7. Include both HTML and Markdown in the same pull request.

## AI/developer working instructions

Read this file, the project registry, the relevant page Markdown, product specification and tracker before editing a page. Do not rewrite unrelated existing pages or shared navigation while working on an individual product unless explicitly approved. Preserve established behaviour and existing flows. Make small, reviewable changes and report what was actually changed, tested, merged and deployed.
