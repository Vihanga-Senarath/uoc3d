# UOC3D

A lightweight browser-based 3D campus simulator built with **Three.js**, designed to get player movement working from day one using simple colored cube blocks before adding detailed models, landmarks, or extra features later.

## Architecture

The codebase separates plain simulation data and collision math from Three.js rendering and UI overlays:

- **Layout & Data (`src/data/`):** Stores campus block definitions (`id`, `name`, `x`, `z`, `w`, `h`, `d`, `color`) with no Three.js dependencies.
- **Simulation & Collision (`src/sim/`):** Tracks player state, keyboard/camera input, frame-clamped updates, and collision checks against campus blocks.
- **Scene & Rendering (`src/scene/`):** Sets up the Three.js scene, cartoon-friendly daylight lighting, shadows, ground plane, and mesh builders generated from layout entries.
- **HUD & UI (`src/ui/`):** Provides lightweight HTML/CSS overlays (such as building labels, controls hints, or quick-jump buttons) decoupled from the per-frame render loop.
- **Entry Point (`src/main.js`):** Initializes the scene, simulation, and UI, runs the animation loop, and handles resize events.

## Folder Structure

```text
uoc3d/
├── .github/
│   └── workflows/
│       └── deploy.yml          # Builds dist/ and deploys to GitHub Pages
├── index.html                  # Canvas mount and minimal HUD container
├── package.json
├── vite.config.js              # Sets base: './' for GitHub Pages subpaths
├── public/                     # Static assets (optional textures, models, icons)
└── src/
    ├── main.js                 # App bootstrap, loop, and resize wiring
    ├── data/
    │   └── campusLayout.js     # Array of campus cube blocks and landmarks
    ├── sim/
    │   ├── input.js            # Keyboard and pointer input state
    │   └── playerSim.js        # Player movement, camera rig, and box collision
    ├── scene/
    │   ├── createScene.js      # Scene, lighting, shadows, and ground plane
    │   └── buildCampus.js      # Converts layout entries into 3D meshes
    ├── ui/
    │   └── hud.js              # Building labels, controls hint, and quick actions
    └── styles/
        └── main.css            # Clean HUD styling over full-viewport canvas
```

## Local Development

1. Install dependencies:

   ```bash
   npm install
   ```

2. Start the local dev server:

   ```bash
   npm run dev
   ```

3. Build the production bundle into `dist/`:

   ```bash
   npm run build
   ```
