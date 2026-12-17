# Contact Zenventora Page

- **HTML:** `contact.html`
- **Route:** `/contact.html`
- **Canonical:** `https://zenventora.in/contact.html`
- **Status:** Existing; embedded form and responsive QA pending.
- **Last audited:** 2026-12-17.

## Current implementation

- Page title: Contact Zenventora | Partnership & Product Enquiries.
- Page contains a Zoho Forms iframe with ID `ziframe_730526`.
- Embedded form URL is a Zoho Public Form URL. Do not replace it or migrate it without explicit approval.
- Fallback contact methods: `support@zenventora.in`, phone `+91 93607 82707`, WhatsApp `https://wa.me/919360782707`.
- A script appends a referrer URL to the iframe source when possible.
- Shared stylesheet: `styles.css`.

## Page requirements

Explain what enquiries can be submitted: website development, maintenance, SEO/AEO, digital marketing, social media, partnerships, product sales support and business solution guidance. Make the form easy to locate and provide clear alternative contact methods if the embedded form fails.

## Functional requirements

- Zoho form iframe loads and remains usable on mobile.
- Correct iframe title and accessible name.
- Fallback email, telephone and WhatsApp links work.
- Referrer handling must not break the form URL.
- Do not submit fake leads to production during QA.
- Verify the actual form submission in a controlled test process approved by the owner.

## Acceptance criteria

- [ ] Embedded form loads in supported browsers.
- [ ] Mobile iframe sizing is usable without horizontal overflow.
- [ ] All fallback contact links are correct.
- [ ] No console errors or mixed-content issues.
- [ ] Privacy notice/consent is consistent with the actual form fields and privacy policy.
- [ ] Header/footer and legal links work.
- [ ] Companion Markdown updated with test evidence.

## Change log

- 2026-12-17: Initial page specification created from current source.
