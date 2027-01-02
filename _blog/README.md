# Writing a post

Add a `.md` file to this folder. Start it with this block:

```
---
title: My first post
date: 2027-01-15
---

The first paragraph is also the summary shown on the blog page.

## A section header

More text, with [a link](https://example.com).

![what the picture shows](/assets/images/my-picture.jpg)
```

- The block is required: a file without it is not turned into a post.
- `title` and `date` are what the blog page shows. Newest posts come first.
- Add `published: false` to the block to keep a post hidden until it is ready.
- The file name is only used for the web address: `my-first-post.md` becomes
  `/blog/my-first-post/`.

Push it and the blog page updates itself. This file is not published.
