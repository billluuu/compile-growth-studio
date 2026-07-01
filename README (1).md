# Compile — Growth Engineering Studio

A single-page landing site for **Compile**, a fictional IT & growth-marketing agency. Built with vanilla HTML, CSS, and JavaScript — no frameworks, no build step.

## Preview

Open `index.html` directly in a browser, or serve it locally (see below).

## Features

- Terminal-style hero panel with a mock campaign deploy log
- Animated KPI counters that tick up when scrolled into view
- CI/CD-style pipeline section (Discover → Build → Launch → Optimize)
- Changelog-style testimonials
- Fully responsive layout with a mobile nav menu
- Respects `prefers-reduced-motion`
- Visible keyboard focus states for accessibility

## Project Structure

```
.
├── index.html      # Page markup and content
├── style.css       # Design system, layout, responsive rules
├── script.js       # Ticker animation + mobile menu toggle
└── README.md       # Project documentation
```

## Tech Stack

- HTML5
- CSS3 (custom properties, CSS Grid, Flexbox)
- Vanilla JavaScript (no dependencies)
- Google Fonts: Space Grotesk, Inter, JetBrains Mono

## Running Locally

No build tools required — just serve the folder with any static server:

```bash
# Python
python -m http.server 5500

# or Node (if you have npx)
npx serve .
```

Then open `http://localhost:5500` in your browser.

You can also just double-click `index.html` to open it directly, since this project has no ES modules or external API calls.

## Customization

- **Colors, fonts, spacing** — all defined as CSS custom properties at the top of `style.css` (`:root` block). Change values there to re-theme the whole site.
- **Copy/content** — edit directly in `index.html` (headline, services, pipeline stages, testimonials, stats).
- **KPI numbers** — update the `data-target`, `data-decimal`, and `data-suffix` attributes on `.ticker-num` elements in `index.html`; `script.js` handles the counting animation automatically.

## Deployment

This is a static site, so it can be deployed anywhere that serves static files:

- **GitHub Pages**: push to a repo, enable Pages in repo settings, point it at the root (or `/docs`).
- **Netlify / Vercel**: drag-and-drop the folder or connect the repo — no build command needed.

## License

Free to use and modify.
