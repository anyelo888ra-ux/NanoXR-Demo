# NanoXR OS

A browser-based virtual home built with the NanoXR WebGL2 / WebXR engine.

## Live demo
https://anyelo888ra-ux.github.io/NanoXR-Demo/

## Included
- A stylized 3D virtual room with a desk, monitor, window and decorative controller models.
- App dock and application launcher.
- Test Cube and Performance Lab.
- Browser launcher that opens sites in a normal tab when embedding is unavailable.
- GitHub shortcut to https://github.com/anyelo888ra-ux.
- Virtual keyboard shown when an input field receives focus.
- Desktop movement with WASD and view rotation with Q/E.
- Fullscreen and WebXR immersive-VR entry when supported.

## Notes and limitations
- The room is currently a desktop 3D-styled environment; its decorative controllers are not yet live-tracked hands.
- Actual stereoscopic VR requires a compatible headset/browser, HTTPS and WebXR support.
- The browser does not bypass Google, iframe, CORS, login or network restrictions. Sites that block embedding open externally.
- The 360° Space entry is an early exploration mode, not a full panoramic 360° scene yet.
- Device profile and FPS are estimates and vary with browser and hardware.

## Engine CDN
```js
import { NanoXR } from 'https://cdn.jsdelivr.net/gh/anyelo888ra-ux/NanoXR@main/nanoxr.js';
```

## Local run
Serve this folder over HTTP/HTTPS, for example:
```bash
python -m http.server 8000
```
