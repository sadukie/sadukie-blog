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
