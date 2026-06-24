# flowlex-legal

Static legal/support pages for the Flowlex app, hosted on GitHub Pages.

- `privacy.html` — Privacy Policy (App Store Connect "Privacy Policy URL")
- `terms.html` — Terms of Use
- `support.html` — Support page (App Store Connect "Support URL")
- `index.html` — landing linking the above

## Publish via GitHub Pages
1. Push this repo to GitHub (public).
2. Repo → **Settings → Pages** → Source: **Deploy from a branch**, Branch: `main`, folder: `/ (root)` → Save.
3. After a minute the site is live at `https://<your-github-username>.github.io/flowlex-legal/`.

## URLs to paste into App Store Connect
- Privacy Policy URL: `https://<user>.github.io/flowlex-legal/privacy.html`
- Support URL:        `https://<user>.github.io/flowlex-legal/support.html`

Both must return 200 anonymously (no login). GitHub Pages does this by default.
