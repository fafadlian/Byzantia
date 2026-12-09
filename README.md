# Encyclopaedia Byzantina

A fully illustrated encyclopaedia article about **Byzantia**
(*Foederatio Byzantina*) — an invented country in an alternate present — with
companion articles on its largest city, Constantinopolis, on education, on the Byzantine Armed Forces,
and on the Crown of Anatolia Commonwealth and its three principalities, built as a
worldbuilding project. Nothing here describes a real state.

The site is deliberately plain: eight hand-built HTML files and a folder of images.
No framework, no build step at deploy time, no JavaScript, no external requests —
no CDN, no web fonts, no analytics. It works offline and from any directory.

## Deploying to GitHub Pages

1. Create a repository. Name it `<username>.github.io` to serve the site at the bare
   domain, or anything else (`byzantia`, say) to serve it at
   `https://<username>.github.io/byzantia/`. Every path in the pages is relative, so
   both work without changes.
2. Push the **contents** of this folder, so that `index.html` sits at the repository
   root:

   ```bash
   git init -b main
   git add .
   git commit -m "Encyclopaedia Byzantina"
   git remote add origin git@github.com:<username>/<repo>.git
   git push -u origin main
   ```

3. In the repository, go to **Settings → Pages**, set the source to *Deploy from a
   branch*, branch `main`, folder `/ (root)`, and save. The first build takes a
   minute or two.

Pages on a private repository needs a paid plan; a public repository is free.

## What is in here

| Path | What it is |
| --- | --- |
| `index.html` | The main article, Byzantia, about 21,200 words, with its stylesheet inline |
| `constantinopolis.html` | Constantinopolis, the largest city (long article) |
| `education-in-byzantia.html` | Education in Byzantia, schools to universities (long article) |
| `byzantine-armed-forces.html` | The Byzantine Armed Forces (long article) |
| `crown-of-anatolia.html` | The Crown of Anatolia Commonwealth (short article) |
| `principality-of-adana.html` | The Principality of Adana (short article) |
| `principality-of-armenia.html` | The Principality of Armenia (short article) |
| `principality-of-east-antalya.html` | The Principality of East Antalya (short article) |
| `assets/` | 91 images: thirteen maps, three charts, one diagram, five flags, five coats of arms, fourteen military flags and emblems, fifty photographs |
| `404.html` | Served by GitHub Pages for unknown paths |
| `favicon.svg` | The dome mark |
| `.nojekyll` | Tells Pages to serve the files as they are, without running Jekyll |

Total size is about 9.3 MB.

## Notes

- The layout follows the conventions of a general-reference encyclopaedia —
  infobox, table of contents, floated thumbnails, footnotes — because that flatness
  is the point of the exercise. The masthead, the mark and the name are the
  project's own.
- The photographs are generated images. The maps are drawn from real administrative
  boundaries and real climate, relief and ecoregion data, reprojected onto the
  country's invented borders.
- The article's substance comes from a canon of thirty-one reference files kept
  outside this repository. Where that canon is silent the article says nothing, and
  figures it marks as estimates are given as estimates.
