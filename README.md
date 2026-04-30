# Living Word Assemblies of God — Website

A single-page website for **Living Word Assemblies of God**, located in Amanfrom, Kumasi (Ashanti Region, Ghana).

The entire site is contained in one self-contained HTML file — no build step, no dependencies to install, no backend.

---

## Project structure

```
.
├── living-word-ag.html   # The full site (HTML + CSS + JS in one file)
└── README.md             # This file
```

That's it. Open `living-word-ag.html` in any modern browser and the site renders.

---

## Page sections

The site flows top-to-bottom as a single scrollable page with these sections:

1. **Navigation** — fixed white header with anchor links to each section
2. **Hero** — landing area with the church name and call-to-action
3. **About** (`#about`) — "Who We Are", church identity and pillars
4. **Pastor** (`#pastor`) — leadership introduction
5. **Ministries** (`#ministries`) — overview of church ministries
6. **Events** (`#events`) — upcoming events and service times
7. **Visit** (`#visit`) — location, directions, and how to plan a visit
8. **Footer** — white footer with quick links and a closing scripture

---

## Tech notes

- **Plain HTML, CSS, and a small amount of vanilla JavaScript.** No frameworks.
- **Fonts** are loaded from Google Fonts: Playfair Display, Cormorant Garamond, and Jost.
- **Color palette** is defined as CSS custom properties at the top of the `<style>` block, so the whole theme can be retuned by editing those variables:
  - `--gold` / `--gold-light` / `--gold-pale` — yellow accents
  - `--deep` / `--brown` — blue tones used for dark sections and body text
  - `--cream` / `--white` — page background
- **Responsive** — layout adapts on smaller screens via media queries near the bottom of the stylesheet.

---

## Editing content

All text lives directly in the HTML body, roughly from line ~1169 onward. To update something:

- **Service times, address, contact info** — search the file for the relevant text and replace it inline.
- **Section copy** — each section is wrapped in a clearly labeled `<div>` with an `id` (e.g. `id="about"`, `id="visit"`).
- **Colors** — change the `:root` CSS variables near the top of the `<style>` block; the whole site updates.
- **Navigation links** — edit the `<ul class="nav-links">` block in the `<nav>` near the top of `<body>`.

---

## Deploying

Because it's a single static file, almost any host works. A few options:

### Cloudflare Pages (free)
1. Sign in at [dash.cloudflare.com](https://dash.cloudflare.com).
2. Go to **Workers & Pages → Create → Pages → Upload assets**.
3. Rename `living-word-ag.html` to `index.html` and upload it.
4. Site goes live at `https://your-project.pages.dev`.

### GitHub Pages (free)
1. Create a repo, add `living-word-ag.html` (renamed to `index.html`).
2. In repo Settings → Pages, enable Pages on the `main` branch.

### Netlify (free)
1. Drag and drop the file (renamed to `index.html`) onto [app.netlify.com/drop](https://app.netlify.com/drop).

> Tip: rename the file to **`index.html`** before deploying — that's the filename hosting platforms serve by default at the root URL.

---

## Custom domain

After deploying, you can point a custom domain (e.g. `livingwordamanfrom.org`) at the site through your hosting provider's DNS settings. Cloudflare Pages and Netlify both walk you through this in their dashboard.

---

## License & credits

Site content belongs to **Living Word Assemblies of God, Amanfrom, Kumasi**. The site code is free to modify and reuse for the church's own use.

Fonts via Google Fonts (open source).
