CHICKEN FARM SIMULATOR 3D — Android-friendly first-person prototype

Files:
- index.html: playable game
- farm.glb: your uploaded 3D farm model
- chickens.glb: your uploaded rooster/hen model

How to run:
1. Keep all three files in the same folder on a web host (GitHub Pages works).
2. Open the hosted index.html in Chrome. The game loads Three.js from a CDN, so internet is required.
3. On Android: drag on the right side of the screen to look around; use the bottom-left joystick to walk. Use the buttons on the right to collect, sell, feed, and shop.
4. On desktop: click the game, use WASD/arrow keys and mouse to look around. Press E to collect.

Game loop:
- Hens lay eggs over time.
- Feed hens to speed up egg production.
- Sell eggs for ₹20 each.
- Buy roosters, hens, or hatching eggs in the shop. Bought hatching eggs hatch after 30 seconds.

Note: This is a playable browser prototype, not a compiled APK. You can host it first, then wrap it as an Android app / APK. The supplied chicken GLB is used as the bird model and scaled automatically.
