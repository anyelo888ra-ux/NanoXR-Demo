# NanoXR OS — 3D Virtual Hotel

An explorable real-time 3D room rendered with Three.js and WebGL. The desktop experience and immersive WebXR experience share the same 3D scene.

## Real 3D scene
- Full 3D hotel room geometry: floor, walls, ceiling, panoramic window, bed, nightstands and lighting.
- A procedural 3D city skyline outside the window.
- 3D desk, monitor, PC, keyboard, television and console.
- Animated 3D test cube on the desk.
- Camera movement with WASD / arrow keys and mouse look (click the scene to capture the pointer).
- Shift to move faster; Tab hides or restores the HUD and app dock.
- Local time controls the city sky and day / dusk / night lighting.

## WebXR
- Uses Three.js WebXR renderer for stereoscopic immersive VR.
- Requests an immersive-vr session only when the browser reports a compatible XR runtime.
- 3D controller models follow WebXR controller grip poses.
- Requests optional hand-tracking support and displays hand-joint markers when the runtime provides XR hand input.
- Thumbsticks provide smooth locomotion; controller trigger toggles the interface.
- VR requires a compatible headset/runtime, browser support and HTTPS. A controller emulator alone is not a headset runtime and cannot guarantee immersive VR.

## Applications
- Apps, Browser, Test Cube, Settings and GitHub launcher.
- Browser opens external pages in a new tab when embedding is unavailable; it does not bypass website or network restrictions.
- The 3D launcher panel is part of the world; the dock and utility panels are desktop HUD controls.

## Performance and privacy
- Uses the device's local clock; it does not request geolocation.
- Three.js is loaded as an ES module from jsDelivr.
- Rendering quality is capped to a device pixel ratio of 1.5 to reduce load on modest hardware.
- The city is a procedural visual environment, not a live city feed or weather forecast.

## Live demo
https://anyelo888ra-ux.github.io/NanoXR-Demo/

## NanoXR engine CDN
The existing NanoXR WebGL2 test engine remains available separately:
```js
import { NanoXR } from 'https://cdn.jsdelivr.net/gh/anyelo888ra-ux/NanoXR@main/nanoxr.js';
```
