# Tempera Cell Matrix (TCM)

![version](https://img.shields.io/badge/version-2.71-blue)
[![License: TCM Software License](https://img.shields.io/badge/license-TCM%20Software%20License-green)](https://github.com/Patronix-music/tempera-cell-matrix/blob/v2.71/LICENSE)
![platform](https://img.shields.io/badge/platform-Web%20Audio-orange)

TCM is a fast browser-based sample matrix for building **Beetlecrab Tempera-ready** `.canvas` files. Slice and tune samples, bring loops with different tempos to one BPM while keeping their pitch, and shape your mix with Volume and Pan. Export WAV files and ZIP presets directly from TCM.

👉 **Live app:**  
https://patronix-music.github.io/tempera-cell-matrix/

![TCM Wave Editor](./screenshots/matrix-overview.png)
---

## 🎄 TCM v2.71 · Christmas Update 🎄

A festive roundup of the biggest changes from **v2.22 to v2.71**.

- 🔁 **Loop mode** — Preview loops in sync with pitch preserved, mix with Volume and Pan, and press `P` to stop or resume. Dashed borders show queued, playing and paused loops.

- 🎚️ **Solo, Mute and timed stops** — Press `S` to solo a chosen loop. Solo, Mute and individual loop stops can sync to the next bar, beat or 1/16 note. Toggle twice before the boundary to cancel.

- 🧩 **Arrange your loops** — Clear your loop choices, keep only the chosen samples, or close gaps from R1C1. All three tools support Undo and Redo.

- 🎹 **Take your mix to Tempera** — Megabreak exports Volume and Pan. The built-in `.canvas` remembers your chosen loops so they start when loaded on Tempera.

- 🎛️ **Megabreak Target BPM** — Bring mixed-tempo loops to one BPM with pitch preserved, across 8, 16, 32 or 64 loops and their supported bar lengths.

- 🎛️ **Loop fill per cell** — Press F to switch between silence and repeating whole bars. Changes land on the next loop boundary and carry over to Megabreak, Quick Save, Recovery and preset ZIPs.

- 🎄 **Three Christmas palettes** — Click the TCM logo for Kerstboom, Gingerbread and IJsgrot. All ten palettes have matching header gradients and Inspector colors.

- ✨ **A cleaner workspace** — A more compact header and Loop Inspector, better filename BPM detection, automatic cell names and sample durations at a glance.

- 💾 **Pick up where you left off** — Quick Save, Recovery and preset ZIPs remember your Loop settings and chosen cells.

- 🔁 **Tighter time-stretching** — Loop mode and Megabreak preserve pitch, keep drum attacks clearer and respect the selected loop boundaries.

- 🎹 **Cleaner Tempera exports** — Megabreak retains more high end and applies −4 dB of gain for headroom. Canvas mipmaps are now built directly from the full-resolution track.

 - 👀 **Mini-waves show what plays** — Bar markers, hatched silence and dimmed repeats make it easy to see how each loop fills its slot.

🎁 Merry Christmas and happy looping!
---

## 🔥 TCM v2.21 🔥

A quick roundup of the changes from **v2.16 to v2.21**.

### 🆕 New

- 🎛️ **Bars/cell** — Set the matrix length from **¼ to 8 bars per cell**.
- 🧠 **Project naming** — TCM remembers your export name and restores it through Quick Save & Recovery. The shorter tab title shows `TCM — Project name`, with a leading `•` when you’ve made changes since your last export.

### 🛠️ Bug fixes

- **v2.16** — Fixed Reverse selection, zoom and mini-wave display. Recovery restores audio across all overflow cells.
- **v2.18** — After Recovery, default mini-wave selections follow Bars/cell again. Manual trims keep their length.
- **v2.19** — Reset in the Wave Editor makes the default selection follow BPM and Bars/cell again.

---

## 🔥 TCM v2.15 🔥

A Megabreak-focused update with flexible loop layouts and smoother exporting.

### Main new features:

- 🧩 **Megabreak** — Build 8 Tempera tracks from 64, 32, 16 or 8 loops.
- 🍫 **Bars per loop** — Choose 1, 2, 4 or 8 bars per loop for longer phrases.
- 🎲 **Flexible Random fill** — Choose 64/32/16/8 cells from one button.

### 🛠️ Fixes & improvements

Cleaner Megabreak controls, safer Safari loading, older-preset Tempo fixes and clearer filter warnings.

📍 **Tempera note:** Loop 1 (TCM column 1 / cell 1) starts at the bottom-left cell on Tempera. **Base note: -12.**

---

## What TCM can do

TCM gives you an **8 × 8 sample matrix** for preparing individual sounds, building loop sets, and exporting to Tempera or other samplers.

### Sample matrix workflow

- Load samples into individual cells or fill a column with **Load 8**.
- Fill 8, 16, 32 or 64 cells with **Random**. Reuse **Random Sources** folders and spot repeated samples with duplicate highlighting.
- Protect cells, rows or columns with locks. Use **Auto preview** to hear samples as you move through the matrix.

### Editing and slicing

- Adjust **Volume**, fades, **Reverse**, **Mute**, **Trim/Fit** and **Cell Pitch** per cell. Use the compact **Tuner** for fine pitch adjustments.
- Apply **Auto fade** or **Normalize**, edit groups with multi-select, and undo common edits.
- Trim precisely in the **Wave Editor** with zoom and optional zero-crossing **Snap**.
- Split a sample across eight cells with the **Slice Editor**, or place custom In/Out points across the matrix with **Matrix Slicer**.
- Keep a long recording in one cell or use **Overflow**, **Overflow + Fit** or **Overflow + Tune** to spread it across cells with seamless export boundaries.

### Timing and Loop mode

- Use **Tempo** and **Bars/cell** to set the length of untouched cell selections. **Loop prep** fits and slices a loop to the BPM grid, **Fit all** prepares loaded samples for timed playback, and **Remix** rearranges a column.
- Switch to **Loop mode** to hear loops at a shared **Target BPM** while keeping their pitch. New loops join on beat one of the next bar.
- Shape the mix with per-cell **Volume** and **Pan**. Dashed borders show queued, playing and paused loops. Press **P** to stop or resume your selection.

### Megabreak for Tempera

- Build a Tempera `.canvas` from **8, 16, 32 or 64 loops**, with up to **8 bars per loop** depending on the layout.
- Use **Target BPM** to bring mixed-tempo loops together with pitch preserved. Start from the first bar, pick random bars, or use **All bars** for up to four canvases.
- Export your **Volume** and **Pan** mix. The built-in canvas can also save your selected loops as held keys, ready to play when loaded on Tempera.

### Import and export

- Export columns or the full matrix as WAV or ZIP, or export directly to a Tempera `.canvas`. Use an existing `.canvas` as a settings template if you like.
- Share **template-only presets** or portable **preset ZIPs** with embedded samples. Relink sample folders when needed and use filename templates to include cell names.
- **Quick Save**, **Recovery** and **preset ZIPs** remember your Loop settings and selected cells so you can resume where you left off.

### Sampler grid export

- Combine loaded cells into one evenly sliced **Grid WAV** with 4, 8, 16, 32 or 64 slices. Empty cells are skipped automatically.
- Choose **48 kHz** or **44.1 kHz** for Digitakt II Grid Machine, MPC, Force, SP-404MKII, Octatrack, Polyend Tracker/Play or 1010music Blackbox workflows.

### Interface

- Runs in the browser on desktop and tablet, with built-in Help, shortcuts and release notes.
- Click the **TCM logo** to cycle through ten palettes with matching header gradients and Inspector colors.
---

## 📸 Screenshots

### Main 8x8 Matrix
![TCM Wave Editor](./screenshots/matrix-overview.png)

### Matrix Slicer
![TCM Wave Editor](./screenshots/matrix-slicer.png)

### Megabreak Export
![TCM Wave Editor](./screenshots/matrix-megabreak.png)

### Slice Editor
![TCM Slice Editor](./screenshots/slice-editor.png)

### Wave Editor
![TCM Wave Editor](./screenshots/wave-editor.png)

---
## 📄 License

© 2026 Patronix-music

TCM is free to use, including for commercial music production. You can release, sell, or monetize your own music and audio made with TCM, provided you have the rights to the material you use.

You can share TCM and modified versions for free under the [TCM Software License](LICENSE). Selling the app, selling a modified version, or charging for access requires written permission from Patronix-music.

Versions originally released under the MIT License retain their original terms.

[![License: TCM Software License](https://img.shields.io/badge/license-TCM%20Software%20License-97ca00?style=flat)](LICENSE)
