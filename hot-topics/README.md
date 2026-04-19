# Hot Topics
### AJAX-Loaded Content Website

---

## File Structure (as required)
```
/hot-topics/
    /css/
        style.css
    /font-awesome/       ← (optional local copy, CDN used as fallback)
    /img/
        money.jpg        ← Add your images here (see list below)
        gmo.jpg
        future.jpg
        portfolio-1.jpg  through portfolio-8.jpg
    /wireframe-mockup/   ← Add your wireframe/mockup files here
    /js/
        main.js
    /partials/
        home.html
        portfolio.html
    index.html
    README.md
```

---

## Setup with MAMP

1. Copy `hot-topics/` folder into your MAMP `htdocs` directory
2. Start MAMP (Apache must be running)
3. Visit: `http://localhost:8888/hot-topics/index.html`

> **Why MAMP?** The `fetch()` API requires HTTP/HTTPS — it won't work opening
> `index.html` directly as a file (`file://`). MAMP provides the local server.

---

## Images Needed

Add these to the `/img/` folder (optimize for web, any size is fine):

| Filename | Used For |
|---|---|
| `money.jpg` | Article 1 + masthead background |
| `gmo.jpg` | Article 2 |
| `future.jpg` | Article 3 |
| `portfolio-1.jpg` through `portfolio-8.jpg` | Portfolio cards |

Sources: [freeimages.com](http://freeimages.com) or [morguefile.com](http://morguefile.com)

---

## Design Details

| Feature | Value |
|---|---|
| **Heading Font** | Playfair Display (serif) |
| **Body Font** | Nunito (sans-serif) |
| **Line Height** | 1.55 ✅ |
| **Mobile Font** | 0.75rem ✅ |
| **Tablet Font** | 1rem ✅ |
| **Desktop Font** | 1.25rem ✅ |
| **Color Scheme** | Analogous (greens) ✅ |

### Color Palette
- `#1B4332` — Deep Forest Green
- `#2D6A4F` — Medium Forest Green
- `#52B788` — Sage Green
- `#B7E4C7` — Pale Mint
- `#F8FAF9` — Off-White

---

## GitHub Pages Submission

1. Create a GitHub repo called `hot-topics`
2. Push all files (make sure `index.html` is in the root)
3. Go to Settings → Pages → Source: `gh-pages` branch (or `main`)
4. Your live URL will be: `https://yourusername.github.io/hot-topics/index.html`
5. Submit that link to Brightspace

> ⚠️ GitHub Pages serves over HTTPS so `fetch()` will work perfectly there.
