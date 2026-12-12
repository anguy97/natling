# Natalie Ann Ling 凌敏 — Jekyll website

A responsive, GitHub Pages-ready website using the visual identity of Natalie's business card: navy blue, white, elegant serif typography, clean sans-serif details, and the original blue floral border motif.

## Publish to natalieannling.com

1. Upload the contents of this folder to the **root** of the GitHub repository connected to `natalieannling.com`.
2. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.
3. Confirm the custom domain is `natalieannling.com` and that HTTPS is enabled once DNS verification is complete.
4. The included workflow in `.github/workflows/pages.yml` builds and deploys on each push to `main`.

The included `_config.yml` is already configured for the custom domain (`url: https://natalieannling.com`, `baseurl: ""`). The root `CNAME` file is included.

## Preview locally

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open `http://127.0.0.1:4000`.

## Edit the site

- `index.html`: page content, event categories, languages, and contact information.
- `_layouts/default.html`: header, navigation, metadata, footer, and font loading.
- `assets/css/style.css`: colors, typography, spacing, responsive layout.
- `assets/images/floral-border.jpg`: floral motif cropped from the supplied business card.
- `assets/images/contact-qr.jpg`: QR image cropped from the supplied contact card, included as an optional asset (not currently displayed).

The contact details and language/event categories are transcribed from the supplied business card. The biography is introductory website copy and should be reviewed/approved by Natalie before publication. The Google Fonts link requires an internet connection; Georgia and Arial fallbacks are provided.


## Image placeholders
The homepage includes a main portrait placeholder and six illustrated event placeholders:
- `assets/images/main-portrait-placeholder.svg`
- `assets/images/weddings-placeholder.svg`
- `assets/images/tinghuns-placeholder.svg`
- `assets/images/birthdays-placeholder.svg`
- `assets/images/cultural-festivals-placeholder.svg`
- `assets/images/official-ceremonies-placeholder.svg`
- `assets/images/corporate-events-placeholder.svg`

To replace one, upload the real photo into `assets/images/` and change the corresponding `src` in `index.html`. Keep the `relative_url` Liquid filter so the images work on the custom domain.


## Website language toggle
The header now includes three language choices:
- **EN** — English (default)
- **简体** — Simplified Chinese
- **繁體** — Traditional Chinese

The selected language is remembered in the visitor's browser, so it remains selected when they return. No Jekyll plugin or separate page build is required. The translation strings and switching logic are in `assets/js/language.js`; the selector and language-aware font rules are in `_layouts/default.html` and `assets/css/style.css`.

To change a translation, edit the matching key in the `translations` object in `assets/js/language.js`. The Chinese font families are loaded from Google Fonts, with system font fallbacks.
