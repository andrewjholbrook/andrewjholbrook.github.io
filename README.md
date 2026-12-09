# Holbrook Lab website

Served by GitHub Pages at https://andrewjholbrook.github.io.

## Where things live

| To change | Edit |
|---|---|
| Publications (complete list and research-area lists) | `_data/publications.yml` |
| Research areas: names, blurbs, illustrations | `_data/areas.yml` |
| Group members and alumni | `_data/group.yml` |
| Home page text | `index.html` |
| Navigation and footer | `_layouts/default.html` |
| Icon row (Scholar, arXiv, ORCID, GitHub, ResearchGate, LinkedIn) | `_includes/icons.html` |
| Colors and layout | `css/main.css` |

To add a paper, add one entry to `_data/publications.yml` (newest first within
its kind) and list its research areas under `areas`. It then appears in the
complete list and in each of those areas automatically.

To add a headshot, put a square image in `images/group/` and add
`photo: /images/group/name.jpg` to that person in `_data/group.yml`.

Preview locally with `jekyll serve`.
