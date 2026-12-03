# Aurora Music · v3.2 GFX-18

**Full-featured, single-file, client-side music player**

A complete music application that runs entirely in the browser — no build step, no backend, no external dependencies.

---

## What's New in v3.2

- Adaptive accent colour extracted from album artwork
- Improved sleep timer with fade-out
- Command palette (`Ctrl/Cmd + K`)
- Better Media Session support (seek ±10s, position reporting)
- Rotating artwork ring while playing
- Glass polish and micro-interaction improvements
- Bug fixes and stability improvements

---

## Features

### Player
- Full playback controls (play, pause, next, previous)
- Shuffle & Repeat (off / all / one)
- Playback speed control
- Sleep timer with automatic fade-out
- Volume + mute
- Media Session API (lock screen / system controls)
- Remembers last position

### Library & Playlists
- Search, filter by artist/genre, sorting
- List & grid views
- Create and manage playlists
- Drag-and-drop queue reordering

### Upload Center
- Drag & drop, folder select, URL import
- Chunked + resumable uploads
- Duplicate detection via checksum
- ID3 metadata + artwork extraction
- Waveform & loudness analysis

### Visualizer
- 5 modes: Bars, Radial, Waveform, Particles, Terrain
- Audio-reactive
- Performance mode

### Motion & Accessibility
- 40+ unique EFX animations with clear triggers
- Full `prefers-reduced-motion` support
- High contrast mode
- Keyboard-first navigation + screen reader announcements

---

## How to Run

1. Download `Aurora-Music-v3.2-GFX18.html`
2. Open it in any modern browser

Or serve it:

```bash
npx serve .
```

No installation or build required.

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Play / Pause |
| `←` / `→` | Seek ±5s (Shift = ±30s) |
| `0-9` | Seek to 0%–90% |
| `↑` / `↓` | Volume |
| `M` | Mute |
| `S` | Shuffle |
| `R` | Repeat |
| `F` | Favorite |
| `N` / `P` | Next / Previous |
| `[` / `]` | Decrease / Increase speed |
| `/` | Focus search |
| `U` | Upload Center |
| `Ctrl/Cmd + K` | Command Palette |

---

## Technical Notes

- Everything is stored locally (`localStorage` + `IndexedDB`)
- No data is sent to any server
- Single HTML file contains all CSS + JavaScript
- Works offline after first load

---

## License

MIT

---

**Star the repo** if you find it useful.
