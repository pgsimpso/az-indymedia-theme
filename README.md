# AZ Indymedia Hugo Theme

A Hugo theme based on the archived Arizona Independent Media Center website from 2003. This theme recreates the classic Indymedia aesthetic with its distinctive color scheme, layout, and activist spirit.

## Demo

View the live example site at: **https://pgsimpso.github.io/az-indymedia-theme/**

## Features

- Classic early 2000s Indymedia design
- Dark color scheme with green sidebar (#003300) and maroon feature headers (#770000)
- Two-column layout with navigation sidebar and main content area
- Support for featured stories on homepage
- Media type indicators (photo, audio, video icons)
- Responsive design for modern devices
- Built-in search form
- Support for sidebar navigation menu

## Installation

### As a Hugo Module (Recommended)

Add this to your site's `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = "github.com/pgsimpso/az-indymedia-theme"
```

### As a Git Submodule

```bash
cd your-hugo-site
git submodule add https://github.com/pgsimpso/az-indymedia-theme themes/az-indymedia-theme
```

Then add to your `hugo.toml`:

```toml
theme = "az-indymedia-theme"
```

### Manual Installation

Clone or download this repository into your Hugo site's `themes` directory:

```bash
cd your-hugo-site/themes
git clone https://github.com/pgsimpso/az-indymedia-theme
```

## Configuration

### Basic Configuration (hugo.toml)

```toml
baseURL = "https://example.org/"
languageCode = "en-us"
title = "Arizona Independent Media Center"
theme = "az-indymedia-theme"

[params]
  # Site tagline
  tagline = "Indymedia is an outlet for the creation of radical, accurate, and passionate tellings of truth. Don't hate the media, become the media!"

  # Publish section text
  publishText = "Got something to report? Need to get out photos, audio, or video?"
  publishURL = "/publish"

  # Newswire links
  newswireURL = "/news"
  imagesURL = "/images"
  videoURL = "/video"
  audioURL = "/audio"
  articlesURL = "/articles"

  # Search
  searchURL = "/search"

  # Features info
  featuresInfoURL = "/about#features"

  # Show IMC list in sidebar
  showIMCList = true

  # Hosting info (footer of sidebar)
  hostingInfo = true
  hostingTech = "sf-active"
  hostingTechURL = "https://tech.example.net/"
  hostingProvider = "linefeed"
  hostingProviderURL = "https://linefeed.org/"

# Sidebar menu items
[[menu.sidebar]]
  name = "video project"
  url = "/video"
  weight = 1

[[menu.sidebar]]
  name = "links"
  url = "/links"
  weight = 2

[[menu.sidebar]]
  name = "about us"
  url = "/about"
  weight = 3
```

### IMC Regions Configuration (Optional)

To add the list of other Indymedia sites in the sidebar:

```toml
[[params.imcRegions]]
  name = "Pacific"
  [[params.imcRegions.sites]]
    name = "aotearoa"
    url = "https://www.indymedia.org.nz/"
  [[params.imcRegions.sites]]
    name = "melbourne"
    url = "https://melbourne.indymedia.org/"

[[params.imcRegions]]
  name = "United States"
  [[params.imcRegions.sites]]
    name = "arizona"
    url = "https://arizona.indymedia.org/"
  [[params.imcRegions.sites]]
    name = "nyc"
    url = "https://nyc.indymedia.org/"
```

## Content

### Creating Featured Stories

Featured stories appear on the homepage. To create a featured story, add `featured: true` to your post's front matter:

```yaml
---
title: "Your Story Title"
date: 2024-01-15
featured: true
author: "Your Name"
summary: |
  <p>Your custom summary HTML here...</p>
  <p>Can include multiple paragraphs and formatting.</p>
readmore: true
---

Your full content here...
```

### Adding Media Icons

You can add media type indicators to your posts:

```yaml
---
title: "Your Story Title"
date: 2024-01-15
media:
  - type: "photo"
    title: "Photo Gallery"
    url: "/photos/gallery1"
  - type: "audio"
    title: "Interview Recording"
    url: "/audio/interview.mp3"
  - type: "video"
    title: "Event Video"
    url: "/video/event.mp4"
---
```

### Content Organization

The theme supports standard Hugo content organization:

- `content/_index.md` - Homepage content (optional)
- `content/posts/` - Blog posts/articles
- `content/news/` - News items
- `content/about.md` - About page
- etc.

## Customization

### Colors

The theme uses these primary colors from the original Arizona Indymedia site:

- Background: `#000000` (black)
- Left sidebar: `#003300` (dark green)
- Feature headers: `#770000` (dark red/maroon)
- Text: `#FFFFFF` (white)
- Links: `#66ccff` (light blue)
- Tagline: `#777777` (gray)

To customize colors, override the CSS in your site's `assets/css/custom.css` and update your `hugo.toml`:

```toml
[params]
  customCSS = ["css/custom.css"]
```

### Templates

You can override any template by creating the same file structure in your site's `layouts` directory. For example:

- `layouts/_default/baseof.html` - Base template
- `layouts/_default/single.html` - Single post template
- `layouts/_default/list.html` - List template
- `layouts/index.html` - Homepage template
- `layouts/partials/sidebar.html` - Sidebar partial

## Credits

This theme is based on the archived Arizona Independent Media Center website from 2003:
https://web.archive.org/web/20030605230529/http://www.arizona.indymedia.org/

Original images (saguaro logo, coyote header, media icons) are preserved from the archived site.

## License

MIT License - See LICENSE file for details

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
