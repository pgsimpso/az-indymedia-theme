# AZ Indymedia Theme Overview

## Theme Structure

```
az-indymedia-theme/
├── archetypes/
│   └── default.md              # Template for new content
├── assets/
│   └── css/
│       └── style.css           # Main stylesheet with Indymedia colors
├── exampleSite/
│   ├── content/
│   │   ├── _index.md           # Homepage content
│   │   ├── about.md            # About page example
│   │   └── posts/
│   │       ├── example-feature.md
│   │       └── activism-example.md
│   └── hugo.toml               # Example configuration
├── layouts/
│   ├── _default/
│   │   ├── baseof.html         # Base template with 2-column layout
│   │   ├── list.html           # Archive/category listings
│   │   └── single.html         # Individual post pages
│   ├── partials/
│   │   └── sidebar.html        # Left navigation sidebar
│   └── index.html              # Homepage template
├── static/
│   ├── images/
│   │   ├── AZimcSaguaro.gif    # Sidebar logo (144x209)
│   │   └── AZimcCoyote.gif     # Header logo (27KB)
│   └── im/
│       ├── imc_photo.gif       # Photo icon (12x12)
│       ├── imc_audio.gif       # Audio icon (12x12)
│       └── imc_video.gif       # Video icon (12x12)
├── LICENSE                     # MIT License
├── README.md                   # Full documentation
├── INSTALLATION.md             # Quick start guide
└── theme.toml                  # Theme metadata
```

## Design Elements

### Color Scheme (from archived site)
- **Background**: `#000000` (black)
- **Sidebar**: `#003300` (dark green)
- **Feature Headers**: `#770000` (dark red/maroon)
- **Text**: `#FFFFFF` (white)
- **Links**: `#66ccff` (light blue)
- **Visited Links**: `#9999ff` (purple)
- **Tagline**: `#777777` (gray)

### Layout
- **Two-column design**: 136px left sidebar + flexible main content area
- **Table-based layout**: Preserves original 2003 aesthetic
- **Responsive**: Media queries for mobile devices

### Typography
- **Font Family**: Helvetica, Arial, sans-serif
- **Base Size**: 13px (-1 size)
- **Small Text**: 11px
- **Headers**: 15-17px in Arial

## Key Features

### 1. Featured Stories
Posts with `featured: true` appear on homepage in maroon-header boxes

### 2. Media Icons
Support for photo/audio/video indicators with 12x12 GIF icons

### 3. Sidebar Navigation
- Logo/branding
- Search form
- Main navigation links
- Custom menu items
- IMC sites list (configurable)
- Footer with hosting info

### 4. Content Types Supported
- Featured stories (homepage)
- Regular blog posts
- News articles
- About/static pages

### 5. Customization Options
- Site tagline
- Publish text
- Multiple URLs (newswire, images, video, audio)
- Sidebar menu items
- IMC regions and sites list
- Hosting information

## Templates Explained

### baseof.html
Base template that creates the overall page structure:
- HTML head with CSS
- Two-column table layout
- Includes sidebar partial
- Header area with coyote logo and tagline
- Main content block

### index.html
Homepage template:
- Shows "FEATURE STORIES" header
- Lists up to 5 featured posts
- Falls back to recent posts if no featured content
- Each story in maroon-header table

### single.html
Individual post template:
- Breadcrumb navigation
- Post title in maroon header
- Date display
- Author byline
- Full content
- Media attachments
- Tags
- Back to home link

### list.html
Archive/category template:
- Breadcrumb navigation
- Optional page content
- List of posts with summaries
- Pagination (newer/older)
- Back to home link

### sidebar.html
Left navigation partial:
- Saguaro logo (links to home)
- Search form
- Main navigation (publish, newswire, etc.)
- Custom menu items
- IMC sites organized by region
- Footer with hosting info

## Usage Examples

### Create a Featured Story
```yaml
---
title: "Your Story Title"
date: 2024-01-15
featured: true
author: "Your Name"
summary: |
  <p><font size="+1" face="Arial, Helvetica, sans-serif"><b>Main Heading</b></font><br>
  Your summary text here...</p>
readmore: true
---
```

### Add Media Icons
```yaml
media:
  - type: "photo"
    title: "Photo Gallery"
    url: "/photos/gallery1"
  - type: "video"
    title: "Event Video"
    url: "/video/event.mp4"
```

### Configure Sidebar Menu
```toml
[[menu.sidebar]]
  name = "video project"
  url = "/video"
  weight = 1
```

## Browser Compatibility

- Modern browsers: Full support
- Mobile devices: Responsive layout
- Legacy browsers: Graceful degradation with table layout

## Performance

- Minimal CSS (no frameworks)
- Small image files (<30KB total)
- No JavaScript required
- Fast load times

## Credits

Based on the Arizona Independent Media Center website archived at:
https://web.archive.org/web/20030605230529/http://www.arizona.indymedia.org/

Original design elements and images preserved from the 2003 archive.
