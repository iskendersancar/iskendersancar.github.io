# Personal academic website

Live site: https://iskendersancar.github.io

Built with [Quarto](https://quarto.org). No R or Python code is needed. For a step-by-step walkthrough of what to fill in, see [GUIDE.md](GUIDE.md).

## Which file to edit

| To change | Edit |
|---|---|
| Citation numbers (Research page): ORCID iD | the `orcid:` line at the top of `_quarto.yml` |
| Home page: heading, affiliation, intro text, photo, icon links | `index.qmd` |
| Publications (Research page) | `publications.yml` |
| Intro on the Research page | `research.qmd` |
| Projects | `projects.yml` |
| Software section on the Projects page | `projects.qmd` |
| News | `news/`, one folder per item with an `index.qmd` inside |
| CV link (ETIS) | `_quarto.yml` and `index.qmd` |
| Menu and social links in the footer | `_quarto.yml` |
| Colours and fonts | `theme.scss` |

You don't need to touch `templates/`. Quarto generates `_site/`, so don't edit it by hand.

## Working in RStudio

First-time setup:

1. Install [Git](https://git-scm.com/downloads) and [Quarto](https://quarto.org/docs/get-started/).
2. In RStudio: File → New Project → Version Control → Git. Address: `https://github.com/iskendersancar/iskendersancar.github.io`
3. In the Git tab at the top right, check that the branch is `master`.

Each time you work:

1. **Pull** brings the latest version from GitHub to your computer.
2. Edit a file and save it. Run `quarto preview` in the Terminal tab to see the result.
3. **Commit**: tick the files you changed and write a short note.
4. **Push** sends your changes to GitHub. The site updates by itself within a few minutes.

## Publishing

Every change to `master` is built and published by `.github/workflows/publish.yml`. In the repository's **Settings → Pages**, **Source** must be set to **GitHub Actions**.

## Colours

ETAG purple `#6638B6`, dark blue `#06357A` and yellow `#FFE97E` (only in the news images). Source: [Brandfetch](https://brandfetch.com/etag.ee), not ETAG's own guidelines.

Your name in the publication list is underlined in orange, and anything selected, active or pointed at turns orange, `#C94A00` (`$orange` in `theme.scss`).

## Licences

The text fonts (Petrona, Raleway) and the icon font (Academicons) are under the SIL Open Font License. Details are in `fonts/`. The R and Quarto logos come from Simple Icons (CC0).
