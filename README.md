# Window site

Static public pages for Window.

- `/` placeholder home page (`index.html`)
- `/privacy/` privacy policy (`privacy/index.html`)
- `/terms/` terms of service (`terms/index.html`)
- `/oauth/whoop/callback`, `/oauth/oura/callback` placeholder OAuth redirect pages

Plain HTML, no build step. Deploy the repo root as-is (for example with Cloudflare Pages: no build command, output directory `/`).

## Before launch

Placeholders still to fill in:

- `privacy/index.html`: `[CONTACT EMAIL]`, `[MAILING ADDRESS]`, and the `[30]` / `[90]` day retention periods
- `terms/index.html`: `[CONTACT EMAIL]` and `[GOVERNING LAW STATE OR COUNTRY]`

Have both documents reviewed before real users connect health data.
