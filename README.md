# Sketch Bros. — Hand-Drawn Notebook Platformer

A *Super Mario Bros.*-inspired 2D platformer rendered in a hand-drawn sketchbook art style using HTML5 Canvas and a multi-channel Web Audio synthesizer. Zero external dependencies or build steps — works out of the box locally or on **GitHub Pages**.

## Features
- **Hand-Drawn Ink & Watercolor Engine**: Organic double-inked lines, cross-hatch shading, graph-paper notebook backdrops with parallax doodles, and 6 FPS cel-animated character boil.
- **4 Playable Pages (Stages)**:
  - **1-1 Sunny Notebook Hills**: Classic grassy hills, `?` blocks, pipes, Goomba doodles, and Sketch-Turtles.
  - **1-2 Midnight Blueprint Caves**: Chalk-on-blueprint underground cavern with overhead brick ceilings and Koopa shell bowling.
  - **1-3 Sky Margin Citadel**: High-altitude cloud platforms, wooden bridges, and Piranha doodle plants.
  - **1-4 King Scribble's Keep (Boss Stage)**: Dark castle arena with bubbling ink-lava, a Bowser-inspired boss (**King Scribble**) with fire breath & HP bar, a collapsible bridge **Golden Axe**, and a royal **Wedding Ceremony** ending with **Princess Peachy**.
- **3-Heart Lifeline & Classic Mechanics**: 3-heart character health bar (plus retry lives), variable jump height, momentum & skid sparks, coyote time, jump buffering, Super Sketch Mushroom growth, Ink-Fire Flower projectile attacks, and brick breaking.
- **3-Channel Web Audio Soundtrack & SFX**: Procedural lead melody, bassline, and percussion for every world theme, hurry-up tempo, wedding march, master volume slider, and music/sound toggles.

## Controls
- **Move**: `←` / `→` or `A` / `D`
- **Jump**: `Space` / `↑` / `W` (hold for higher jump)
- **Run / Shoot Ink-Ball**: `Shift` / `X` / `Z`
- **Pause**: `P` or `Esc`
- **Mute**: `M`
- **Restart Level**: `R`

## Running Locally
Open `index.html` directly in a browser, or serve locally:

**Windows PowerShell** (no Node/Python required):
```powershell
powershell -ExecutionPolicy Bypass -File .\serve.ps1
```
Then open `http://localhost:8765/index.html`.

**Or with Python / Node**:
```bash
python -m http.server 8080
```

## Deploying on GitHub Pages
1. Upload all files in this folder to a GitHub repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Play live at `https://<your-username>.github.io/<repo-name>/`.
