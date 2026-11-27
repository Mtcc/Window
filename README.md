# Window site

Static public pages for Window.

- `/` placeholder home page (`index.html`)
- `/privacy/` privacy policy (`privacy/index.html`)

Plain HTML, no build step. Deploy the repo root as-is (for example with Cloudflare Pages: no build command, output directory `/`).

## Before launch

`privacy/index.html` still has placeholders to fill in: `[CONTACT EMAIL]`, `[MAILING ADDRESS]`, and the `[30]` / `[90]` day retention periods. Have the policy reviewed before real users connect health data.
