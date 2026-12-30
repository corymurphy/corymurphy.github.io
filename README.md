# Personal Website 

Thank you to [Maxime Bonhomme](https://bonhomme.lol/) for the design inspiration!

## Development

```shell
bundle exec jekyll serve
```

## Writing a post

Create `_posts/YYYY-MM-DD-some-title.md`:

````markdown
---
layout: post
title: some title
description: optional, one line shown under the title on the blog page
---

Write in Markdown. The layout adds the title and date.

1. indent code by three spaces to keep it inside a numbered step

   ```shell
   echo "hello"
   ```

2. the numbering continues
````

Unfinished posts can go in `_drafts/some-title.md` (no date in the filename).
They are not published, and `bundle exec jekyll serve --drafts` previews them.
