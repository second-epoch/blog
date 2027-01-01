# Second Epoch — Blog

A Jekyll blog using the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme, published with GitHub Pages at https://second-epoch.github.io/blog/

The site is built and deployed by the GitHub Actions workflow in `.github/workflows/pages-deploy.yml` (Chirpy needs plugins that GitHub's native Pages build doesn't support, so Actions builds it instead).

## Writing a new post

Add a file to `_posts/` named `YYYY-MM-DD-title.md`:

```markdown
---
title: "Your title"
date: YYYY-MM-DD 09:00:00 +0000
categories: [Top Category, Sub Category]
tags: [tag1, tag2]
---

Your content here, in Markdown.
```

Push to `main` and the Actions workflow rebuilds and redeploys the site automatically within a minute or two (check progress under the repo's "Actions" tab).

## Local preview (optional)

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/blog/

Note: this needs Ruby 3.0+; check with `ruby -v` before running.
