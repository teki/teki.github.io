# teki.one

Personal site about vintage computers, retro gaming and DIY electronics, served at <https://teki.one>.

## Structure

- Pages are Markdown files in the repo root (`vintage_computers.md`, `retro_gaming.md`, `diy.md`, one page per machine).
- Blog posts live in `_posts/` as `YYYY-MM-DD-title.md`.
- Site settings and the header menu are in `_config.yml`.

## Preview locally

Needs Ruby 3.x and Bundler.

```sh
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>.

## License

Content is licensed under CC BY 4.0 (see `LICENSE`).

## Publishing

Every push to `master` is built with Jekyll 4 and deployed to GitHub Pages by `.github/workflows/pages.yml`. Pull requests run the same build as a check, without deploying.

## Layout

The site uses its own layouts (`_layouts/`) and one stylesheet (`assets/css/site.css`), no theme. Add `wide: true` to a page's front matter for a wider content column, and wrap images in `<div class="gallery">` for a photo grid.

## Editing

Edit the Markdown files in VS Code (locally, or in the browser by pressing `.` on the GitHub repo page). Pages and posts get their layout automatically (`defaults` in `_config.yml`), so front matter only needs a `title` (and a `date` for posts). Put images in `assets/images/` and reference them as `/assets/images/name.jpg`.
