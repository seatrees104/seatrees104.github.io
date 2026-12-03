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

## Search indexing

- Homepage title: Jiawen Lu.
- `sitemap.xml` lists the three navigation pages and publication detail pages; `robots.txt` advertises the sitemap.
- `_includes/seo.html` renders canonical URLs, metadata and homepage WebSite/ProfilePage/Person structured data.
- For Google Search Console and Bing Webmaster Tools, add the URL-prefix site https://seatrees104.github.io/, choose HTML meta tag verification, and place the supplied content values in `verification.google` and `verification.bing` in `_config.yml`. After deployment, verify ownership, submit https://seatrees104.github.io/sitemap.xml, and request indexing of the homepage.
