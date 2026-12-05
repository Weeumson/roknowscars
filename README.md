# Ro Knows Cars

A one-page link-in-bio site for Ro Murphy, Sales / Vehicle Exchange Coordinator at Whaling City Ford in New London, CT. This is a small favor site for Ro.

Live site: https://roknowscars.com/

## Edit the page

The site is a single `index.html` plus images and a vCard in the repository root.

- Copy and links: edit `index.html`. Keep Ro's wording as he wrote it unless he asks for a change.
- Photo: replace `ro-photo.jpg`. If the crop for social previews should change, also update `og-image.jpg` (1200x630).
- Badge and icons: `badge.png` is a circular crop from the photo. Rebuild `favicon.ico`, `favicon.png`, and `apple-touch-icon.png` from it if the badge changes. The photo inside `ro-murphy.vcf` is a JPEG of that badge and should be rebuilt too.
- Contact card: `ro-murphy.vcf` is a vCard 3.0 file. The "Save my contact" button downloads it.

Push to `main` to publish. GitHub Pages serves the root of that branch (or the Pages workflow in `.github/workflows/pages.yml` if Actions is used as the source).

## Analytics

The page uses Weeumson's self-hosted Umami at `https://analytics.weeumson.com/stats`.

- Website ID: `e30a51c6-dba0-4c11-aa4a-837ff9d720cd`
- Tracker location: `index.html`, before the inline `<style>` block.
- CTA events: `cta_call`, `cta_text`, `cta_marketplace`, `cta_facebook`, `cta_instagram`, `cta_review`, `cta_dealer`, `cta_email`, `cta_vcard`, and `cta_qr_share`.
- Session replay is intentionally not loaded. There should be no `/recorder.js` request for this site.

The Umami Website ID is host-agnostic. The Umami website domain field should be `roknowscars.com`; add `www.roknowscars.com` there too if both hostnames serve the page. Keep the same script tag through the DNS cutover.

## QR code and share previews

`qr.svg` and `qr.png` (999px, navy `#0A1B2B` on white, 4-module quiet zone, error correction H) encode the live URL. The footer "Share this page" control shows the SVG and downloads the PNG, which is the print-ready file for business cards. The pixel size is smaller than the GitHub Pages QR because `https://roknowscars.com/` needs fewer modules at the same scale.

The QR files, Open Graph, Twitter, canonical, and vCard URL values use `https://roknowscars.com/`. The command used to build the current QR files, with [segno](https://pypi.org/project/segno/) 1.6.6:

```
python -c "import segno; qr=segno.make_qr('https://roknowscars.com/', error='H'); qr.save('qr.svg', scale=27, border=4, dark='#0A1B2B', light='#FFFFFF'); qr.save('qr.png', scale=27, border=4, dark='#0A1B2B', light='#FFFFFF')"
```

## Custom domain

The custom domain is `roknowscars.com`. GitHub Pages reads the repository-root `CNAME` file, which should contain only `roknowscars.com` with no `https://`. Point the domain's DNS at GitHub Pages in IONOS.
