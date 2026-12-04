# Ro Knows Cars

A one-page link-in-bio site for Ro Murphy, Sales / Vehicle Exchange Coordinator at Whaling City Ford in New London, CT. This is a small favor site for Ro.

Live site: https://weeumson.github.io/roknowscars/

## Edit the page

The site is a single `index.html` plus images in the repository root.

- Copy and links: edit `index.html`. Keep Ro's wording as he wrote it unless he asks for a change.
- Photo: replace `ro-photo.jpg`. If the crop for social previews should change, also update `og-image.jpg` (1200x630).
- Badge and icons: `badge.png` is a circular crop from the photo. Rebuild `favicon.ico`, `favicon.png`, and `apple-touch-icon.png` from it if the badge changes.

Push to `main` to publish. GitHub Pages serves the root of that branch (or the Pages workflow in `.github/workflows/pages.yml` if Actions is used as the source).

## Custom domain

A custom domain can be added later. Put a `CNAME` file in the repository root with the domain on one line, with no `https://`, then point the domain's DNS at GitHub Pages.
