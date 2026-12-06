# Camera

A mobile-first camera PWA using the supplied Galaxy S26 Ultra / One UI 9.5-inspired interface as its visual foundation. Built with vanilla HTML, CSS and JavaScript.

## Files
- `index.html` — camera interface and browser camera engine
- `manifest.json` — installable PWA metadata
- `sw.js` — offline app-shell cache
- `readme.md` — project notes
- `icon.png` — app icon asset referenced by the app and manifest

## Camera features
- Live camera preview with no continuously redrawn simulation canvas
- Photo capture at the active camera's delivered frame resolution
- Real video recording using MediaRecorder
- Camera switching, device selection, timer, grid, level toggle, aspect-ratio controls, filters, tap-to-focus requests, torch when exposed, pinch-to-zoom and hardware zoom when exposed
- Burst and Single Take-style photo sequences, panorama capture assistance, QR detection when BarcodeDetector exists, and document capture workflow
- Pro panel for supported exposure, focus and zoom controls
- Local IndexedDB gallery with photo/video playback, download, share and delete
- Settings for target frame rate, image quality, selfie mirroring, wake lock, watermark and viewfinder options

## Important hardware limits
This is a browser PWA, not Samsung's native Camera app. The browser and camera driver determine which lenses, frame rates, resolutions, zoom range, torch, focus, exposure and white-balance controls are available. The app detects and uses exposed capabilities rather than pretending unsupported features work.

A real 0.5× ultra-wide view requires the phone/browser to expose an ultra-wide camera device or a genuine hardware zoom range. A PWA cannot unlock hidden lenses or guarantee optical zoom. Similarly, Samsung-native 200MP capture, multi-frame Nightography, Expert RAW, HDR10+, native Super Steady, AI Object Eraser, Generative Edit, real multi-camera Director's View and simultaneous front/rear recording require Samsung's native camera stack or specialized hardware APIs and cannot be reproduced faithfully by standard web APIs.

Slow-motion and hyperlapse modes record from the actual camera stream. Their real capture frame rate is limited by what the browser/device can deliver; the app does not claim 960 FPS or 8K unless the hardware actually provides it. Panorama mode provides capture assistance but browser-native panorama stitching is not included.

## Performance
The preview is a direct hardware-decoded video element. There is no animated fake sensor scene or perpetual canvas redraw. Heavy processing happens only when a photo is captured. The app requests the selected target FPS and falls back gracefully if the camera rejects it.

## Install and privacy
Camera access requires HTTPS (or localhost) and permission. Captures are stored locally in this browser's IndexedDB until downloaded/shared or deleted. Clearing browser site data can remove the local gallery. No account or cloud upload is required.
