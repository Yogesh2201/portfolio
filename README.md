# Yogesh Kumar — Portfolio

Personal portfolio site for **Yogesh Kumar**, Data Scientist / AI-ML Engineer (B.Tech CSE 2024, GLA University).

**Live site:** https://yogesh2201.github.io/portfolio/

Static, single-page, no build step — plain HTML, CSS and a little vanilla JS. Fonts come from Google Fonts.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site — markup, styles and scripts in one file |
| `profile.jpg` | Portrait in the hero card, cropped to the card's 4:4.6 frame (848 × 975) |
| `profile-backup.jpg` | Fallback portrait if `profile.jpg` is ever removed |
| `Yogesh-Kumar-Resume.pdf` | Served by the download button in the hero |

## Editing

- **Text / content:** everything lives in `index.html`; section comments mark each block.
- **Photo:** replace `profile.jpg` with any portrait at roughly 4:4.6 — it is cropped with `object-fit: cover`.
- **Résumé:** replace `Yogesh-Kumar-Resume.pdf` (keep the file name) or update the `href` on the download button.
- **Contact details:** email, phone and social links appear in the contact section and in the `Person` structured data near the top of the file.

## Local preview

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Deploying

GitHub Pages is set to **Deploy from a branch → `main` / root**, so pushing to `main` publishes the site automatically — no workflow, no build step. `.nojekyll` stops Pages from running the files through Jekyll.
