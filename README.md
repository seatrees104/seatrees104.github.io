This repository hosts the academic homepage of Jiawen Lu.

A minimal, collection-based Jekyll academic website, inspired by AcademicPages and the clean academic layout of https://luoxd1996.github.io/. No demo biographies or publications are included.

## Local preview

Install Ruby 3.3 or later and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Visit http://localhost:4000. Build without serving with `bundle exec jekyll build`.

## Content

- `_config.yml`: identity, optional verified profile links, and photo settings.
- `_data/navigation.yml`: navigation.
- `index.html`: Home biography, interests, and news.
- `_pages/`: Publications, Research, CV, and Contact.
- `_publications/2026-pmcl.md`: PMCL metadata and BibTeX; add one Markdown file per new paper using this file as a template. Set `selected: true` to feature a paper on Home. Add only verified DOI/Paper URLs.
- `_includes/project.html`: PMCL project summary, based on its public README.
- `assets/css/main.css`: responsive styles.
- `assets/bibtex/`: downloadable citations. Set each publication’s `bibfile` to its downloadable citation path.
- `images/profile.jpg`: optional real photograph (not included). Set `author.photo` only after adding it.
- `assets/images/`: future public project figures.

## Deployment

GitHub Pages uses GitHub Actions. Push to `main` to build and deploy through `.github/workflows/pages.yml`.

## Details to complete

Verified affiliation, education/employment, academic email, Google Scholar, ORCID, CV PDF, and a real photograph. Final Springer metadata remains unset until verified.
