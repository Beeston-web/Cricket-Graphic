# 🏏 Cricket Match Graphic Generator

**Sky Sports-style Instagram graphics for your cricket club — built with pure HTML/CSS/JS.**

![Royal Blue & Gold · 1080×1080px · Instagram Ready]

---

## ✨ Features

- **Sky Sports aesthetic** — royal blue, gold, sharp typography, diagonal accents
- **1080×1080px output** — perfect Instagram square format
- **Both innings** — batting and bowling performances for each team
- **Play Cricket URL support** — paste a match URL to auto-fill (see CORS note below)
- **Manual entry form** — fill in any match data by hand
- **PNG download** — full-res 1080px image via html2canvas
- **Zero dependencies** — single HTML file, works offline

---

## 🚀 Quickstart

### Option 1 — GitHub Pages (Recommended)

1. Fork this repo
2. Go to **Settings → Pages → Source: main branch / root**
3. Visit `https://yourusername.github.io/cricket-graphic-generator/`
4. Done — share the link with your club!

### Option 2 — Local

Just open `cricket-graphic-generator.html` in any modern browser. No server needed for manual entry.

---

## 🔗 Play Cricket URL Integration

Play Cricket's website blocks direct browser requests (CORS). There are two ways around this:

### Easy way — allorigins proxy (built-in)
The app already tries `https://api.allorigins.win` as a CORS proxy. Paste your Play Cricket URL and click **Fetch**. This works for most public match pages.

### Reliable way — Run a simple local proxy

```bash
# Install Node.js, then:
npx local-cors-proxy --proxyUrl https://play-cricket.com --port 8010
```

Then in `cricket-graphic-generator.html`, change the fetch line to use `http://localhost:8010/`.

### Manual fallback
If fetching fails, just copy the scorecard numbers from Play Cricket into the **Manual Entry** form. Takes about 2 minutes.

---

## 📋 Manual Entry Format

**Batting** (one player per line):
```
J Smithson 67 54
A Jones 45 38
M Taylor 32 28
```
Format: `Player Name Runs Balls`

**Bowling** (one bowler per line):
```
D Brown 3-24 8
P Wilson 2-31 8
```
Format: `Player Name Wickets-Runs Overs`

---

## 📱 Instagram Posting

1. Click **⬇️ Download PNG** to save the 1080×1080px graphic
2. Upload directly to Instagram (square format, no cropping needed)
3. Or use **📋 Copy Image** and paste into your social media scheduler

---

## 🎨 Customisation

Want to change the club name watermark or colours? Open the HTML file and edit these CSS variables at the top:

```css
:root {
  --royal-blue: #002B7F;
  --gold: #FFD700;
  /* change these to your club colours */
}
```

To add your club logo, replace the `🏏 Match` text in the `g-logo-mark` div with an `<img>` tag pointing to your badge.

---

## 🛠️ Tech Stack

- Pure HTML + CSS + Vanilla JS
- [html2canvas](https://html2canvas.hertzen.com/) for PNG export (loaded on demand)
- [Google Fonts — Barlow Condensed](https://fonts.google.com/specimen/Barlow+Condensed)
- [allorigins.win](https://allorigins.win) CORS proxy for Play Cricket fetching

---

## 📄 Licence

MIT — free to use, modify, and share for your cricket club.
