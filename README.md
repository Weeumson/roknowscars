# Ro Knows Cars

A one-page link-in-bio site for Ro Murphy, Sales / Vehicle Exchange Coordinator at Whaling City Ford in New London, CT. This is a small favor site for Ro.

Live site: https://weeumson.github.io/roknowscars/

## Edit the page

The site is a single `index.html` plus images and a vCard in the repository root.

- Copy and links: edit `index.html`. Keep Ro's wording as he wrote it unless he asks for a change.
- Photo: replace `ro-photo.jpg`. If the crop for social previews should change, also update `og-image.jpg` (1200x630).
- Badge and icons: `badge.png` is a circular crop from the photo. Rebuild `favicon.ico`, `favicon.png`, and `apple-touch-icon.png` from it if the badge changes. The photo inside `ro-murphy.vcf` is a JPEG of that badge and should be rebuilt too.
- Contact card: `ro-murphy.vcf` is a vCard 3.0 file. The "Save my contact" button downloads it.

Push to `main` to publish. GitHub Pages serves the root of that branch (or the Pages workflow in `.github/workflows/pages.yml` if Actions is used as the source).

## QR code and share previews

`qr.svg` and `qr.png` (1215px, navy `#0A1B2B` on white, 4-module quiet zone, error correction H) encode the live URL. The footer "Share this page" control shows the SVG and downloads the PNG, which is the print-ready file for business cards.

If a custom domain is added later, regenerate the QR files and update the Open Graph, Twitter, canonical, and vCard URL values to the new absolute URL. The command used to build the current QR files, with [segno](https://pypi.org/project/segno/) 1.6.6:

```
python3 -m segno --error H --scale 27 --border 4 --dark '#0A1B2B' --light '#FFFFFF' -o qr.svg https://weeumson.github.io/roknowscars/
python3 -m segno --error H --scale 27 --border 4 --dark '#0A1B2B' --light '#FFFFFF' -o qr.png https://weeumson.github.io/roknowscars/
```

## Custom domain

A custom domain can be added later. Put a `CNAME` file in the repository root with the domain on one line, with no `https://`, then point the domain's DNS at GitHub Pages. DNS via IONOS comes later. After the domain is live, regenerate the QR files and share URLs as described above.
