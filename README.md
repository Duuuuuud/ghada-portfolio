# Ghada Abdelhamed — Graphic Designer Portfolio

A professional portfolio website for graphic designer Ghada Abdelhamed, built from her CV and portfolio.

## Quick Start

Open `index.html` in a browser, or run a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (npx)
npx serve
```

Then visit `http://localhost:8000`

## Adding Portfolio Images

The portfolio currently uses placeholder cards. To add your actual work:

1. Export images from your portfolio PDF or create high-quality exports (PNG/JPG, 1200px+ wide recommended)
2. Create an `images` folder in the project
3. Add images and update the portfolio items in `index.html`:

```html
<article class="portfolio-item" data-category="branding">
  <div class="portfolio-placeholder">
    <img src="images/branding-project-1.jpg" alt="Project name">
  </div>
</article>
```

Replace the inner `<span>` with an `<img>` tag for each project.

## Structure

- **Hero** — Name and tagline
- **About** — Bio and key details
- **Skills** — Design tools, software, certifications
- **Experience** — Work timeline
- **Portfolio** — Filterable gallery by category
- **Contact** — Email, phone, Behance

## Customization

- **Colors**: Edit CSS variables in `styles.css` (`:root` section)
- **Fonts**: Cormorant Garamond (display) + Outfit (body) — change in `index.html` and `styles.css`
