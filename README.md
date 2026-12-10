# kaichengchen.github.io

Personal academic website of Kaicheng Chen, built on the [AcademicPages](https://github.com/academicpages/academicpages.github.io) template (a fork of [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes)). Hosted on GitHub Pages: pushing to `master` rebuilds the site automatically (about a minute).

## Where things live

| Content | File |
|---|---|
| Homepage bio + News | `_pages/about.md` (news items themselves: `_data/news.yml`) |
| Research papers | `_pages/research.md` |
| Teaching | `_pages/teaching.md` |
| CV page (embedded PDF) | `_pages/cv.md`; the PDF itself: `CV_Kaicheng.pdf` (repo root) |
| Photos | `_pages/photos.md`; image files: `images/photos/` |
| Navigation menu | `_data/navigation.yml` |
| Site settings / author / analytics | `_config.yml` |
| Paper PDFs | `papers/` |
| Talk slides & posters | `slides/` |
| Replication packages | `code-replication/` |
| Stata package (`xtregtfb`) | `statafile/` — keep this path: users install via `net from https://kaichengchen.github.io/statafile/` |
| Colors, fonts, custom components | `_sass/_variables.scss`, `_sass/_custom.scss` |
| Favicon / head snippets | `_includes/head/custom.html`; icons in `images/` |

## Common updates

**Add a news item** — edit `_data/news.yml`: copy a block to the TOP, set `date: "YYYY-MM"`, `icon`, `text` (markdown allowed), and optional `link` / `link_text`. Future dates automatically get an "Upcoming" badge. The homepage shows the 8 newest items; the rest collapse under "More news".

**Add a photo** — put the JPEG in `images/photos/` (photos are kept at original resolution and lazy-load), then add a `<figure class="photo">` block in `_pages/photos.md`.

**Add a paper** — copy a `<div class="paper">` card in `_pages/research.md`. Put PDFs in `papers/`, slides in `slides/`, replication archives in `code-replication/`.

**Update the CV** — replace `CV_Kaicheng.pdf` at the repo root, keeping the filename so existing links keep working.

## Analytics

The GoatCounter snippet lives in `_includes/analytics-providers/custom.html`. To activate it, register at <https://www.goatcounter.com> with the code **kaichengchen** (or edit the `data-goatcounter` URL to your own code).

## Notes

- Theme core files (`_layouts/`, most of `_includes/`, the `_sass/` partials, `assets/js/`) come from the template — avoid editing them. Put customizations in `_sass/_custom.scss` and `_includes/head/custom.html`.
- All images are served from this repo (no external image hosts).
- License: MIT (see `LICENSE`); keep the AcademicPages / Minimal Mistakes attribution in the footer.
