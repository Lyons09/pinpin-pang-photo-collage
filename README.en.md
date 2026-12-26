<p align="center">
  <img src="./assets/icon.png" alt="PINPIN-PANG! Icon" width="76" />
  &nbsp;&nbsp;
  <img src="./assets/wordmark.png" alt="PINPIN-PANG!" width="260" />
</p>

<h1 align="center">PINPIN-PANG! (拼拼PANG!)</h1>

<p align="center">
  <strong>A local-first, single-file HTML photo collage &amp; batch stitching tool for desktop workflows.</strong><br />
  Batch import · Make multiple collages · Effortless adjustments · Export all at once — 100% in your browser, zero uploads.
</p>

<p align="center">
  <a href="./README.md">简体中文</a> | <a href="./README.zh-TW.md">繁體中文</a> | English
</p>

<p align="center">
  <a href="https://pinpinpang.dpdns.org/"><strong>Open Online → pinpinpang.dpdns.org</strong></a>
  &nbsp;·&nbsp;
  <a href="https://lyons09.github.io/pinpin-pang-photo-collage/">GitHub Pages Mirror</a>
</p>

<p align="center">
  <img src="./assets/preview-en.jpg" alt="PINPIN-PANG! Desktop Interface" width="100%" />
</p>

---

## Why I Built This

After culling and editing a batch of photos in desktop software like Lightroom, you often just want a lightweight tool to stitch them into collages — and a zero-install, single-file HTML app that runs completely locally is a great fit.

**PINPIN-PANG!** is built specifically for that desktop workflow: **Batch Import → Pick Layout → Fine-Tune → Make Multiple Collages → Batch Export**, keeping every step fast and effortless. Decorative extras like fancy text and stickers are intentionally left to more specialized tools.

## Quick Demo

<p align="center">
  <img src="./assets/demo.gif" alt="PINPIN-PANG! batch import, cell adjust, and auto-fill demo" width="100%" />
</p>

## Key Highlights

### 1. Local-First, Opens Instantly
- **Zero uploads, zero tracking**: Decoding, rendering, and ZIP packaging all run locally in your browser — originals never leave your computer.
- **Single-file &amp; offline-ready**: The entire app is one standalone [`index.html`](./index.html); use it online or download and open it offline anytime.

### 2. Batch Import → Multi-Collage → One-Click Export
- **Import whole batches**: Multi-select, drag and drop, or paste straight from your clipboard (`Ctrl/Cmd + V`).
- **Multi-collage tracking**: Edit multiple collages side by side; photos are automatically tagged *Used / Unused* with a one-click *Unused* filter.
- **Sequential auto-fill**: Fill the active collage in pool order, or click **Generate All** to turn every unused photo into collages in one go using your current layout.
- **Style sync &amp; batch ZIP**: Sync appearance across all collages in one click, then download individually or as a single ZIP (Chrome / Edge support folder selection).

### 3. Rich Layouts &amp; Custom Grids
- **Everyday templates**: Built-in layouts for 1–6 &amp; 9 photos, plus seamless vertical/horizontal long stitching (auto-adds slots as you click).
- **Visual custom grid editor**: Adjust row/column weights and merge any rectangular cells to create unlimited local layouts.
- **Style presets**: Save your favorite layout, ratio, spacing, radius, and background, then switch presets without losing placed photos.

### 4. Fast, Intuitive Cell Adjustments
- **Fine-tune position &amp; snap guides**: Drag right inside each cell with magnetic center/edge guides and a live minimap.
- **Wheel zoom, rotate &amp; flip**: Smooth mouse-wheel zooming, 90° rotation, and horizontal flip.
- **Double-click Fill ↔ Fit**: **Double-click** any photo to instantly toggle between *Fill* and *Fit*.
- **Easy swapping**: Drag the top-right **Swap** handle or use the toolbar button to swap photos between cells.

### 5. Built-In Safety Nets
- **30-step Undo / Redo**: Covers layout changes, adjustments, and deleted photos.
- **Auto-draft recovery**: Progress auto-saves to local IndexedDB so you can restore your work after a refresh or accidental close.

## Quick Controls

| Action | Result |
| :--- | :--- |
| Click a photo in the pool | Fills the next empty slot (long-stitch mode auto-adds slots) |
| Drag inside a cell | Pan &amp; reframe (with center &amp; edge snap guides) |
| **Double-click a photo** | Toggle **Fill ↔ Fit** |
| **Scroll wheel** / pinch | Zoom photo |
| Drag the top-right **Swap** handle | Swap photos between two cells |
| `Ctrl/Cmd + V` | Paste images straight from the clipboard |
| `Ctrl/Cmd + Z` / `Ctrl/Cmd + Shift + Z` | Undo / Redo (up to 30 steps) |
| `Delete` / `Backspace` | Remove the photo from the selected cell |

## Formats, Quality &amp; Usage Notes

- **Supported formats**: JPG / PNG / WebP work across all browsers. **HEIC / HEIF** decoding depends on your browser (native on Safari / iOS; desktop Chrome / Edge will show a clear prompt to convert to JPG/PNG if unsupported).
- **Output quality**: Four presets (*Original / High / Balanced / Compact*) and JPG / PNG (with transparent background support), live pixel dimensions, and on-demand file size estimates.
- **Offline use**: Download [`index.html`](./index.html) and open it directly in any modern browser.
- **Platform note**: Designed primarily for **desktop browsers**. It also opens on mobile browsers, though the mobile web experience is fairly basic — desktop is recommended for heavy batch collaging.
