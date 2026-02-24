# Photo Gallery — Jekyll Site for GitHub Pages

A photo gallery website built with [Jekyll](https://jekyllrb.com/) and the [portfolYOU](https://github.com/yousinix/portfolYOU) theme, designed for GitHub Pages.

## Features

- **Gallery collections** — Organize photos into themed albums (Landscapes, Street, Portraits)
- **Responsive design** — Works on desktop, tablet, and mobile
- **100% GitHub Pages compatible** — Uses `jekyll-remote-theme`, no custom plugins
- **Blog** — Optional posts for stories and updates
- **About page** — Skills, timeline, and author info

## Quick Start

### 1. Deploy to GitHub Pages

**Option A: User/Organization site** (`username.github.io`)

1. Create a new repository named `username.github.io` (replace with your GitHub username)
2. Push this project to the `main` branch
3. Go to **Settings → Pages** and ensure source is set to the `main` branch
4. Your site will be live at `https://username.github.io`

**Option B: Project site** (`username.github.io/repo-name`)

1. Push this project to any repository
2. Go to **Settings → Pages** and set source to the `main` branch
3. Update `baseurl` in `_config.yml` to `"/repo-name"`
4. Your site will be live at `https://username.github.io/repo-name`

### 2. Customize

- **`_config.yml`** — Site title, description, author info, social links
- **`_projects/`** — Add or edit gallery albums (each `.md` file = one gallery)
- **`_data/`** — Skills, timeline, social media
- **`pages/about.md`** — Your bio and about content

### 3. Add Your Photos

**For each gallery** (in `_projects/`):

1. Create a new `.md` file (e.g. `04-my-trip.md`)
2. Add front matter with `name`, `tools`, `image` (cover), `description`
3. Add images in the body using Markdown: `![alt](url-or-path)`

**Image tips:**
- Use optimized images (recommended: 800–1200px wide)
- Host on GitHub (in `assets/images/`) or use external URLs (e.g. Unsplash, Imgur)
- Add `?w=800&h=600&fit=crop` to Unsplash URLs for consistent sizing

## Local Development

```bash
# Install dependencies
bundle install

# Serve locally at http://localhost:4000
bundle exec jekyll serve
```

## Project Structure

```
├── _config.yml          # Site configuration
├── _data/               # Skills, timeline, etc.
├── _projects/           # Photo gallery albums
├── _posts/              # Blog posts
├── pages/               # Site pages (index, about, projects, blog)
├── Gemfile              # Ruby dependencies
└── README.md
```

## Adding a New Gallery

1. Create `_projects/04-gallery-name.md`
2. Use this template:

```yaml
---
name: Gallery Name
tools: [Tag1, Tag2]
image: /assets/images/cover.jpg
description: Short description of this gallery.
---

# Gallery Name

Your intro text here.

![Photo 1](/assets/images/photo1.jpg)
![Photo 2](/assets/images/photo2.jpg)
```

## Resources

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages](https://pages.github.com/)
- [portfolYOU Theme](https://github.com/yousinix/portfolYOU)
