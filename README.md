# 🎄 Merry Christmas

A single-page interactive Christmas greeting card featuring Capu, animated starry skies, falling snow, a typewriter note, and background music — optimized for both desktop and iPhone.

**Live site:** https://tuannq-harry.github.io/Christmas/

## Features

- **Responsive festive showcase:** Side-by-side portrait and frosted glass message card on desktop; vertically stacked, safe-area-aware layout on mobile.
- **Smooth sky & snow canvases:** Pre-rendered snowflake sprites, DPR caps, frame pacing, subtle bokeh, shooting stars, and golden click/tap sparkles.
- **Audio & playback controls:** Background Jingle Bells track with resume-safe Play/Pause, automatic volume-slider hiding on read-only devices (iOS Safari), and inline error feedback.
- **Accessible & glitch-free typing:** Grapheme-safe typewriter animation for emojis and Vietnamese diacritics, zero layout shift via ghost text sizing, replay control, and `prefers-reduced-motion` support.
- **Share-ready metadata:** Inline SVG favicon and Open Graph / Twitter preview tags.

## Files

- `index.html` — Complete page markup, styles, and animation/audio script.
- `Capu.jpg` — Portrait image (1024×1536).
- `jingle-bells.mp3` — Looping background music track.

## Local Preview

Open `index.html` directly or serve the folder over HTTP:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
