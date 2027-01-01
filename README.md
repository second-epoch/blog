# Second Epoch — Blog

A Jekyll blog published with GitHub Pages at https://second-epoch.github.io/blog/

## Writing a new post

Add a file to `_posts/` named `YYYY-MM-DD-title.md`:

```markdown
---
layout: post
title: "Your title"
date: YYYY-MM-DD 09:00:00 +0000
categories: misc
---

Your content here, in Markdown.
```

Push to `main` and GitHub Pages rebuilds the site automatically within a minute or two.

## Local preview (optional)

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/blog/
