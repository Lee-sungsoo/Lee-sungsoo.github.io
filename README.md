# lee-sungsoo.github.io

Personal academic site of Sungsoo Lee: <https://lee-sungsoo.github.io>.
Built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll). Everything
lives on one scrolling page (`_pages/about.md`): intro, publications, projects, CV.

## Editing site content

Edit the public site content directly in these files:

- `_bibliography/papers.bib`
- `_projects/*.md`
- `_data/education.yml`
- `_data/honors.yml`
- `_data/patents.yml`
- `_data/presentations.yml`

## Local build

```bash
bundle install
bundle exec jekyll build      # output in _site/
bundle exec jekyll serve      # http://localhost:4000
bash scripts/check_site.sh    # single page, no navbar menu (reads _site/, so build first)
```
