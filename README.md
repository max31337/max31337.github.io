# Mark Anthony Navarro — Portfolio

A static portfolio, project archive, and engineering journal built with Jekyll and Tailwind CSS. The site is deployed to GitHub Pages at `https://max31337.github.io/`.

## Local preview

Requirements are Ruby with Bundler, plus Node.js and npm to rebuild the stylesheet.

```sh
npm ci
npm run build:css
bundle install
bundle exec jekyll serve --livereload
```

Open `http://localhost:4000`.

## Deploy

Push to `main` or run the Pages workflow manually. GitHub Actions compiles the stylesheet, builds the Jekyll site, and deploys it to GitHub Pages. The user site uses an empty `baseurl` so pages and assets resolve from the domain root.

## Customize

- Site metadata and contact links are in `_config.yml`.
- The homepage is `index.md` and project listings are in `projects/index.md`.
- Project case studies live under `projects/`.
- Blog posts live in `_posts/` with `YYYY-MM-DD-title.md` filenames.
- Shared layouts and navigation are in `_layouts/` and `_includes/`.
- Design tokens and site styles are in `assets/tailwind.input.css`. Run `npm run build:css` after changing them to update `assets/tailwind.css`.
