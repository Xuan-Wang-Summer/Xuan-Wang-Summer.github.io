# xuan-wang-summer.github.io

Source for <https://xuan-wang-summer.github.io>, built with the
[al-folio](https://github.com/alshedivat/al-folio) theme (v1.x starter, commit `e5f84cc`, November 2026).

You edit text files in this folder and push to `main`. GitHub then builds the site
(the "Deploy site" action, about five minutes) and publishes the result to the `gh-pages` branch.
Never edit `gh-pages` by hand.

## Publishing for the first time

This replaces the old Hugo site in the same repository, so the address stays the same.
The old site remains in the git history.

**1. Allow the build to publish.** On GitHub, open the repository, then
Settings → Actions → General → Workflow permissions → **Read and write permissions** → Save.

**2. Replace the repository contents and push.** In a terminal:

```bash
git clone https://github.com/xuan-wang-summer/xuan-wang-summer.github.io.git site-repo
cd site-repo
git rm -r -q .                          # removes the old site's files (they stay in history)
cp -R /path/to/this/folder/. .          # the trailing "/." also copies hidden folders such as .github
git add -A
git commit -m "Rebuild the site with al-folio"
git push origin main
```

**3. Wait for the build.** Open the Actions tab and wait for "Deploy site" to show a green check.
It creates the `gh-pages` branch.

**4. Point GitHub Pages at the built site.** Settings → Pages → Build and deployment →
Source: **Deploy from a branch** → Branch: **gh-pages**, folder **/ (root)** → Save.
After about a minute, reload the site with a hard refresh (Shift-Cmd-R on a Mac).

Between steps 2 and 4 the address may show the old site or an error page for a few minutes.

If "Deploy site" fails, open the failed run and read the first error in the "Install and Build" step;
it names the file and line. To go back to the old site: `git revert HEAD`, `git push`, and set
Pages back to branch `main`, folder `/docs`.

## Where things are

| To change                         | Edit                                                        |
| --------------------------------- | ----------------------------------------------------------- |
| Bio, photos, home page sections   | `_pages/about.md` (`profile: images:`), `assets/img/`       |
| News list on the home page        | one small file per item in `_news/`                         |
| Publications                      | `_bibliography/papers.bib`                                  |
| CV                                | `assets/pdf/cv.pdf`                                         |
| Blog posts, including photos      | `_posts/` (templates in `_drafts/`), `assets/img/posts/`    |
| Email and profile links           | `_data/socials.yml`                                         |
| Name, description, feature flags  | `_config.yml`                                               |
| Menu order                        | `nav_order` at the top of each file in `_pages/`            |

### Blog posts

Copy a template from `_drafts/` into `_posts/` and name it `YYYY-MM-DD-short-title.md`.
Files in `_drafts/` are never published. A post dated in the future is not published until that date.
`categories` and `tags` at the top of a post create their own listing pages; to show them as links at the
top of the blog page, add them to `display_categories` / `display_tags` in `_config.yml`.
To list recent posts on the home page, set `latest_posts: enabled: true` in `_pages/about.md`.

### Photos (photography, ceramics)

There is no separate gallery; photos are shared as blog posts.

1. Save the images in `assets/img/posts/`. Use a lower-case `.jpg` or `.png` extension (not `.JPG`), and
   export at about 2400 px on the long edge. The build makes smaller copies for the page automatically.
2. Copy `_drafts/template-photo-post.md` into `_posts/`, rename it, and point it at your images.
   Clicking a photo zooms it.

### Publications

Each paper is one BibTeX entry in `_bibliography/papers.bib`. Papers are grouped by year and, within a
year, shown in the order they appear in the file.

- `selected = {true}` also lists the paper under "Selected Publications" at the top of the Publications page.
- `abbr` is the venue badge on the left.
- Link buttons come from the fields `doi`, `arxiv` (identifier only), `html`, `pdf`, `code`, `slides`,
  `poster`, `video` and `website`.
- An asterisk after a last name (`Wang*, Xuan`) is shown as a superscript; say what it means in `annotation`.
- `note = {To appear}` adds a line under the venue.
- To link a co-author's name, add them to `_data/coauthors.yml`.

### News

Copy a file in `_news/`, change the `date` and the sentence. Only the month and year are displayed
(that is what `_includes/news.liquid` is for; delete that file to show full dates). The home page shows
the latest six; `/news/` shows all.

### CV

The CV is the PDF at `assets/pdf/cv.pdf`; replace that file to update it. The "CV" nav link (`/cv/`) opens it
directly. (A CV icon among the social links is available by uncommenting `cv_pdf` in `_data/socials.yml`.)
`_data/cv.yml` is kept in case you want the generated CV page back (see the comment in `_pages/cv.html`).

## Previewing on your computer

With [Docker](https://docs.docker.com/get-docker/) installed, run this inside your clone of the repository,
after the first commit (the preview script discards a `Gemfile.lock` that git is not tracking):

```bash
docker compose pull
docker compose up
```

Then open <http://localhost:8080>. Edits reload on save.

## Things that are easy to break

- Keep the line `baseurl:` in `_config.yml`, with nothing after it.
- Leave `Gemfile`, `Gemfile.lock`, `package.json`, `package-lock.json`, `requirements.txt` and
  `.github/workflows/deploy.yml` alone unless you are upgrading the theme.
- YAML files (`_config.yml`, `_data/*.yml`, the top of each page) are indentation-sensitive, and text that
  contains a colon followed by a space needs quotes.

## Differences from stock al-folio

Demo pages, posts, images and the project's own maintenance workflows were removed, and search is
turned off (`search_enabled` and `bib_search` in `_config.yml`). Added or changed:
`_pages/cv.html` (sends `/cv/` to the PDF), `_includes/news.liquid` (month-and-year news
dates), and the settings in `_config.yml`. Two files are copied from `al_folio_core` 1.0.15 and
edited; after a theme upgrade, re-copy them from the gem and re-apply the edits:
`_layouts/about.liquid` (home page: capitalized section headings, first name not bold, no empty
subtitle line, alternating profile photos from `profile: images:`) and `_includes/header.liquid`
(menu bar: first name not bold). The theme's layouts and styles come from the `al_folio_core`
gem; a file placed at the same path in this folder (for example `_includes/news.liquid`) overrides the
gem's copy. The full theme documentation is at <https://github.com/alshedivat/al-folio/tree/main/docs>.
