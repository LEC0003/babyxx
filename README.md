# BABBEX Website

Static, responsive marketing site for BABBEX covering Real Estate, Fashion, and Souvenir Branding.

## Structure

- `index.html` — Home with three divisions and CTAs
- `about.html` — Mission, vision, values, team
- `contact.html` — Inquiry form and WhatsApp CTA (`#quote` anchor)
- `blog.html` — News/insights placeholder
- `assets/css/styles.css` — Theme, layout, responsive styles
- `assets/js/main.js` — Nav toggle, smooth scroll, dynamic footer year
- `assets/favicon.svg` — Branded icon

## Local Preview

Any static server works. On Windows PowerShell:

```powershell
# Option 1: Python 3
python -m http.server 8080
# then open http://localhost:8080/index.html

# Option 2: Node (http-server)
npx http-server -p 8080 --silent
# then open http://localhost:8080/index.html
```

## Deployment

- GitHub Pages: push this folder in a repo, enable Pages on the `main` branch root.
- Netlify: drag-drop the folder in the Netlify dashboard, or `netlify deploy`.
- Vercel: `vercel` from the folder, select as a static project.

## Customization

- Colors and typography: edit CSS variables in `assets/css/styles.css`.
- Hero/section images: replace gradient placeholders by setting `background-image` (or add `<img>` in cards).
- Buttons/links: connect the “Invest Now”, “View Listings”, and “Shop” links to real URLs.
- WhatsApp: update the phone in links `https://wa.me/234...`.

## Notes

This site is fully static with no backend; the contact form shows a simple confirmation alert. Integrate a form backend (e.g., Netlify Forms, Formspree) for submissions.


