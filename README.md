# DTF Print Prep

Personal print-prep app for Petrol Burn Mfg DTF transfers (replaces DTPREP).
The whole app is one file: **`index.html`**. Open it in Chrome on Mac or Windows. There's nothing to install and it works offline.

## What it does
- Import GPT images (PNG, JPG, WEBP) or SVG files, and set the print size at true 300 DPI (Full Back preset = 13.5" / 34.3 cm wide)
- Remove the background, remove black, and clean up semi-transparent pixels (mask check makes sure every pixel is fully solid or fully clear)
- Halftones on the whole image or parts of it (brush, erase, color range), with linear or radial fades; round, ellipse, square, diamond, line, wave, cross, diffusion and worn cracked plastisol styles
- Color adjustments and look presets (built-in plus my own)
- Built-in vectorizer for easy designs (Vectorizer.AI link for the hard ones)
- Shirt preview in all American Apparel 2001CVC colors
- Export a transparent PNG at 300 DPI for uploadtransfers.com
- Mockups: realistic flat-lay product photos, neck tag on front views, tall 4:5 output, background swap
- Light/dark mode, fold-up sidebar sections

## Your saved stuff
Presets, settings and mockup blanks are saved **in the browser**, not in this repo.
They don't follow the file to another computer, browser, or web address.
To move them: **Back up everything** (Look presets section or Mockups > Blank shirts) → copy the `.json` file → **Restore backup** on the other side.

## Working on it
Start a Claude chat with: "work from the dtf-print-prep repo on GitHub."
GitHub is the master copy. Every change gets committed here, so any version can be rolled back.
