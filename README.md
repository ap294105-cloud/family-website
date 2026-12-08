# The Smith Family Website

A lightweight, responsive static family hub built with semantic HTML5 and modern CSS. It features a welcome overview, a responsive photo gallery backed by local SVG placeholders, and an accessible RSVP/contact form powered by Formspree.

## Features

- **Semantic & Accessible Markup**: Skip-to-content link, landmark navigation (`#about`, `#photos`, `#contact`), `aria-labelledby` section bindings, WCAG AA header contrast (`#2e7d32`), and keyboard `:focus-visible` indicators.
- **Responsive Photo Gallery**: CSS Grid (`auto-fit`, `minmax(200px, 1fr)`) with `1:1` aspect-ratio framing, explicit `width`/`height` attributes to prevent Cumulative Layout Shift (CLS), and lazy loading.
- **Zero-Backend Contact & RSVP Form**: Standard HTML `POST` integration with [Formspree](https://formspree.io/), explicit label-input bindings, `autocomplete` hints, length bounds, and an isolated `_gotcha` honeypot field (`tabindex="-1"`, `aria-hidden="true"`, `autocomplete="off"`).
- **Motion-Aware Scrolling**: Smooth anchor scrolling gated behind `@media (prefers-reduced-motion: no-preference)`.

## Project Structure

```text
.
├── assets/
│   ├── photo-1.svg       # Local placeholder artwork for Gallery slot 1
│   ├── photo-2.svg       # Local placeholder artwork for Gallery slot 2
│   └── photo-3.svg       # Local placeholder artwork for Gallery slot 3
├── index.html            # Main single-page markup
├── style.css             # Responsive layout, form, navigation, and footer styles
└── README.md             # Project documentation
```

## Local Preview

Because the site uses only static HTML, CSS, and SVG assets, no build step is required. Serve the repository root with any static HTTP server:

```bash
# Using Python 3
python -m http.server 8080

# Or using Node.js
npx serve .
```

Then open `http://localhost:8080` (or the printed local URL) in your browser.

## Customization

### Replacing Gallery Photos

1. Add your images (`.jpg`, `.webp`, `.png`, or `.svg`) under `assets/`.
2. Update the `<img>` elements in `index.html` inside `<section id="photos">` with descriptive `alt` text and matching `width`/`height` attributes.

### Configuring the Formspree Endpoint

The `<form>` in `index.html` posts to Formspree:

```html
<form action="https://formspree.io/f/xgoeedwn" method="POST">
```

Replace the `action` URL with your own Formspree form endpoint from your Formspree dashboard. Keep the `_gotcha` honeypot input in place so automated spam submissions are filtered without adding a CAPTCHA.

## Deployment (GitHub Pages)

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)` folder, then click **Save**.
4. GitHub Pages will publish the site at `https://<username>.github.io/family-website/`.
