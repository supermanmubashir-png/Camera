# Camera

A phone-first camera PWA built with vanilla HTML, CSS and JavaScript, following the supplied sketch: a large live viewfinder, compact customizable control bars, a central shutter using `icon.png`, and separate full-screen Gallery and Settings pages. There is no bottom navigation.

## Files
- `index.html` — app UI and logic
- `manifest.json` — installable PWA metadata
- `sw.js` — offline app-shell cache
- `readme.md` — project notes
- `icon.png` — simple camera icon

## Interface
- Phone-only layout; desktop-width screens show a phone-only notice
- Full-screen Settings and Gallery pages
- Real light and dark themes, plus accent and control-size customization
- Customizable/reorderable camera modes and upper shortcut bar
- Compact controls designed to keep the viewfinder large and prevent clipping
- Settings include camera-device selection when the browser exposes multiple video inputs

## Hardware zoom
- The zoom control uses the active camera track's native `getCapabilities().zoom` range and `applyConstraints({ zoom })`.
- The selector only exposes values inside the phone/browser-reported range, up to 10×.
- No CSS magnification or software crop is used to pretend a higher zoom level exists. Photo capture saves the full camera frame without a digital zoom crop.
- 0.5× appears only if the active camera reports a native zoom minimum at or below 0.5×. A phone may expose its ultra-wide lens as a separate camera device instead; use Active camera in Settings if the browser lists it.
- **Hardware zoom is not a guarantee of optical zoom.** The browser may expose a camera's sensor crop or hybrid zoom as its native zoom control. Standard web APIs do not reliably identify which zoom steps are optical. A genuine optical 0.5×–10× experience requires phone hardware and camera-driver support.

## Capture and performance
- Requests 60 FPS where supported; actual frame rate is shown from camera settings.
- Photo, Video, Portrait-style, Pro-style, Night-style, Panorama, Food, Burst, Single Take-style, Motion Photo-style, Slow Motion, Hyperlapse, Pro Video, Portrait Video, Dual Recording, Director's View-style, Super Steady-style, HDR10+ Video-style, Log Video-style, Expert RAW-style, document scanning and QR scanning entry points.
- Flash/torch, timer, grid, tap-to-focus request, filters, exposure request and local IndexedDB gallery.

## Compatibility
This is a universal browser PWA, not Samsung's native camera stack. The phone, camera driver and browser decide which cameras, hardware zoom range, frame rates, resolution, torch, focus, exposure and white-balance controls are available. Unsupported controls are not simulated as working hardware features. Samsung-specific computational photography such as true Expert RAW, multi-frame Nightography, native HDR10+, native Super Steady processing, simultaneous multi-camera recording, real Director's View and manufacturer AI editing cannot be reproduced identically through standard browser APIs.

Camera access requires HTTPS (or localhost) and user permission. Captures remain in browser storage unless downloaded or shared. Clearing site data may remove them.

## Deploy
Publish with GitHub Pages or another HTTPS host, open on a phone in a supported browser, grant camera permission and optionally install from the browser menu.
