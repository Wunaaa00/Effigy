# Changelog

All notable changes to Effigy are listed here. Downloads for every version are on the [Releases](https://github.com/Wunaaa00/Effigy/releases) page.

## 1.0.1 — 13 December 2026

### Added
- **Updates inside Effigy.** When a new version is released, Effigy offers it in the corner of the window: download it while you keep working, and it installs the next time Effigy restarts. Choose Later or Skip this version, check any time from Help › Check for Updates, or turn checking off in Preferences. The portable copy opens the download page instead.
- **Layer › Layer via Cut** (Ctrl+Shift+J) moves the selected pixels onto a new layer in the same place, as one step.

### Fixed
- Cutting or copying from a layer with nothing inside the selection did nothing visible, while quietly emptying the clipboard and adding an empty step to History. It now says which layer it looked at, and leaves the clipboard and History alone. (This most often happened straight after pasting, when the pasted layer is the one selected.)
- Keyboard shortcuts were ignored on keyboards, remote desktops and on-screen keyboards that don't report which physical key was pressed.

## 1.0.0 — 10 December 2026

The first public release.

### Editing
- Layers with 27 blend modes, opacity, locking and painted layer masks.
- Fifteen kinds of adjustment layer, each with its own mask: brightness and contrast, levels, curves, exposure, vibrance, hue and saturation, colour balance, black and white, photo filter, channel mixer, invert, posterize, threshold, gradient map and colour lookup (`.cube`).
- Twenty filters with live previews, led by Develop: white balance, exposure, contrast, highlights, shadows, whites and blacks, texture, clarity, dehaze, vibrance, saturation, sharpening, noise reduction, colour grading, vignette, grain and an eight-band colour mixer.
- Seven built-in Develop looks, and presets you can save for any filter.
- Layer effects: drop shadow, inner shadow, outer and inner glow, bevel and emboss, stroke, colour overlay and gradient overlay.
- Smart objects that keep their original pixels and their filters, so transforms never soften them and filters stay editable.
- Text and shape layers that stay editable, and a pen tool for curves and corners.

### Painting and retouching
- Brush, pencil and eraser with six tips, pen pressure, smoothing, jitter, scatter, symmetry and saved presets.
- Clone stamp, healing brush, history brush, dodge, burn and sponge, blur and sharpen.
- Paint bucket, gradients, liquify and frequency separation.

### Selections and transforms
- Marquee, lasso, polygonal lasso, magic wand, Colour Range and quick mask.
- Feather, expand, contract, smooth and border.
- Free transform with scale, rotate, skew, distort and perspective; crop, image size, canvas size, rotate and flip.

### Camera RAW and colour
- Opens RAW files from almost every camera through the Camera RAW window: white balance, exposure, highlight recovery, noise reduction and colour space, set from the sensor's own data.
- Works in sRGB, Display P3, Adobe RGB or ProPhoto RGB, with true colours on wide-gamut screens and colour profiles read from and written into files.
- Histogram, waveform, RGB parade and vectorscope.

### Files
- Opens PNG, JPEG, WebP, AVIF, GIF, BMP, SVG, Photoshop (PSD and PSB) and RAW files.
- Saves layered Effigy projects; exports PNG, 16-bit PNG, JPEG, WebP and PSD.
- Recent pictures on the welcome screen and under File › Open Recent.

### Everything else
- Snapshots, a history panel and up to 200 undo steps.
- Actions: record what you do and play it back on another picture.
- Recovery copies of unsaved work, offered back after a crash.
- Preferences for every keyboard shortcut, undo steps, graphics memory, recovery copies and the colour space of new canvases.
- Three themes: Witchwood, Mistwood and Neutral Studio.
- A per-user installer (no admin rights needed) that opens `.effigy` projects in Effigy, and a portable zip.
