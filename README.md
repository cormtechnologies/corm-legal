# corm-legal

Public hosting for Corm's legal and support pages. This repo exists so that the URLs Apple's App Store Connect requires on a product page — a reachable **Privacy Policy URL** and **Support URL** — resolve to real pages. Those same pages are linked from the app's paywall and its App Store description.

The authoritative, user-facing versions of Corm's legal documents live inside the Corm iOS app at **Profile → About**. The pages served from this repo render substantively equivalent text.

## Contents

- `index.html` — landing page linking to each document.
- `privacy/index.html` — Corm Privacy Policy, **Version 1.0, Effective December 10, 2026**. Served at `/privacy` (no trailing `.html`).
- `privacy.html` — legacy flat path for the Privacy Policy, kept so older `/privacy.html` links still resolve.
- `terms/index.html` — Corm Terms of Service, **Version 1.0, Effective December 10, 2026**. Served at `/terms`.
- `disclaimer/index.html` — Corm Food Safety & Dietary Disclaimer, **Version 1.0, Effective November 26, 2026**. Served at `/disclaimer`. Hosted because the Terms incorporate it by reference — a document users are bound by must be reachable outside the app.
- `health-data/index.html` — the page that links the two Consumer Health Data Privacy Policies. Served at `/health-data`; it holds no policy text.
- `health-data/washington/index.html` — Corm Washington Consumer Health Data Privacy Policy, **Version 1.0, Effective December 10, 2026**. Served at `/health-data/washington/`. Its master is `Corm/Resources/WashingtonConsumerHealthDataPolicy.txt` in the app repository.
- `health-data/nevada/index.html` — Corm Nevada Consumer Health Data Privacy Policy, **Version 1.0, Effective December 10, 2026**. Served at `/health-data/nevada/`. Its master is `Corm/Resources/NevadaConsumerHealthDataPolicy.txt` in the app repository.
- `support/index.html` — Support page (contact, common questions). Served at `/support`.
- `CNAME` — GitHub Pages custom domain: `legal.cormtechnologies.com`.
- `.nojekyll` — disable Jekyll processing (we serve raw HTML).
- `.well-known/apple-app-site-association` — Universal Links manifest with no entries: this site serves no app page, and the app associates only `cormtechnologies.com` (served from the corm-www repo, `/invite/` only) since 2026-09-26, when the owner decided that only that one host opens links in the app. It used to claim `/invite/*`, `/recipe/*`, `/login` and `/suggestions` here, none of which this site serves (the app has no magic-link sign-in and, since its 2026-09-26 fix, ignores a `/login` link). Do not add paths back unless this site starts serving that page and the app's `Corm/Corm.entitlements` names `applinks:legal.cormtechnologies.com` again.

## Source of truth

The HTML in this repo is rendered from the source documents held in the Corm iOS app repository at `Corm/Resources/*.txt` — the binding copies shown at the in-app agreement screen (the Terms of Service and the Food Safety & Dietary Disclaimer, which users accept there, and the Privacy Policy, which users confirm they have read; the Terms and the Privacy Policy Version 1.0, Effective December 10, 2026; the Disclaimer Version 1.0, Effective November 26, 2026). The Washington and Nevada Consumer Health Data Privacy Policies (each Version 1.0, Effective December 10, 2026) are read in the app under Profile → About and are not accepted at that screen. The root-level `.docx` suite in the app repository is regenerated from the same masters. When a document is revised and counsel re-approves it, regenerate the corresponding HTML here and bump the Effective Date and Version in both places.

## How updates are published

1. Regenerate the affected page(s) from the latest counsel-approved source.
2. Commit and push to `main`. GitHub Pages rebuilds automatically.
3. If the Privacy Policy or Terms changed, bump `ConsentTrackingService.currentPrivacyVersion` (and/or the Terms version) in the Corm iOS app so existing users are re-presented with the consent gate for the new version.

## App Store Connect

The URLs supplied in App Store Connect are:

```
Privacy Policy URL:  https://legal.cormtechnologies.com/privacy
Support URL:         https://legal.cormtechnologies.com/support
```

The Terms of Service is additionally linked from the app's subscription paywall and description (`https://legal.cormtechnologies.com/terms`).

> **Deployment note:** for these URLs to resolve, the `legal` subdomain must be pointed at GitHub Pages at the registrar (Porkbun) and Pages must be enabled for this repo with the custom domain + HTTPS. Until then the subdomain is NXDOMAIN and the App Store Connect URL validation will fail.
