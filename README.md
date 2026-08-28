# Tim Pearce's personal website

Source for [teapearce.github.io](https://teapearce.github.io), built with Jekyll and hosted by GitHub Pages.

## Local preview

```bash
bundle install
bundle exec jekyll serve --config _config.yml,_config.dev.yml
```

The site is then available at <http://localhost:4000>.

## Updating content

### Add news

Edit `_pages/about.md`. Under `## News ##`, add the newest item at the top:

```markdown
- August 2026. Short update with a [link](https://example.com).
```

Move older entries inside the **Older news** details block when the visible list gets long.

### Add a publication

Edit `_pages/publications.md` and add the paper under the appropriate research heading:

```markdown
Paper Title
Author One, __T Pearce__, Author Three
__Venue 2026__
[Paper](https://example.com) | [Code](https://github.com/example)
```

Keep the title first and leave two spaces at the end of each line to preserve the line breaks.

### Add a blog post

Create `_posts/YYYY-MM-DD-short-name.md` with:

```markdown
---
title: "Post Title"
date: 2026-08-28
permalink: /blog/post-url/
---

Write the post here using Markdown.
```

The post appears automatically on `/blog/`. Do not change its permalink after publishing.
