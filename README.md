# Holbrook Lab website

Served by GitHub Pages at https://andrewjholbrook.github.io.

## Where things live

| To change | Edit |
|---|---|
| Publications (complete list, research-area lists, software cards) | `_data/publications.yml` |
| Research areas: names, blurbs, illustrations | `_data/areas.yml` |
| Research page introduction | `research.html` |
| Software packages: names, descriptions, links | `_data/software.yml` |
| Group members and alumni | `_data/group.yml` |
| Home page text | `index.html` |
| Funder logos on the home page | `_data/funders.yml` and `images/funders/` |
| Navigation and footer | `_layouts/default.html` |
| Icon row (Scholar, arXiv, ORCID, GitHub, ResearchGate, LinkedIn) | `_includes/icons.html` |
| Colors and layout | `css/main.css` |

To add a paper, add one entry to `_data/publications.yml` (newest first within
its kind) and list its research areas under `areas`. It then appears in the
complete list and in each of those areas automatically. To show it on a
software card as well, add `software: [id]` with ids from `_data/software.yml`.

A preprint version is given by its identifier and shows as a symbol next to
the paper, for published papers too: `arxiv: "2306.15841"` for arXiv, or
`biorxiv:` / `medrxiv:` with the DOI. medRxiv has no symbol in the icon set,
so it shows as a small "medRxiv" tag. A preprint needs no `venue` or `url`,
because its title links to the preprint. When it is published, change its
`kind`, add `venue` and `url`, and keep the identifier so the symbol stays.

A book chapter takes `book_url`, the book's page at its publisher. The book
title next to the chapter links to it. In the complete list the link is part
of the chapter's `cite` text, so put the same address there.

Research illustrations are 900 by 600 pixel (3:2) images in `images/research/`.

To add a headshot, put a square image in `images/group/` and add
`photo: /images/group/name.jpg` to that person in `_data/group.yml`.

The Talks (`slides.html`) and Teaching (`teaching.html`) pages are kept but
are not linked from the menu. To bring them back, add their links to the
`<nav>` list in `_layouts/default.html`.

The stylesheet link in `_layouts/default.html` carries a `?v=` stamp that
changes with every build. It makes browsers fetch the current `css/main.css`
whenever the pages change, instead of pairing new pages with a saved copy of
the old styles. After an update, a normal reload shows the new version.

Preview locally with `jekyll serve`.
