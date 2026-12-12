Since including the Gemfile makes the workflow cranky, I've added it to .gitignore.

These are the contents of my latest Gemfile for the dev container:

```ruby
source "https://rubygems.org"

gem 'github-pages', group: :jekyll_plugins
gem 'jekyll-feed'
```
## Tags

Each tag used in a post has a landing page in `tags/` (for example `tags/careers.md`) that uses the `tag` layout. When you use a new tag, add a page for it:

```yaml
---
layout: tag
tag: my-new-tag
title: "Human-Friendly Title"
description: "One or two sentences for search results."
permalink: /tags/my-new-tag/
---
A short intro for the tag page.
```

Until a tag has a page, its posts still show up in an anchored section at the bottom of `/tags/`. Keep tags lowercase and hyphenated, and reuse existing tags where you can.

## Images

GitHub Pages can't run image plugins, so `scripts/images.py` (needs `pip install pillow pyyaml`) does the work by hand. After adding or changing images:

```sh
python scripts/images.py update   # sizes in _data/images.yml, 600px card thumbnails, width/height on Markdown images
python scripts/images.py check    # flags images over 300 KB, missing image_alt, stale data
```

- Give every post with an `image:` an `image_alt:` too.
- Keep images under 300 KB. Save photos and gradient-heavy graphics as JPEG (quality 80-85); keep PNG for screenshots and flat graphics.
- Size images to how they're shown: 1200x630 for featured images, at most 1000px wide for images in a post.
- If an image has to be bigger, add it with a reason to `SIZE_EXCEPTIONS` in the script.
