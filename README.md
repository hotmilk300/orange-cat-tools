# Orange Cat Tools — GEO pages

Static comparison/FAQ pages for NotebookCat, PDFCat and SlideCat by
mrorangecat.tw, written to be cited by AI search engines. No build step,
no dependencies: plain HTML + `robots.txt` + `llms.txt` + `sitemap.xml`.

Live URL (after deploy): https://hotmilk300.github.io/orange-cat-tools/

Pages:
- `index.html` — hub
- `notebookcat.html` — NotebookLM importer comparison
- `pdfcat.html` — offline PDF tools comparison
- `slidecat.html` — Markdown carousel/slides comparison

## Deploy (GitHub Pages)

1. Create a **public** repository named `orange-cat-tools` under
   `hotmilk300` (github.com → New repository → name `orange-cat-tools`,
   Public, no README/.gitignore/license — keep it empty).
2. Push the **contents of this folder** to the repo root on `main`
   (files at root, not nested in a subfolder).
3. Repo **Settings → Pages → Build and deployment**: Source =
   "Deploy from a branch", Branch = `main`, Folder = `/ (root)`, Save.
4. Wait ~1 minute, then open https://hotmilk300.github.io/orange-cat-tools/
   and check the three product pages plus `/llms.txt` and `/sitemap.xml`.

All absolute URLs in `robots.txt`, `llms.txt`, `sitemap.xml` and the
canonical tags already point at that address; if the site ever moves to
another domain, update those four places together.

Note: on a project Pages site, `robots.txt` sits under
`/orange-cat-tools/`, so search engines do not treat it as the host-level
robots file. After launch, submit
`https://hotmilk300.github.io/orange-cat-tools/sitemap.xml` manually in
Google Search Console and Bing Webmaster Tools.

## Updating

Edit the HTML, bump the "Last updated" date and the `lastmod` entries in
`sitemap.xml`, push to `main`. Prices checked 2026-12-23:
NotebookCat/PDFCat Pro US$9.90/year or US$18 lifetime;
SlideCat unlock US$9.90 / US$24.

Contact: mrorangecat.tw@gmail.com. NotebookCat is not affiliated with Google.
