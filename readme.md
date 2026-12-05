# Camera

A universal, mobile-first Camera PWA built with vanilla HTML, CSS and JavaScript. The camera screen follows the supplied whiteboard sketch: a large viewfinder, compact controls, customizable upper and lower shortcut strips, a central shutter using `icon.png`, and a small gallery shortcut.

## Files
- `index.html` — app UI and logic
- `manifest.json` — installable PWA metadata
- `sw.js` — offline app-shell cache
- `readme.md` — project notes
- `icon.png` — simple camera icon used by the app and manifest

## Interface
- No bottom navigation bar
- Camera viewfinder takes priority; compact controls sit around it
- Settings opens as a separate full-screen page with a back-to-camera control
- Gallery opens as a separate full-screen page
- Customizable/reorderable camera modes and upper shortcuts
- Theme, accent, button sizing, transparency, grid and viewfinder preferences

## Camera features and modes
Photo, Video, Portrait-style, Pro, Night, Panorama, Food, Burst, Single Take-style, Motion Photo-style, Slow Motion, Super Slow Motion, Hyperlapse, Pro Video, Portrait Video, Dual Recording, Director's View-style, Super Steady-style, HDR10+ video-style, Log video-style, Expert RAW-style, Virtual Aperture-style, Astrophoto-style, document scanning and QR scanning entry points.

- Zoom selector up to 100x. The app uses hardware zoom if exposed by the browser, then digital crop for the remaining range.
- Requests 60 FPS by default for the preview and video capture where supported. A 30 FPS and Auto option are available.
- Flash/torch, timer, grid, tap-to-focus request, filters, exposure request and aspect-ratio preferences.
- Local IndexedDB gallery, favourites, download, share and export/import settings.

## Compatibility and limitations
This is a universal PWA, not Samsung's native camera stack. The browser and phone determine available camera lenses, optical zoom, maximum resolution, frame rate, torch, focus, exposure and white-balance controls. A 60 FPS request is a target, not a guarantee: some cameras or browsers will provide 30 FPS or another supported rate. 100x zoom can be digital enlargement and cannot reproduce the detail of a true telephoto system.

Samsung-specific computational photography such as true Expert RAW, multi-frame Nightography, native HDR10+, native Super Steady processing, simultaneous multi-camera recording, real Director's View, and manufacturer AI editing cannot be recreated identically through standard browser camera APIs. Mode entries are available as universal workflows/starting points, not a promise that every device supports the native Samsung implementation.

Camera access requires HTTPS (or localhost) and user permission. Captures stay in browser storage on the device unless downloaded or shared. Clearing site data may remove them.

## Deploy
Publish with GitHub Pages or another HTTPS host, open in a supported browser, grant camera permission and optionally install from the browser menu.
