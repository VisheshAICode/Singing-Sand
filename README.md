# Singing Sand

**Sound has a shape. Here, sand draws it.**

260,000 grains of golden sand fall onto a disc of black glass. Play a note and the disc vibrates: the grains are thrown off the parts that move and collect along the lines that stay still. Every pitch leaves a different mandala. At the end, the sand lifts off in a vortex and settles into a floating golden orb.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- 260,000 grains simulated one by one: gravity, friction, hops and collisions with the disc
- Five notes, five patterns, with 6, 8, 10, 12 and 8-fold symmetry
- **Sing to it:** turn on the microphone, hold a note, and your pitch chooses the pattern
- Levitation: the same wave idea in 3D, using the six axes of an icosahedron
- Ray-traced glass disc with reflections, HDR glow, depth of field and film-style colour
- Works on desktop and phone sizes, with keyboard, buttons, mouse and touch

## Technologies

HTML, CSS, JavaScript, WebGL2 (GLSL shaders) and the Web Audio API.

## Dependencies

None. No libraries, no build step, no internet connection. You need a current version of Chrome, Edge or Firefox with graphics acceleration turned on.

## Installation

Unzip `Singing_Sand.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`.

**Local server** (best for the microphone), from inside the `Singing_Sand` folder:

```bash
python -m http.server 5173
```

Then open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| `1` to `5` | Play a note: 196, 294, 392, 490 or 588 Hz |
| `L` | Levitate the sand into the orb |
| `M` | Microphone on or off. Hold one note and watch |
| `Space` | Play the automatic performance from the start |
| Drag | Orbit the camera |
| Scroll | Zoom |

Browsers stay silent until you press a key or button, so the first automatic performance has no sound. Press `Space` to watch it again with sound.

**Slow computer?** Use fewer grains: `http://localhost:5173/?n=100000`

## Project structure

```
Singing_Sand/
├── index.html          page and buttons
├── style.css           look of the page
├── README.md
└── src/
    ├── resonance.js    standing-wave maths
    ├── sand.js         grain physics and the orb
    ├── stage.js        WebGL2 renderer and shaders
    ├── voice.js        tones and microphone pitch detection
    └── main.js         performance, camera and controls
```

## How it works

1. `standingWave(k, fold)` adds plane waves that share one wavenumber `k`. The sum is an exact solution of the wave equation. A higher pitch means a larger `k` and a finer pattern.
2. A grain on a moving part of the disc is kicked into the air. A grain on a still line stays there. After a second or two, most of the sand is on the still lines.
3. This is the effect Ernst Chladni showed with real plates. The project is an artistic simulation: the symmetry of each note is chosen by design, not measured from a real plate.

## Make it yours

- Notes and patterns: edit `NOTES` in `src/resonance.js`
- Gravity and orb size: `GRAVITY` and `ORB` in `src/sand.js`
- Sand colours: `rest` and `busy` in the grain shader in `src/stage.js`
- Timing of the performance: `ACTS` in `src/main.js`
