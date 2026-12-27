# PhotoSift

<img src="assets/icon.png" alt="PhotoSift app icon" width="128" height="128">

**Pick the best shot. Skip the rest.**

PhotoSift is a free Mac app for clearing out a photo collection carefully. It finds exact
duplicates, groups similar shots with a suggested pick and flags blurry photos, in your folders and,
read-only, in your Photos library. Nothing changes until you've reviewed a plan, and nothing leaves
your Mac.

**[Website](https://halans.github.io/PhotoSift/)** ·
**[Support](https://halans.github.io/PhotoSift/support.html)** ·
**[Privacy](https://halans.github.io/PhotoSift/privacy.html)** ·
**[Report an issue](https://github.com/halans/PhotoSift/issues)**

Coming soon, free, on the Mac App Store.

![PhotoSift showing a group of similar photos with a suggested pick](assets/screens/similar.jpg)

## What it does

- **Similar shots, side by side.** Bursts and near-identical frames are grouped, with a suggested
  pick based on sharpness and detail.
- **Every exact duplicate, proven.** Copies across folders, card backups and downloads are confirmed
  byte for byte, and the reclaimable space is shown on the Overview.
- **Blur, explained.** Camera shake and missed focus are flagged with the reason.
- **Rate it, keep it, flag it.** Press X to flag for the Trash, K to keep and 0–5 to rate. Filter
  everything you scanned by stars or flag in All Photos.
- **RAW and JPEG together.** Pairs share their rating and flag, and a cleanup never splits a pair.
- **Also:** panoramas, a map of where photos were taken (offline), organizing into folders with
  undo, and rescans that only read new or edited files.

| Exact duplicates | Blur | Cleanup plan |
| --- | --- | --- |
| ![Exact duplicates](assets/screens/duplicates.jpg) | ![Blurry photos](assets/screens/blur.jpg) | ![Reviewing the cleanup plan](assets/screens/cleanup.jpg) |

## Nothing moves until you say so

- You review every change in a plan before anything happens.
- Files go to the Finder Trash, never deleted outright. PhotoSift never empties the Trash.
- At least one copy of every photo is always kept, and each file is checked again just before it
  moves.
- The Photos library is read-only. PhotoSift can only add photos to its own Review album.
- Similar groups and blur never mark anything on their own.

## Private by design

Analysis runs on your Mac. There's no account, no upload, no ads and no tracking. The App Store
privacy label is "Data Not Collected". See the [privacy policy](privacy.html).

## Support

Open an [issue](https://github.com/halans/PhotoSift/issues) for a bug, a question or an idea. The
[support page](https://halans.github.io/PhotoSift/support.html) answers the common questions. The app
itself lives in [photosift-macos](https://github.com/halans/photosift-macos).

## About this repository

This repository holds the PhotoSift website: three static pages that share one stylesheet. It has no
build step, no JavaScript and makes no requests to other sites. It follows the visitor's light or
dark appearance.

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

### When the app is live

1. Add `<meta name="apple-itunes-app" content="app-id=…">` to every page.
2. Replace the two "Coming soon" badges in `index.html` with Apple's "Download on the Mac App Store"
   badge linking to the app.
3. Add `downloadUrl` and `installUrl` to the JSON-LD in `index.html`.
4. Replace "Coming soon" near the top of this README with the App Store link.

Mac and macOS are trademarks of Apple Inc.
