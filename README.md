<img width="1827" height="922" alt="image" src="https://github.com/user-attachments/assets/e5860510-e042-4150-bb4b-b662333b2cca" />

# Wizard Chess 3D

An interactive 3D Gothic Cathedral Wizard Chess web application built with React, TypeScript, Vite, and Three.js. Play single-player chess against an AI opponent on an ornate stone altar surrounded by flickering fire braziers, sculpted stone pieces, cinematic capture duels, stone-shatter debris physics, and a dramatic checkmate king-fall sequence.

## Features

- **3D Gothic Cathedral Sanctum**: Custom-lit cathedral environment with PMREM reflections, procedural stone realism shaders, twin flickering braziers with sculpted flame shaders, and camera collision boundaries.
- **Sculpted Stone Pieces**: Compressed glTF 2.0 assets (`.glb.gz.b64`) for Pawn, Rook, Knight, Bishop, Queen, and King, instantiated with distinct marble (White) and obsidian (Black) materials and skeletal animations.
- **Complete Chess Rules & AI**:
  - Full legal move validation including castling (kingside & queenside), en passant, pawn promotion, check detection, and checkmate/stalemate handling.
  - Built-in single-player AI opponent, side switching (**Play as White / Play as Black**), and instant **AI Move** trigger.
- **Cinematic Captures & Checkmate**:
  - Animated piece movement and melee capture choreography with dynamic duel camera framing and stone-shatter particle debris.
  - Checkmate overlay with a rigged king topple animation and **Replay King Fall** option.
- **Camera Presets & Free-Fly Navigation**:
  - Quick presets: **Player Cam**, **Overhead**, **Side**, and **Cathedral** (clicking the active preset flips orientation/side).
  - Desktop fly controls (`WASD` + `R`/`F`, Arrow keys) and `Shift`-drag axis locking.
- **Responsive HUD**: Floating desktop HUD and collapsible mobile control drawer with touch gesture support and a **Hide UI** (`H` / `U`) cinematic toggle.

## Tech Stack

- **UI & Build**: React 19, TypeScript, Vite
- **3D Engine**: Three.js (`OrbitControls`, `GLTFLoader`, `SkeletonUtils`, custom GLSL shaders)

## Getting Started

### Prerequisites

- Node.js 20+ (or compatible runtime) and `npm`

### Installation & Development

```bash
npm install
npm run dev
```

The development server runs on `http://localhost:3000`.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server on port `3000` |
| `npm run build` | Build the production bundle to `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run TypeScript type checking (`tsc --noEmit`) |
| `node --test test/applet.test.mjs` | Verify HUD requirements and integrity of all `.glb.gz.b64` 3D assets |

## Controls

### Mouse & Touch
- **Click / Tap Piece**: Select a piece and highlight legal squares; click/tap a highlighted square to move.
- **Left-Drag / 1-Finger Drag**: Orbit camera around the board.
- **Right-Drag / 2-Finger Drag**: Pan camera.
- **Scroll / Pinch**: Zoom in and out.
- **Hold `Shift` + Drag**: Lock orbit or pan movement to a single axis (horizontal or vertical).

### Keyboard Shortcuts
- `W` / `A` / `S` / `D`: Move camera horizontally
- `R` / `F`: Raise / lower camera elevation
- `Arrow Keys`: Rotate camera yaw and pitch
- `H` or `U`: Toggle HUD visibility

## Project Structure

```text
├── index.html                    # Entry HTML & OpenGraph metadata
├── metadata.json                 # Applet metadata
├── package.json                  # Dependencies and npm scripts
├── public/
│   └── assets/glb/               # Base64-encoded gzipped GLB 3D models
│       ├── option8_cathedral.glb.gz.b64
│       ├── pawn_white.glb.gz.b64
│       ├── rook_white.glb.gz.b64
│       ├── knight_white.glb.gz.b64
│       ├── bishop_white.glb.gz.b64
│       ├── queen_white.glb.gz.b64
│       └── king_white.glb.gz.b64
├── src/
│   ├── App.tsx                   # HUD, loading overlay, mobile drawer & checkmate UI
│   ├── main.tsx                  # React root mount
│   ├── styles.css                # HUD, responsive sheet, and overlay styles
│   └── wizardChessEngine.js      # Three.js scene, shaders, asset loader, chess rules & AI
└── test/
    └── applet.test.mjs           # Node test suite for UI controls and GLB assets
```
