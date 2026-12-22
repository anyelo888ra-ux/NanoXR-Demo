# NanoXR-Demo

Interactive playground for the public [NanoXR engine](https://github.com/anyelo888ra-ux/NanoXR).

## Live demo
Enable GitHub Pages in **Settings → Pages → Deploy from a branch → main → /(root)**.

## Features
- Real WebGL2 animated 3D scene.
- Ultra Low / Low / Medium / High quality presets.
- Adaptive render-resolution scaling based on measured frame times.
- Browser-exposed device profile estimates (not exact hardware/VRAM detection).
- WebXR immersive-VR capability check and launch.
- Local benchmark comparing fixed resolution with adaptive resolution.
- Responsive control panel and live engine version.

## Public JavaScript CDN

The demo imports the engine as an ES module from jsDelivr:

```js
import { NanoXR } from 'https://cdn.jsdelivr.net/gh/anyelo888ra-ux/NanoXR@main/nanoxr.js';
```

This follows the latest commit on `main`. For production apps, prefer a versioned release URL after a GitHub Release exists:

```js
import { NanoXR } from 'https://cdn.jsdelivr.net/gh/anyelo888ra-ux/NanoXR@vX.Y.Z/nanoxr.js';
```

The NanoXR repository's **NanoXR Release** GitHub Action creates version tags/releases and prints the versioned CDN URL. The demo stays on `@main` until a release tag has been published and verified.

## Run locally
ES modules require HTTP/HTTPS (not a direct `file://` URL):

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## Benchmark notes
The benchmark is an indicative local comparison, not a universal score. Browser tabs, thermal throttling, power mode and background apps affect results. Run multiple times under similar conditions.

## WebXR
Immersive VR requires a compatible headset/browser and a secure context (HTTPS or localhost). Desktop 3D mode is not the same as stereoscopic VR.

## License
MIT. See LICENSE.
