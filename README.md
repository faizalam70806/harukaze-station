<div align="center">

# 春風駅 · Harukaze Station

**A little country railway station in cherry-blossom season, built as an interactive low-poly 3D diorama.**

[![Live demo](https://img.shields.io/badge/▶_live_demo-open_in_browser-ff7aa8?style=for-the-badge)](https://faizalam70806.github.io/harukaze-station/)

![three.js r160](https://img.shields.io/badge/three.js-r160-000000?logo=threedotjs&logoColor=white)
![Single HTML file](https://img.shields.io/badge/single_file-~75_KB-5fb4e8)
![No build step](https://img.shields.io/badge/build_step-none-8bc34a)
![License: MIT](https://img.shields.io/badge/license-MIT-f4b400)

<a href="https://faizalam70806.github.io/harukaze-station/"><img src="assets/demo.webp" alt="The local train glides out of the tunnel and into Harukaze Station while the diorama slowly turns" width="820"></a>

</div>

A two-car local train rolls out of the hills, stops at a sleepy single-track halt, opens its doors and heads off again, while the crossing bells ring, the barriers come down and cherry petals drift across a floating block of turf. Switch to night and the windows, street lamps and headlights come on under the stars.

Everything is one HTML file. There are no models or image files: every shape is built in code and every texture, from the grass to the station signs, is painted onto a `<canvas>` when the page loads.

## Gallery

<table>
  <tr>
    <td><img src="assets/day.jpg" alt="The whole diorama by day: hills, tunnels, station, crossing and village on a floating block"></td>
    <td><img src="assets/night.jpg" alt="The same view at night with lit windows, lamps and a full moon"></td>
  </tr>
  <tr>
    <td><img src="assets/platform.jpg" alt="Close-up of the platform, the はるかぜ name board and the train waiting at the station"></td>
    <td><img src="assets/crossing.jpg" alt="The level crossing with its striped barrier lowered as the train passes"></td>
  </tr>
  <tr>
    <td colspan="2"><img src="assets/night-crossing.jpg" alt="The level crossing at night, its red lamps glowing while the lit train passes"></td>
  </tr>
</table>

## What's in the scene

- **The station.** A platform with a yellow tactile strip, a shelter with a corrugated roof, benches, a hanging clock that keeps your local time, vending machines, bins and lamps. The station building has a teal gable roof and a 春風駅 sign, and the name board reads はるかぜ / Harukaze, with Sakurada and Minamino as the next stops.
- **The railway.** One track running between two concrete tunnel portals cut into the hills, with overhead wires on catenary masts.
- **The level crossing.** Striped poles, a crossbuck, alternating red lamps, barrier arms that lower and lift, and 止まれ painted on the road.
- **The village.** Houses, a vegetable patch, utility poles with sagging wires, bushes, a fence, and cherry trees dropping petals onto the grass.
- **The train.** A white and pink two-car set with a pantograph. It runs a 32-second timetable: arrive, stop, open the doors, close them, depart, and vanish into the far tunnel.

## Controls

| | |
|---|---|
| **Drag** | Look around the diorama |
| **Scroll / pinch** | Zoom in and out |
| **Day / Night** | Switch the lighting |
| **Orbit** | Start or stop the slow automatic turn |
| **Train** | Call the next train now |

It works on phones too: the layout and the starting view adapt to a narrow portrait screen.

## How it's made

- **[Three.js](https://threejs.org/) r160**, loaded as ES modules from jsDelivr through an import map. No bundler, no npm, nothing to install.
- **Toon shading.** Every surface uses `MeshToonMaterial` with a three-step gradient, and `OutlineEffect` draws the ink lines. Soft shadows come from a single sun.
- **Canvas-painted textures.** The grass, road markings, signs, clock face, vending machines and warning stripes are all drawn with the 2D canvas API at load time.
- **Merged scenery.** The scene is built as an ordinary object tree, then all static meshes are merged by material, and single-colour parts are folded into one vertex-coloured material. The many small parts end up as about 19 meshes, which keeps it smooth on phones.
- **About 460 instanced petals** drift and settle across the block in a single draw call.
- **Tunnel clipping.** Clipping planes hide the train (and its shadow) as it enters each portal, so it really looks like it disappears into the hill.
- **Seeded randomness.** Tree shapes, petal spots and other small variations come from a seeded random generator, so the diorama looks the same on every load.
- **Night mode** fades in stars, lit windows, point lights with soft glow sprites on the lamps, glowing crossing lamps and the train's headlights.
- **Reduced motion.** If your system asks for less motion, the auto-orbit and drifting petals stay still, the day/night switch is instant, and trains only run when you press **Train**.

## Run it locally

Download or clone the repo and open `index.html` in a modern browser. If your browser blocks modules from a local file, serve the folder instead:

```bash
git clone https://github.com/faizalam70806/harukaze-station.git
cd harukaze-station
python3 -m http.server 8000
```

Then open <http://localhost:8000>. An internet connection is needed the first time, to fetch Three.js and the Zen Maru Gothic font.

## Browser support

Any recent desktop or mobile browser with WebGL and import maps: Chrome, Edge, Firefox, and Safari 16.4 or newer.

## Like it?

If the little train made you smile, a ⭐ helps other people find it. Ideas, bug reports and screenshots of it running on your device are welcome in [Issues](https://github.com/faizalam70806/harukaze-station/issues).

## License

[MIT](LICENSE). Use it, remix it, put it on your desk.
