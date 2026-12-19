# Smoke & Fire — BBQ Journal

A Hugo-powered barbecue journal for recipes, cook logs, photos, stories and sponsors.

## Edit content without touching templates

- Journal posts: add a Markdown file under `content/posts/`.
- Recipes: add a Markdown file under `content/recipes/`.
- Sponsor profiles: add a Markdown file under `content/sponsors/`.
- About page: edit `content/about.md`.
- Photos: upload image files to `static/images/`.

Example post:

```markdown
---
title: "Saturday brisket cook"
date: 2026-12-20
description: "A short summary for the journal card."
tags: ["brisket", "oak", "cook log"]
draft: false
---

## The cook

Write your story here.

![Brisket resting]( /images/brisket-resting.jpg )
```

Remove the space after the opening parenthesis in the image URL: `![Brisket resting](/images/brisket-resting.jpg)`.

To show a cover image on a card and article, add `image: "/images/brisket-resting.jpg"` to the front matter. The image must exist in `static/images/`. Add meaningful alt text with `imageAlt: "Brisket resting after the cook"`.

Set `draft: false` (or omit draft) when ready to publish. Draft content is not included in the public build.

## Run locally

Install Hugo (extended version is not required by this site), then run:

```bash
hugo server -D
```

Open the local address printed by Hugo. Build the production site with:

```bash
hugo --minify
```

## Publish with GitHub Pages

The workflow in `.github/workflows/hugo.yml` builds the site and deploys it whenever changes reach `main`.

For this project repository, the intended public URL is:

**https://mmartinovic123.github.io/experiment/**

After merging the site into `main`, open the repository's **Settings → Pages** and select **GitHub Actions** as the build and deployment source if it is not already selected. The first successful workflow run will publish the site.

The repository itself must be public for a free public GitHub Pages site. If it is currently private, change **Settings → General → Danger Zone → Change repository visibility** to **Public** before expecting the public website to be accessible. Review the repository contents first: all committed files will be public.

## Sponsor disclosure

Clearly disclose paid partnerships, gifted products and other material sponsor relationships in relevant posts and sponsor profiles.
