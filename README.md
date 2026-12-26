# Millz Zhang — Personal website

A minimal academic homepage with a Markdown blog, built for GitHub Pages using Jekyll.

## Update the site

- Edit `index.html` for the homepage and its research/project/education sections.
- Edit `cv.html` for the CV.
- Edit `style.css` for styling.
- Write a new blog post using the Markdown template in `_drafts/post-template.md`.

## Publish a blog post

Create a file in `_posts` with a date and slug in its filename, e.g.
`_posts/2026-12-26-my-first-note.md`. Add YAML front matter:

```markdown
---
title: "My first note"
description: "A short summary."
---

Your article in Markdown.
```

GitHub Pages builds the post automatically and shows it in the blog listing.
Drafts in `_drafts` do not appear publicly. Keep any private or sensitive draft outside the public repository.

## Deploy

Use a public repository named `millzapku.github.io`, with GitHub Pages publishing from the root of the main branch. GitHub Pages will build Jekyll automatically. The user site is served at https://millzapku.github.io/.
