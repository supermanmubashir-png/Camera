# Camera

A universal, mobile-first Camera PWA using vanilla HTML, CSS and JavaScript. Its layout follows the supplied whiteboard sketch: customisable top shortcut strip, large live viewfinder, gallery / shutter / custom action row, and a configurable mode strip.

## Files
- `index.html` — app UI and logic
- `manifest.json` — installable PWA metadata
- `sw.js` — offline app-shell cache
- `readme.md` — project notes
- `icon.png` — simple camera glyph used by the app, manifest and shutter

## Included workflows
- Front/rear camera preview and photo capture
- Video recording through MediaRecorder where supported
- Local IndexedDB gallery, favourites, download and share
- Zoom selector from 0.6x through 100x, pinch-independent slider and presets
- Uses hardware zoom when the browser exposes it; digital crop is used beyond the available hardware range
- Flash/torch, timer, grid, tap-to-focus request, filters and aspect-ratio preferences
- Photo, Video, Portrait-style, Pro, Night, Panorama, Food, Burst, Single Take-style, Motion Photo-style, Slow Motion, Hyperlapse, Pro Video, Portrait Video, Dual Recording, Expert RAW-style, QR and document modes in a configurable mode list
- Reorderable / hideable modes, configurable top shortcuts, themes, accent, button sizing and transparency
- Settings export/import

## Compatibility and honesty
Camera access requires HTTPS (or localhost) and user permission. Supported features vary by device, operating system and browser. This is a web app, not Samsung's native camera stack. A 100x control can digitally crop/enlarge on devices without a suitable telephoto lens; it cannot create genuine 100x optical detail. RAW, APV, true HDR processing, native stabilisation, multi-camera recording, night multi-frame stacking, panorama stitching and other manufacturer-specific processing are not guaranteed by browser APIs. Mode entries are selectable workflows or entry points, not proof of native hardware support.

Media stays in the browser's IndexedDB on the device unless the user downloads or shares it. Clearing site data may remove saved captures. Camera permission is requested only after pressing Start camera.

## Deploy
Publish the repository with GitHub Pages or another HTTPS host, open it in a supported browser, grant camera permission and optionally install it from the browser menu.
