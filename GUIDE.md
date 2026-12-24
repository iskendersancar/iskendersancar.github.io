# Guide to updating the site

Site: https://iskendersancar.github.io
Files: https://github.com/iskendersancar/iskendersancar.github.io (`master` branch)

## Set up RStudio once

1. Install [Git](https://git-scm.com/downloads) and [Quarto](https://quarto.org/docs/get-started/), then restart RStudio.
2. Choose **File → New Project → Version Control → Git** and paste this address: `https://github.com/iskendersancar/iskendersancar.github.io`
3. In the **Git** tab, check that the branch is `master`. If it says `quarto-site`, click it and choose `master`.

## Every time you update

1. In the **Git** tab, press **Pull**.
2. Edit the file and save it.
3. Type `quarto preview` in the **Terminal** tab to see the result in your browser. Press Ctrl+C to stop it.
4. Press **Commit**, tick the files, write a short note and press **Commit** again.
5. Press **Push**. The site updates by itself within a few minutes.

Everything you push to `master` appears on the public site.

## What to update, most important first

### Step 1. Your ORCID iD: `_quarto.yml`

This one line, at the top of the file, fills in the citation numbers on the Research page. They show dashes (–) until you fill it in.

```yaml
orcid: "0000-0000-0000-0000"
```

Keep the hyphens. You never type the numbers yourself:

1. Someone opens your page.
2. The page asks [OpenAlex](https://openalex.org), a free index of research, for the profile with your ORCID iD.
3. The page shows the citations, h-index, i10-index and number of works OpenAlex has at that moment.

So the numbers follow OpenAlex without a push from you. They usually differ from Google Scholar, which counts different sources and has no official way for a website to read its numbers.

If you still see dashes, OpenAlex has no profile linked to your ORCID iD yet. Check that your publications are listed on your public ORCID record. If a publication is missing or belongs to someone else, ask OpenAlex to correct your profile.

### Step 2. Your profile links: two files

GitHub and the CV are ready. The other links go to each service's general home page for now. Change the address in both files.

- `index.qmd`: the icons on the home page
- `_quarto.yml`: the icons in the footer

In `index.qmd`, change the `href:` line:

```yaml
    - text: '<i class="bi bi-linkedin"></i>'
      aria-label: LinkedIn
      href: https://www.linkedin.com/in/YOUR-USERNAME
```

In `_quarto.yml`, change the address inside the quotation marks:

```html
<a href="https://www.linkedin.com/in/YOUR-USERNAME" aria-label="LinkedIn"><i class="bi bi-linkedin"></i></a>
```

If you don't use a service, delete its three lines in `index.qmd` and its one line in `_quarto.yml`.

### Step 3. Your publications: `publications.yml`

The seven entries there are samples. Replace them all with your own.

```yaml
- type: article
  title: "Title of the article"
  author: "Sancar, I. V., & Surname, A."
  year: "2026"
  venue: "Journal name"
  number: "12(3), 45–67"
  doi: "10.1234/abcd"
  summary: "The main finding in one short sentence."
  view: "https://doi.org/..."
  pdf: "https://..."
  code: "https://..."
  rg: "https://www.researchgate.net/publication/..."
  scholar: "https://scholar.google.com/..."
```

- `type` decides which heading the entry goes under: `article`, `conference`, `review`, `working`, `commentary` or `chapter`.
- Always write your name as `Sancar, I. V.`, because the orange underline looks for exactly that.
- `doi` is the DOI only, without `https://doi.org/`. It adds the DOI link and the round citation badge. The badge gets its number from OpenAlex each time the page opens, and shows a dash (–) if OpenAlex doesn't know the DOI.
- `summary` is the sentence in italics under the entry.
- `view`, `pdf`, `code`, `rg` (ResearchGate) and `scholar` each add a button. `page` adds a Summary button that links to a page of your own about the paper.
- The Cite button builds the APA and BibTeX versions from these lines by itself.
- Only `type`, `title`, `author`, `year` and `venue` are required. Delete any other line you don't need.
- Entries appear in the order they have in the file, so put the newest first.
- If you have nothing of a certain type, open `research.qmd` and delete that heading and the two lines below it that start with `:::`. Near the top of the same file, also delete the four lines for that type, starting with `- id:`.

### Step 4. Your projects: `projects.yml`

Both entries are samples.

```yaml
- path: https://the-project-page
  image: images/funder-logo.png
  title: "Name of the project"
  author: "Sancar, I. V. (PI)"
  subtitle: "Funder"
  description: "The aim of the project in one sentence."
  funding: "€100,000"
  started: "2026"
  ended: "2028"
```

Put the logo in the `images/` folder. The Software section at the bottom of the page is in `projects.qmd`.

### Step 5. News: `news/`

The folders `news/sample-paper` and `news/sample-talk` are samples, so delete both. For a new item, create a folder in `news/` (for example `news/2027-01-new-paper`) and put an `index.qmd` file in it:

```yaml
---
title: "Title of the item"
description: "One or two sentences for the card."
date: 2027-01-15
categories: [paper]
image: picture.png
image-alt: "What the picture shows"
---

The full text of the item.
```

Put the picture in the same folder. The item appears on the News page and the home page by itself.

### Step 6. Review the texts

- `index.qmd`: your intro on the home page is the paragraph under `::: {#intro}`.
- `research.qmd`: your longer bio is the `description:` line at the top.

## Where things are

| What | File |
|---|---|
| Home page heading and the affiliation line below it | `index.qmd`, `title:` and `subtitle:` |
| Photo | `images/profile.jpg` |
| CV address (ETIS) | `index.qmd`, `_quarto.yml` |
| Menu and footer | `_quarto.yml` |
| Colours and fonts | `theme.scss` |

## If something goes wrong

- **The site did not update.** Look at the [Actions page](https://github.com/iskendersancar/iskendersancar.github.io/actions). A green tick on the top "Publish site" row means it was published, so refresh your browser. Red means it failed. Open the row: if **build** is red, there is usually a typing error in one of the files. If only **deploy** is red, press **Re-run jobs → Re-run failed jobs**.
- **The most common error** is shifted spaces or an unclosed quotation mark in a `.yml` file. Keep the spaces at the start of each line as they are in the examples.
- **The push was rejected.** Press **Pull** first, then **Push** again.
- **The site looks broken after a push.** Check that **Source** is set to **GitHub Actions** in [the Pages settings](https://github.com/iskendersancar/iskendersancar.github.io/settings/pages).
- **GitHub asks for a password.** It needs a token instead. In the R console, create one with `usethis::create_github_token()` and save it with `gitcreds::gitcreds_set()`. If the packages are missing, run `install.packages(c("usethis", "gitcreds"))` first.
