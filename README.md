# LOCUM-IQ · Klinik Akasia — Locum app sign-in page

Static "Sign in with Google" page for the Klinik Akasia locum system (Wellthy Care Sdn Bhd).
Served by GitHub Pages. It holds **no secrets and no staff data**: all data and rules live in the
clinic's Apps Script backend, which verifies every Google sign-in before doing anything.

Configuration (top of the script in `index.html`):

- `apiUrl` — the Apps Script web app URL ending in `/exec`
- `clientId` — the Google OAuth "Web application" client ID

Source code, tests and documentation are kept separately from this public page.
