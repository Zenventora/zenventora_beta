# Zenventora Website Page Registry

**Repository:** `Zenventora/zenventora_beta`
**Production domain in current source:** `https://zenventora.in`
**Last audited:** 2026-12-17
**Status:** Initial repository inventory; not a full live-site audit.

## HTML pages and mandatory Markdown companions

| HTML source | Markdown companion | Page purpose | Initial status |
|---|---|---|---|
| `index.html` | `index.md` | Main Zenventora website / agency and product discovery | Existing; content and product positioning audit required |
| `emenu/index.html` | `emenu/index.md` | E-menu product marketing page | Existing; product page expansion required |
| `contact.html` | `contact.md` | Main contact enquiry | Existing; embedded Zoho form and fallback require QA |
| `privacy-policy.html` | `privacy-policy.md` | Privacy terms | Existing; legal/content review required |
| `terms-and-conditions.html` | `terms-and-conditions.md` | Website terms | Existing; legal/content review required |

## HTML routes discovered in the current main branch

The current repository tree contains the five HTML files listed above. Product application routes hosted on other domains and pages in other repositories are not counted as HTML files in this repository. They must be inventoried in their own repositories and documented there.

## Product sequence requested by the project owner

1. E-menu — first product to complete.
2. ZenVentora POS — next.
3. Site Radar — exact brand spelling is **Site Radar**; do not rename it to SiteRadar or Site-Radar in customer-facing copy without approval.
4. Hospital Management.
5. Restaurant Management.
6. Shared header, footer, dropdown, navigation and cross-site regression only after product pages are individually completed, unless a critical existing-site defect requires an isolated fix.

## Repository scope note

This registry describes the `zenventora_beta` repository as inspected on 2026-12-17. Do not assume that it is the only Zenventora repository or that all product application code lives here. Before changing a product, identify its actual source repository, production deployment, active branch and backend. Keep a per-repository registry where appropriate.

## Navigation preservation

The existing desktop hover dropdown and established mobile click/tap pattern are to be preserved. Do not replace the dropdown implementation or globally redesign the header/footer during individual product work. Shared navigation changes belong to the final shared-site phase and require regression testing across every page.
