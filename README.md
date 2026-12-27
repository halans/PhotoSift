# PhotoSift Website

**Pick the best shot. Skip the rest.**

<img src="assets/icon.png" alt="PhotoSift app icon" width="128" height="128">

PhotoSift is a free Mac app for cleaning up photo collections: exact duplicates confirmed byte for
byte, similar shots grouped with a suggested pick, blurry photos flagged, and every change reviewed
before it happens. It works with folders and, read-only, with the Photos library. Nothing leaves
your Mac.

This repository holds the PhotoSift landing page, privacy policy and support page. It's also where
PhotoSift support happens: [open an issue](https://github.com/halans/PhotoSift/issues) for a bug, a
question or an idea. The app itself lives in [photosift-macos](https://github.com/halans/photosift-macos).

## About this site

The site is three static pages that share one stylesheet. It has no build step, no JavaScript and
makes no requests to other sites. It follows the visitor's light or dark appearance.

- **Preview:** open `index.html` in a browser.
- **Publish:** GitHub Pages serves the repository root from `main`.

| Path | Contents |
| --- | --- |
| `index.html` | The landing page. |
| `privacy.html` | The privacy policy. |
| `support.html` | Frequently asked questions and how to get in touch. |
| `assets/site.css` | Styles shared by every page. |
| `assets/screens/` | Mac captures from the app repo's `AppStore/appshots/screenshots/`, 1600 px JPEG. |
| `assets/icon.png` | App icon, 512 px. |
| `assets/og-image.png` | Link preview (Open Graph and X card), 1200 × 630 px. |
| `assets/apple-touch-icon.png` | Home Screen icon for the site, 180 px. |
| `assets/favicon.ico` | Browser tab icon, 16, 32 and 48 px. |
| `assets/favicon-192.png` | Browser tab icon for high-resolution displays, 192 px. |
| `assets/favicon.png` | The icon in the navigation bar, 64 px. |
| `robots.txt`, `sitemap.xml` | Tell search engines what to index. Update `lastmod` in the sitemap when a page changes. |

The images are made by `scripts/make_site_assets.py` in the app repo:
`python3 scripts/make_site_assets.py ../PhotoSift-site`.

## When the app is live

1. Add `<meta name="apple-itunes-app" content="app-id=…">` to every page.
2. Replace the two "Coming soon" badges in `index.html` with Apple's "Download on the Mac App Store"
   badge linking to the app.
3. Add `downloadUrl` and `installUrl` to the JSON-LD in `index.html`.

Mac and macOS are trademarks of Apple Inc.
