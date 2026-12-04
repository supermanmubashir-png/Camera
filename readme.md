# Camera

**Tagline:** Capture Beyond Limits.

A mobile-first, Samsung One UI-inspired camera PWA built with vanilla HTML, CSS and JavaScript.

## Files

- \`index.html\` — camera interface and application logic
- \`manifest.json\` — installable PWA metadata
- \`sw.js\` — offline application-shell cache
- \`readme.md\` — project documentation
- \`icon.png\` — your app icon asset (referenced, not included)

Add your own \`icon.png\` at the repository root. The manifest and HTML already reference it.

## Features in this first build

- Live front/rear camera preview with permission handling
- Photo capture using the active camera stream
- Video recording where MediaRecorder is supported
- Photo/video gallery stored in IndexedDB
- Favorites, sharing and downloads
- Basic photo adjustments and edited-copy saving
- Photo aspect-ratio choices
- Timer, grid, zoom controls and filters
- Theme/accent customization and persistent settings
- Settings import/export
- QR scanning where BarcodeDetector is available
- Basic document-capture entry point
- Installable PWA shell and offline app loading

## Run and install

Deploy the repository using GitHub Pages or another HTTPS host. Camera access requires a secure context (HTTPS) or localhost. Open the deployed site in a supported browser and grant camera permission.

On Android, use the browser's **Install app** or **Add to Home screen** option when available.

## Browser and hardware notes

This is a web application, not Samsung's native camera software. Actual camera resolution, zoom, torch, frame rates, stabilization, focus, exposure, HDR, RAW formats, simultaneous camera access and other advanced capabilities depend on the device and browser APIs.

The first build implements working browser-supported capture and storage paths. Some requested Galaxy-style modes are interface selections or basic software-assisted placeholders until their specialized processing is implemented. Unsupported hardware features must not be interpreted as available just because a mode is listed.

Captured media is stored in this browser's IndexedDB on this device. Clearing browser site data may remove it. Export important captures before clearing site data.

## Privacy

- Camera access starts only after the user presses **Start camera**.
- The live stream is stopped when the page is closed.
- Captures remain in local browser storage unless the user explicitly shares or downloads them.
- Location metadata is not added by this first build.
- No account or remote upload is required.

## Current limitations

- Panorama stitching, multi-frame night processing, true portrait segmentation, RAW capture, motion-photo pairing, single-take automation, dual-camera recording, hyperlapse timing, slow-motion capture controls, document edge detection, and full video editing are not yet implemented as native-quality workflows.
- The document scanner currently provides a capture entry point; crop/perspective correction is planned.
- Album creation currently provides a basic naming prompt; persistent album organization is planned.
- Some advanced controls are intentionally reported as device/browser-dependent.

## Tagline

**Capture Beyond Limits.**
