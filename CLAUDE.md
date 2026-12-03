# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal website (northway.hu): a collection of commands, templates, summary pages and how-to articles. It is a static site built with [Zensical](https://zensical.org/docs/), configured in `zensical.toml`. Content is Markdown under `docs/`. There is no application code, and no test or lint tooling.

## Commands

Zensical runs from a local virtual environment (`.venv/`, gitignored):

```bash
source .venv/bin/activate

zensical serve --dev-addr 127.0.0.1:8000   # local preview
zensical build --clean                    # same build as CI, outputs to site/ (gitignored)
pip install --upgrade --force-reinstall zensical   # upgrade Zensical
```

## Deployment

Every push to `main` deploys to production. `.github/workflows/docs.yml` runs `zensical build --clean` and publishes `site/` to GitHub Pages. CI installs the latest Zensical because the version is not pinned anywhere, so a build can change after an upstream release even when the repo has not. The checkout uses `fetch-depth: 0` because the RSS plugin falls back to Git dates; a shallow clone would make posts look freshly updated after every push.

## Content structure

The site is a blog rooted at the home page, using the Zensical blog plugin (`blog_dir = "."` and `post_url_format = "{slug}"` in `zensical.toml`).

- **Posts** live in `docs/posts/`. The URL comes from the title slug, not the file path, so `# Systemd Timer` is served at `/systemd-timer/`. Changing a published title changes its URL, so set `slug` in the frontmatter to keep the old one.
- **Landing page:** `docs/index.md` has frontmatter only, so the home page shows just the post list, 5 posts per page (`pagination_per_page`).
- **Regular pages** live directly in `docs/`: `about.md`, `book-recommendations.md`, `tech-stack.md`, `privacy-policy.md`, `rss.md` (feed list) and `tags.md` (tag index). These must not become posts, and they take no `date` or `authors`.
- **Navigation is implicit.** `nav` is commented out in `zensical.toml`, so regular pages appear in the sidebar automatically. Posts do not.
- **Redirects:** when a published page moves, add its old path to `[project.plugins.redirects.redirect_maps]` in `zensical.toml`.
- **Post frontmatter:** set a Lucide `icon`, a one-sentence plain-text `description`, `date.created`, the `northway` author from `docs/.authors.yml` and a list of lowercase, hyphenated `tags`, followed by a single `#` title. Add `date.updated` when revising a post. Tags feed both the tag index and search. The `description` is the post's feed summary and its meta description; without it, the feed uses the raw Markdown intro, where icon shortcodes and card grids show up as code.

  ```yaml
  ---
  icon: lucide/shredder

  description: How to use the Linux shred command to overwrite and delete files.

  date:
    created: 2026-03-10

  authors:
    - northway

  tags:
    - linux
    - shred
  ---
  ```

- **Excerpts:** put `<!-- more -->` after a post's intro. Without it, the post list shows the whole post.
- **Feeds:** the RSS plugin publishes posts only (`match_path`), as `feed.xml`, `feed_updated.xml`, `feed.json` and `feed_updated.json`. If a filename changes in `feeds_filenames`, update the links in `docs/rss.md`, which are root-relative. The footer RSS icon (`project.extra.social`) links to `/rss/`.
- **Icons in Markdown** use the shortcode form, such as `:lucide-square-check-big:` or `:simple-deutschetelekom:{ .deutschetelekom }`. The `.deutschetelekom` class, like other custom styles, lives in `docs/stylesheets/extra.css`, which is registered through `extra_css` in `zensical.toml`.

## Privacy constraint

`docs/privacy-policy.md` names GitHub as the only third party that receives visitor data, so pages must not load anything from other hosts. Fonts are self-hosted (`font = false` in `zensical.toml`, `docs/stylesheets/fonts.css`, files in `docs/assets/fonts/`), and the author avatar is a local file.

The privacy plugin is a safety net: at build time it downloads external assets to `site/assets/external/` and rewrites references to them. It cannot catch URLs that scripts build at runtime, so still avoid external resources. Its cache is in `.cache/` (ignored by Git). The theme's own scripts reference unused tools such as a video player, so a local warning that `imasdk.googleapis.com/.../ima3.js` could not be retrieved is harmless.
