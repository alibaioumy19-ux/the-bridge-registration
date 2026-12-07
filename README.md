# The Bridge Registration

This repository contains the public-facing pages for The Bridge event registration.

## December 2026: From Campus to Career

- Event: The Bridge | From Campus to Career
- Dates: 16–17 December 2026
- Time: 10:00 AM–4:00 PM
- Venue: Borg El Arab Technical University
- Public page file: `december-2026.html`

### Hosting architecture

The GitHub Pages file is a lightweight public wrapper. The actual registration form, validation, spreadsheet storage, confirmation emails, QR codes, and event check-in run through the Google Apps Script web app.

The Apps Script web app is the backend and remains the source of truth for registrations. GitHub Pages does not execute Google Apps Script server-side code.

### Enable GitHub Pages

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then save.
5. After GitHub finishes publishing, open:

   `https://alibaioumy19-ux.github.io/the-bridge-registration/december-2026.html`

The direct Apps Script registration page remains available as a fallback.

## Existing files

- `index.html`: Existing registration landing page. Left unchanged.
- `logo.png`: Existing Bridge logo. Left unchanged.
- `december-2026.html`: December 2026 registration wrapper.
