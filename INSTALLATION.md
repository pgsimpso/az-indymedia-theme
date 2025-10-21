# Quick Installation Guide

## Prerequisites

- Hugo Extended version 0.112.0 or higher
- Git (for submodule installation method)

## Method 1: Quick Start with Example Site

1. Clone this repository:
```bash
git clone https://github.com/yourusername/az-indymedia-theme
cd az-indymedia-theme/exampleSite
```

2. Run Hugo server:
```bash
hugo server --themesDir ../..
```

3. Open your browser to `http://localhost:1313`

## Method 2: Add to Existing Hugo Site

### Option A: As Git Submodule (Recommended)

```bash
cd your-hugo-site
git submodule add https://github.com/yourusername/az-indymedia-theme themes/az-indymedia-theme
```

### Option B: Manual Installation

```bash
cd your-hugo-site/themes
git clone https://github.com/yourusername/az-indymedia-theme
```

## Configure Your Site

1. Edit your `hugo.toml`:
```toml
theme = "az-indymedia-theme"
```

2. Copy example configuration:
```bash
cp themes/az-indymedia-theme/exampleSite/hugo.toml hugo.toml
```

3. Edit the configuration to match your needs

## Create Your First Post

```bash
hugo new posts/my-first-post.md
```

Edit the created file and set `featured: true` to display it on the homepage.

## Test Your Site

```bash
hugo server -D
```

Visit `http://localhost:1313` to see your site.

## Build for Production

```bash
hugo
```

The built site will be in the `public/` directory.

## Customization

See README.md for detailed customization options including:
- Color schemes
- Menu configuration
- IMC sites list
- Template overrides
