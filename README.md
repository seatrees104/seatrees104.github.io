Academic homepage of Jiawen Lu, built with Jekyll.

## Local preview

```sh
bundle install
bundle exec jekyll serve
```

Visit http://localhost:4000. Build with `bundle exec jekyll build`.

## Content

- `_config.yml`: name, affiliation, profile photo, and optional links.
- `_data/navigation.yml`: Home, Publications, CV.
- `index.html`: biography, news, selected publications.
- `_publications/`: shared paper metadata and BibTeX; set `order` for display order and `selected: true` for Home.
- `_includes/publication.html`: shared publication rendering.
- `_pages/cv.md`: education and contact information.
- `assets/bibtex/`: downloadable BibTeX files.
- `images/profile.webp`: profile photograph.

Push to `main` to deploy through GitHub Actions. Add verified paper/DOI metadata and CV PDF when available.
