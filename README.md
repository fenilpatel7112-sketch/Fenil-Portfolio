# Fenil Patel — Accessible Portfolio

A responsive, multi-page portfolio starter built with semantic HTML5, CSS and vanilla JavaScript.

## Pages
- `index.html` — Home
- `about.html` — About and skills
- `projects.html` — Project examples
- `contact.html` — Accessible contact form

## Run locally
Open `index.html` in a browser, or run a local server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Before publishing
1. Replace every `https://example.com/...` canonical URL with your real domain.
2. Update project descriptions and add real project/demo links.
3. Confirm the email and phone details are correct.
4. Add a real form backend if you want messages submitted without opening the visitor's email app. The current form uses `mailto:`.
5. Add a custom Open Graph image and favicon if available.

## Accessibility features
- Semantic landmarks: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`.
- One descriptive `h1` per page and ordered heading hierarchy.
- Skip-to-content link and visible keyboard focus.
- Keyboard-operable navigation with `aria-expanded` and `aria-controls`.
- Explicit form labels, required fields, autocomplete, and live status text.
- High-contrast dark theme and reduced-motion support.
- Responsive layout and no keyboard traps.

## Audit checklist
Run Lighthouse in Chrome on each page. Also test keyboard-only navigation, 200% zoom, a screen reader, form validation, and contrast. A guaranteed 100 score cannot be promised: Lighthouse scores can vary with browser, environment, hosting, and page content. This starter is designed to support strong accessibility and SEO results, but validate the deployed version.
