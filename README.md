# NanoXR OS — Virtual Hotel

A lightweight browser-based 3D hotel room and virtual desktop built with NanoXR.

## Room features
- Hotel-style room with bed, desk, window and city skyline.
- Desktop PC monitor with a Windows-inspired NanoXR desktop and shortcuts to the same app launcher.
- TV and decorative game console.
- Local clock shown in the room, city window and PC taskbar.
- Automatic lighting based on the visitor device's local time: daytime, sunrise/sunset and night.
- Manual lighting override in Settings.
- WebGL2 test cube, performance panel, browser launcher and GitHub shortcut.
- Desktop movement, fullscreen and WebXR entry when supported.

## Time and privacy
The room uses the browser's local Date clock and does not request geolocation or send time data to a server. The city view is a stylized procedural skyline, not a live camera feed or real weather service.

## VR status
The room is currently a desktop-friendly 3D-styled scene. The PC, bed, TV, console and controllers are visual scene elements. They are not yet individually tracked 3D objects in a fully navigable WebXR hotel. Real controller tracking and stereoscopic room rendering remain future work.

## Browser limitations
The browser launcher opens pages externally when they refuse iframe embedding. It does not bypass site, network, CORS or login restrictions.

## Live demo
https://anyelo888ra-ux.github.io/NanoXR-Demo/

## Engine CDN
```js
import { NanoXR } from 'https://cdn.jsdelivr.net/gh/anyelo888ra-ux/NanoXR@main/nanoxr.js';
```
