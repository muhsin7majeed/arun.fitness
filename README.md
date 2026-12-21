# John Doe — Personal Training & Performance

Static, JSON-driven personal training website for GitHub Pages.

## Preview locally
Run `python -m http.server 8000` from the repository root, then open `http://localhost:8000`. JSON content is loaded with `fetch()`, so opening `index.html` directly via `file://` will not work.

## Edit content
Update `data/site.json`, `services.json`, `testimonials.json`, `credentials.json`, and `faq.json`. Add verified contact details and replace the John Doe placeholder branding before launch. Replace the hero and coach portrait CSS placeholders with real photographs.

Testimonials are draft placeholders and all have `approved: false`. Publish only genuine feedback with the client's permission. Verify credentials and client/company references; do not imply corporate endorsement.

## GitHub Pages
In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then save. The repository must be public for standard free GitHub Pages hosting.

## Before publishing
- Replace placeholder name, credentials, contact details and images.
- Verify all service descriptions and company/client references.
- Add genuine approved testimonials only.
- Consider a privacy notice if analytics or enquiry forms are added.
