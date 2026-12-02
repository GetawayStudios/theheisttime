# THE HEIST TIME — Zero Build 0.2

Browser-based 3D voxel-style battle royale, solo vs 39 bots. No building. WebGL via pinned Three.js 0.170.0 CDN (internet required at startup). No Unity or build step.

## Run
Serve repository root via GitHub Pages or a local HTTP server. ES modules cannot reliably run from file://. Quality selector controls rendering distance and pixel ratio. Desktop WASD, mouse, click, E, R, Space, Shift. Touch joystick, drag canvas to aim, action buttons.

## Structure
- js/config.js constants
- js/world/terrain.js procedural chunks, cover and collision
- js/input/controls.js desktop and touch
- js/game/combat.js combat, healing, reload
- js/ai/bots.js state-based perception, combat, cover, loot, storm escape
- js/render/renderer.js instanced meshes, distance and camera-frustum culling
- js/main.js game lifecycle

Prototype: AI is heuristic, not machine learning or full navmesh. No multiplayer. No building. Browser/device performance and actual play testing not yet verified.
