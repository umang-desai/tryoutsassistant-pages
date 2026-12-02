# Tryout Assistant Pages

Public website for the Tryout Assistant iOS and Android apps, hosted via GitHub Pages.

## Pages

- **docs/** - Canonical website content (GitHub Pages source)
- **index.html** - Redirect to `docs/` (developer convenience)
- **privacy.html** - Redirect to `docs/privacy.html`
- **android-privacy.html** - Redirect to `docs/android-privacy.html`
- **support.html** - Redirect to `docs/support.html`

## Setup

1. Push this repo to GitHub
2. Go to repo Settings → Pages
3. Set Source to "Deploy from a branch" and select `develop` branch
4. Set Folder to `/docs`
5. Your site will be live at `https://umang-desai.github.io/tryoutsassistant-pages/`

## URLs for App Store Connect

After enabling GitHub Pages, use these URLs in App Store Connect:

- **Privacy Policy URL**: `https://umang-desai.github.io/tryoutsassistant-pages/privacy.html`
- **Support URL**: `https://umang-desai.github.io/tryoutsassistant-pages/support.html`
- **Marketing URL** (optional): `https://umang-desai.github.io/tryoutsassistant-pages/`

## URLs for Google Play Console

- **Privacy Policy URL**: `https://umang-desai.github.io/tryoutsassistant-pages/android-privacy.html`

The `github.io` addresses redirect to the `umangdesai.com` custom domain, which serves
plain HTTP until the apex `A` records point at GitHub Pages (`185.199.108.153` through
`185.199.111.153`) and **Enforce HTTPS** is enabled for the custom domain.
