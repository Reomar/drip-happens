# Drip Happens menu

A menu-only GitHub Pages site for `menu.dhspecialitycoffee.com`. It displays responsive images generated from `menu.pdf` with no surrounding interface. The first pages load immediately and later pages load as visitors scroll. Visitors can use browser zoom, and the unchanged PDF is available as a fallback.

## Preview

Run `python3 -m http.server 8000` in this directory and open `http://localhost:8000`.

## Update the menu

Replace `menu.pdf` with the new PDF, then regenerate the page images and the social-sharing cover:

```sh
python3 scripts/generate-pages.py
swift scripts/create-og.swift menu.pdf og.jpg
```

The page generator requires Python 3, Poppler's `pdfinfo` and `pdftoppm`, and `cwebp`. It creates 1000px and 2000px images for every page, updates `index.html`, and versions the image paths, PDF links, and sharing image URL using the PDF's SHA-256 hash. Preview the result, check its text and pages, and commit the new `menu.pdf`, `index.html`, page images, and `og.jpg`. After verifying a new menu, remove any old versioned page directories no longer in use.

The sharing image is a full-bleed crop from the top of the first PDF page; review it after replacing the menu.

## Hosting

Publish the repository root from `main` using GitHub Pages. `CNAME` specifies `menu.dhspecialitycoffee.com`. In Cloudflare, a DNS-only CNAME for `menu` should point to `reomar.github.io`.
