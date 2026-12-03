# Rust Diaries

A single-page static Rust journal, powered by GitHub Pages and Jekyll. The sample article is a starter, not a record of your personal experience. Edit it before publishing.

## Deploy

1. Create an empty public GitHub repository named `rust-diaries` (no generated README).
2. Open the extracted folder in VS Code. Make sure `index.html`, `_config.yml`, `_articles`, and `assets` are at the repository root, not inside another nested folder.
3. In the terminal, run the commands below, replacing `YOUR_USERNAME`:

```bash
git init
git add .
git commit -m "Launch Rust Diaries"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/rust-diaries.git
git push -u origin main
```

4. In the GitHub repository: Settings → Pages → Build and deployment → Source: Deploy from a branch → main → / (root) → Save.
5. Check the Actions tab for the deployment result. When successful, Settings → Pages shows the live URL. It will normally be `https://YOUR_USERNAME.github.io/rust-diaries/`.

## Publish a new entry

Create a new Markdown file in `_articles`. Use a unique date-prefixed filename, for example `2026-12-04-variables-and-types.md`. Keep the filename stable so the shared link stays valid.

```markdown
---
title: "Variables, Types and Mutability"
lesson: "02"
published: 2026-12-04
description: "Learning how Rust stores and types values."
tags: [fundamentals, variables]
---

## What I learned

Write your article here.
```

Then run:

```bash
git add _articles/
git commit -m "Publish Rust lesson 02"
git push
```

The single page rebuilds automatically. Entries sort newest first by `published`. Search checks titles, summaries, dates and tags. Click an entry to read it; copy its article link to share a URL that opens the entry. All articles stay on the same page.

## Notes

- Jekyll needs to process the Liquid templates; opening index.html directly or using a plain static Live Server will not show the built website. You can preview the deployed GitHub Pages URL.
- Do not put private information in this public repository.
- All articles load on a single page; as the archive gets large, separate article pages or pagination may improve performance and SEO.
- Article names should be unique and stable. The public URL uses the filename as its anchor.
