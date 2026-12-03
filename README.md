# Aurora Music · v3.3.5 GFX-19.5

**Full-featured, single-file, client-side music player**

A complete music application that runs entirely in the browser — no build step, no backend, no external dependencies.

![Aurora Music](https://img.shields.io/badge/version-3.3.5-7c5cff) ![Single File](https://img.shields.io/badge/single--file-HTML-22d3ee) ![Offline](https://img.shields.io/badge/works-offline-34d399)

---

## What's New in v3.3.5

- **Upload limit removed** — no more size restrictions on audio files
- Improved mobile navigation (bottom nav + hamburger menu)
- Better duplicate detection (multi-point hashing)
- 12+ bug fixes (seek bar dragging, volume restore after sleep timer, storage quota handling, focus traps…)
- Clear failed / Retry all buttons in Upload Center
- GFX-19.5 graphics & interaction polish

### From previous versions (v3.2 → v3.3)

- Adaptive accent colour from album artwork
- Sleep timer with smooth fade-out
- Command palette (`Ctrl / Cmd + K`)
- Multiple visual themes + quality presets (Cinematic / Focus / Battery / Minimal)
- Rotating artwork ring while playing
- Font size, animation level, and compact mode controls
- FPS meter + automatic quality adjustment

---

## Features Overview

### Player Engine
- Play / Pause / Next / Previous
- Shuffle & Repeat (off / all / one)
- Playback speed control
- Sleep timer with automatic volume fade
- Volume + mute
- Media Session API (lock-screen controls + seek)
- Remembers last playback position

### Library & Playlists
- Full-text search
- Filter by artist / genre
- Multiple sort options
- List & Grid views
- Create and manage playlists
- Drag-and-drop queue reordering

### Upload Center
- Drag & drop, folder select, URL import
- Chunked + resumable uploads
- Duplicate detection
- ID3 metadata + artwork extraction
- Waveform & loudness analysis
- Pause / Resume / Cancel / Retry
- **No file size limit** (v3.3.5)

### Visualizer
- 5 modes: Bars · Radial · Waveform · Particles · Terrain
- Fully audio-reactive
- Performance mode available

### Motion & Accessibility
- 40+ unique EFX animations with clear triggers
- Full `prefers-reduced-motion` support
- High contrast mode
- Keyboard-first navigation
- Screen reader announcements

### GFX Settings (new)
- Themes: Aurora, Midnight, Mono…
- Quality: Auto / High / Balanced / Lite
- Animation intensity
- Card tilt, art glow, ripple, stagger, background animation
- One-click presets: Cinematic · Focus · Battery · Minimal

---

## How to Run

1. Download `Aurora-Music-v3.3.5-GFX19.5.html`
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari)

Or serve it locally:

```bash
npx serve .
```

No installation or build required. Everything stays on your device.

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Play / Pause |
| `←` / `→` | Seek ±5s (Shift = ±30s) |
| `0` – `9` | Jump to 0% – 90% |
| `↑` / `↓` | Volume |
| `M` | Mute |
| `S` | Shuffle |
| `R` | Cycle Repeat |
| `F` | Favorite |
| `N` / `P` | Next / Previous |
| `[` / `]` | Decrease / Increase speed |
| `/` | Focus search |
| `U` | Open Upload Center |
| `Ctrl/Cmd + K` | Command Palette |

---

## Technical Notes

- All data is stored locally (`localStorage` + `IndexedDB`)
- Nothing is uploaded to any server
- Single HTML file contains the complete app (HTML + CSS + JS)
- Works offline after first load
- Responsive (desktop + mobile)

---

## Screenshots

> Open the file in a browser to see the full visual experience (dark theme, glass panels, adaptive colours, visualizer, and motion effects).

---

## License

MIT — free to use, modify, and share.

---

**If you like this project, please give it a ⭐**
