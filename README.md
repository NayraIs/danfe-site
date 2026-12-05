# danfe.studio

Plain static site (HTML + one CSS file) served by GitHub Pages at https://danfe.studio.

- `/` studio home · `/support/` `/privacy/` `/terms/` studio pages listing each app
- `/<app>/` per app: `index.html`, `support/`, `privacy/`, `terms/` (Virtus lives in `virtus/`)
- New app: copy `virtus/` to `<app>/`, edit, and add it to the home card list and the three studio pages.

Virtus privacy and terms are generated from the app's own files so they never drift:

    python3 tools/virtus-legal.py ~/Developer/LockedIn

Preview locally: `python3 -m http.server 8000`, then open http://localhost:8000.
