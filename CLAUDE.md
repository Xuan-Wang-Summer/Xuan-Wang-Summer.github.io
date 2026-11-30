# Notes for AI coding assistants

This is Xuan Wang's personal academic site: a Jekyll site on the al-folio v1.x starter. `README.md` has the
full map of where content lives; read it first.

- Content is in `_pages/`, `_posts/`, `_news/`, `_bibliography/papers.bib` and `_data/*.yml`.
- Layouts, includes and styles are owned by gems (`al_folio_core` and friends), not by this repository.
  To change one, add a file with the same path here; do not vendor the whole theme.
  `_includes/news.liquid`, `_includes/header.liquid`, `_layouts/about.liquid` and `_pages/cv.html` are
  intentional local files.
- Titles and headings use title case ("Selected Publications", "About").
- Do not change `Gemfile`, `Gemfile.lock`, `package.json`, `package-lock.json`, `requirements.txt` or
  `.github/workflows/deploy.yml` unless the task is a theme upgrade.
- Keep `baseurl:` empty in `_config.yml`. Never commit to the `gh-pages` branch; the deploy action owns it.
- Preview with `docker compose up` (http://localhost:8080). There is no other test suite.
- Do not publish a phone number, GPA, or papers that are under review on the site unless Xuan asks for it.
