# spriteshop

![spriteshop pixelating a sunflower photo](screenshot.png)

**Live demo: [https://semajyllek.github.io/spriteshop](https://semajyllek.github.io/spriteshop/)**

Turn any image into a pixel sprite, then edit it using only the colours pulled out of it. Runs in your browser; images never leave your device.

## Features

- Upload or drag in an image; it is shrunk to a max size of 16–128 px
- Extracts a 4–32 colour palette (median cut) and maps every pixel to it
- Smooth resampling for photos, sharp for images that are already pixel art
- Pen, eraser, fill and colour picker, plus undo/redo and a grid toggle
- Add or remove palette colours (removed colours move to the nearest remaining one)
- Zoom with the − / Fit / + buttons, Ctrl/⌘ + scroll, or the `+` `-` `0` keys
- Save as a transparent PNG at 1×, 4×, 8× or 16×

Shortcuts: `B` pen, `E` erase, `G` fill, `I` pick, Ctrl/⌘+Z undo, Ctrl/⌘+Shift+Z redo.

## Run locally

It's a single `index.html` with no build step. Open it in a browser.

## Credits

Sample photo: [Sunflower close-up](https://commons.wikimedia.org/wiki/File:Sunflower_close-up15.jpg) by Alan Levine, CC0 (public domain), via Wikimedia Commons.
