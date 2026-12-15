# Faysal & Afsara — Digital Wedding Invitation

A premium, single-page digital wedding invitation website (static HTML/CSS/Vanilla JS) for:

- **Groom:** Faysal Ahmed Adnan
- **Bride:** Afsara Jahan Jarifa
- **Date:** 15 January 2027
- **Departure:** 11:00 AM
- **Ceremony:** After Arrival
- **Venue:** Bamongaw, Rajabari, Sreepur, Gazipur, Bangladesh

## Features

- Royal Mughal-inspired welcome screen with elegant typography and ornamentation
- **Open Invitation** flow with smooth center-split curtain reveal animation
- Guest name personalization (modal with validation, session/URL-based — no database)
- Main invitation card rendered over the original `wedding-card-art.png` artwork (artwork kept unchanged)
- **Download Invitation** as a high-quality PNG (personalized with guest name) via `html2canvas`
- **Share Invitation** using the Web Share API with clipboard/prompt fallback
- **Back to Home** to reset and replay the experience
- Fully responsive (mobile, tablet, desktop) and print-friendly
- Respects `prefers-reduced-motion`

## Project structure

```
wedding-invitation/
  index.html            # The complete site (HTML + CSS + JS)
  wedding-card-art.png  # Original wedding card artwork (DO NOT replace)
  vercel.json           # Static hosting config
  README.md
```

## Run locally

Just open `index.html` in a browser. For best results (and to avoid any local file restrictions), serve it with a tiny static server:

```bash
# Python
python -m http.server 8000

# Node (npx)
npx serve .
```

Then visit `http://localhost:8000`.

## Deploy

### Vercel
1. Push this folder to a GitHub repository.
2. Import the repo in [Vercel](https://vercel.com/new).
3. Framework preset: **Other** (static). No build command needed. Output directory: `.`
4. Deploy.

### GitHub Pages
1. Push to GitHub.
2. In repo **Settings → Pages**, set source to the main branch (root).
3. Your site will be published at the provided GitHub Pages URL.

## Notes

- The guest name is read from the `?guest=` URL parameter, so shared links open the personalized card directly.
- No data is stored on any server.
- The original `wedding-card-art.png` is used as-is and must remain in the same folder as `index.html`.
