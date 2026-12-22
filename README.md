# NanoXR-Demo

Interactive playground for the [NanoXR engine](https://github.com/anyelo888ra-ux/NanoXR).

## Features
- Interactive WebGL2 scene.
- Ultra Low / Low / Medium / High quality presets.
- Optional adaptive resolution scaling.
- Browser-exposed device profile estimates.
- WebXR immersive-VR support check and launch button.
- Same-device benchmark comparing fixed quality and adaptive scaling.

## Run locally
Serve this folder from a local web server (ES modules need HTTP/HTTPS):

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## GitHub Pages
In repository Settings → Pages, choose Deploy from a branch, select main and / (root), then save. The demo imports NanoXR from jsDelivr: https://cdn.jsdelivr.net/gh/anyelo888ra-ux/NanoXR@main/nanoxr.js. CDN updates may take a short time.

## Benchmark notes
Results are local indicative measurements, not a universal score. Browser tabs, power mode, thermal throttling and background apps affect results.

## WebXR
Real immersive VR requires a compatible headset/browser and HTTPS (or localhost). Desktop 3D mode works without a headset and is not equivalent to stereoscopic VR.

## License
MIT. See LICENSE.
