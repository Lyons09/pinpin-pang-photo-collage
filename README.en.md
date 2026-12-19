<p align="center">
  <img src="./assets/icon.png" alt="PinPin PANG! Icon" width="76" />
  &nbsp;&nbsp;
  <img src="./assets/wordmark.png" alt="PinPin PANG!" width="260" />
</p>

<h1 align="center">拼拼PANG! (PinPin PANG!)</h1>

<p align="center">
  A free, clean, 100% client-side photo collage and long-stitch web app — <strong>every photo stays inside your browser and is never uploaded.</strong>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> | English
</p>

<p align="center">
  <a href="https://lyons09.github.io/pinpin-pang/"><strong>Live App → https://lyons09.github.io/pinpin-pang/</strong></a>
</p>

---

## Features

- **Multi-Photo Collages & Long-Stitch**: Built-in templates for 1–6 and 9 photos, plus seamless vertical/horizontal long-stitching (auto-appends new slots as you click photos).
- **Custom Grid Builder**: Visual grid editor with adjustable row/column weights and rectangular cell merging. Saved templates of any cell count remain accessible under the **Custom** tab.
- **Reusable Style Presets**: Save layout, aspect ratio, gap, padding, corner radius, background color, and fit mode, then apply them to any collage while keeping your placed photos.
- **Precise Framing Controls**: Drag inside a cell to pan with center & edge snapping plus a live minimap, zoom via scroll wheel or pinch, rotate 90°, flip horizontally, and toggle between **Fit** and **Fill**. Panning and swapping are separated to prevent accidental swaps when dragging near cell edges.
- **Batch Workflow & Built-in ZIP Export**: Create and organize multiple collages, use one-click **Fill in Order** / **Generate All**, and apply appearance settings across all collages. Includes a zero-dependency CRC32 ZIP builder, File System Access API support (Chrome/Edge), clipboard copy, Web Share, and embedded-iframe save fallbacks.
- **Auto Draft Recovery (IndexedDB)**: Automatically saves photo blobs and collage state to IndexedDB so you can restore unfinished work after refreshing or reopening the tab.
- **Mobile-First Experience**: Single-row compact header, large edge-to-edge sticky preview (`48dvh`, clean unobstructed unselected cells on touch), horizontal photo filmstrip with an inline **+ Add** tile, horizontal template/ratio strips, and a 5-tab bottom bar (Photos / Layout / Adjust / Style / Export).
- **30-Step Undo / Redo**: Full history stack with photo archiving so even removed photos can be restored.
- **Single-File, Zero Dependencies**: Everything lives in a single static `index.html` file — works offline right from your disk.

## Shortcuts & Tips

| Action | Description |
| :--- | :--- |
| Click a pool photo | Fill the next empty slot (auto-appends in long-stitch mode) |
| Drag inside a cell | Pan framing with center and edge magnetic snapping |
| Drag the swap handle / click **Swap** | Swap photos between two cells |
| Double-click a photo | Toggle between Fill and Fit |
| Scroll wheel / pinch | Zoom (on touch devices, tap a cell first to select it) |
| `Ctrl/Cmd + Z` / `Ctrl/Cmd + Shift + Z` | Undo / Redo |
| `Ctrl/Cmd + V` | Paste images directly from the clipboard |
| `Delete` / `Backspace` | Remove the selected cell's photo back to the pool |

## Formats & Privacy

- **Privacy**: All image decoding, canvas rendering, and ZIP packaging run strictly on your device. No backend, no uploads, no analytics.
- **Supported Formats**: JPG, PNG, and WebP everywhere. **HEIC/HEIF** decoding depends on browser support (native in Safari/iOS; if decoding fails in desktop Chrome/Edge, a persistent notice lists the affected files and recommends converting to JPG/PNG).
- **Quality & File Size**: Choose from Original / HD / Balanced / Small and JPG / PNG (transparent background supported). Output dimensions update live, with on-demand cached file-size estimation.

## Run Locally

Download [`index.html`](./index.html) and open it directly in any modern browser — no build step or server required.

> Note: The app UI is currently in Simplified Chinese.
