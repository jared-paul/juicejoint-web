# personal-site

Personal site built with [Hugo](https://gohugo.io/).

## Running locally

```bash
hugo server
```

Then open http://localhost:1313.

## Building

```bash
hugo --gc --minify
```

Output goes to `public/`.

## Structure

```
content/
  _index.md                  home page prose
  projects/
    <slug>/_index.md         a project — front matter drives the home page list
    <slug>/<post>.md         a post belonging to that project
layouts/
  baseof.html                html shell
  home.html                  home page
  projects/section.html      /projects/<slug>/
  projects/page.html         /projects/<slug>/<post>/
  _shortcodes/projects.html  {{< projects >}} — project list on the home page
  _markup/render-link.html   opens external links in a new tab
assets/css/styles.css        all styling
static/                      files served at the site root
```

## Adding a project

Create `content/projects/<slug>/_index.md`:

```yaml
---
title: "Name"
description: "Short line shown on the home page"
date: 2024-01-01
weight: 3
long_description: ""
color: "#10b981"
status: "active"
links:
  github: ""
  demo: ""
  website: ""
---
```

`weight` controls ordering in the home page list. An optional `anchor` adds an
`id` to the list item so it can be linked to from elsewhere on the home page.

## Adding a post

Create `content/projects/<slug>/<post-slug>.md`:

```yaml
---
title: "Post title"
date: 2026-02-14
description: "Optional"
draft: false
---
```

Posts are listed newest first on their project page.
