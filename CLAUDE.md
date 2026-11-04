# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal website (northway.hu): a collection of commands, templates, summary pages and how-to articles. It is a static site built with [Zensical](https://zensical.org/docs/), configured in `zensical.toml`. Content is Markdown under `docs/`. There is no application code, and no test or lint tooling.

## Commands

Zensical runs from a local virtual environment (`.venv/`, gitignored):

```bash
source .venv/bin/activate

zensical serve --dev-addr 10.1.0.2:8000   # local preview; the address is specific to the author's machine
zensical build --clean                    # same build as CI, outputs to site/ (gitignored)
pip install --upgrade --force-reinstall zensical   # upgrade Zensical
```

## Deployment

Every push to `main` deploys to production. `.github/workflows/docs.yml` runs `zensical build --clean` and publishes `site/` to GitHub Pages. CI installs the latest Zensical because the version is not pinned anywhere, so a build can change after an upstream release even when the repo has not.

## Content structure

- **Navigation is implicit.** `nav` is commented out in `zensical.toml`, so the directory layout under `docs/` determines the site navigation. Adding or moving a file changes the nav and the page URL.
- **Page frontmatter:** how-to pages set a Lucide `icon` and a list of `tags`, followed by a single `#` title. Follow this pattern for new pages:

  ```yaml
  ---
  icon: lucide/shredder

  tags:
    - linux
    - shred
  ---
  ```

- **Icons in Markdown** use the shortcode form, such as `:lucide-square-check-big:` or `:simple-deutschetelekom:{ .deutschetelekom }`. The `.deutschetelekom` class, like other custom styles, lives in `docs/stylesheets/extra.css`, which is registered through `extra_css` in `zensical.toml`.
