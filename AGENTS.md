# Repository Guidelines

## Project Structure & Module Organization

This repository is a Jekyll-powered GitHub Pages blog. Write posts in `_posts/` using the filename pattern `YYYY-MM-DD-title.md`; include valid YAML front matter such as `layout`, `title`, `date`, `author`, `header-img`, and `tags`. Page shells live in `_layouts/`, reusable fragments in `_includes/`, and site-wide settings in `_config.yml`. Static assets are organized by type: `less/` contains editable stylesheets, `css/` contains generated and vendor CSS, `js/` contains theme and vendor scripts, and `img/`, `fonts/`, and `pwa/` hold published assets. `sw.js` and `pwa/manifest.json` support the PWA.

## Build, Test, and Development Commands

- `npm install` installs the legacy Grunt toolchain declared in `package.json`.
- `npx grunt` runs the default asset build: minifies the configured JavaScript, compiles Less, and adds banners.
- `jekyll serve --watch` builds the site into `_site/` and serves it locally; use this to preview content and templates.
- `npm run py3view` serves an already-generated `_site/` directory on port 8020 with Python 3.

There is no automated test suite. Before submitting changes, run the relevant build command and manually check edited posts, navigation, syntax highlighting, and responsive layout in a local browser.

## Coding Style & Naming Conventions

Preserve the style of the file being edited. Use two spaces for YAML and Liquid indentation; keep Markdown concise, use ATX headings, and fence code blocks with a language identifier. Keep posts UTF-8 and date-prefixed as above. Add images under `img/` with descriptive lowercase, hyphen-separated names (for example, `post-bg-docker.jpg`). Edit `.less` sources rather than generated CSS when changing theme styles, then regenerate the matching output.

## Commit & Pull Request Guidelines

Recent history uses short imperative prefixes such as `add`, `edit`, and `Delete`; follow the same convention, e.g. `add Docker troubleshooting post` or `edit post image path`. Keep each commit focused. Pull requests should describe the reader-visible change, link a related issue when applicable, list verification performed, and include screenshots for layout or visual changes. Do not commit `_site/`, `node_modules/`, credentials, or analytics/comment-service secrets.
