# Gargantua — WebGL Point-Line Black Hole

A standalone, zero-dependency WebGL generative art piece depicting an *Interstellar*-inspired black hole (**Gargantua**), crafted with a delicate point-cloud, tangent filament, and gossamer webbing aesthetic.

## Screenshots

| Full Accretion & Lensing View | Equatorial Shear & Filament Detail | Orbital Parallax Perspective |
| :---: | :---: | :---: |
| ![Gargantua View 1](Screenshots/Gargantula1.png) | ![Gargantua View 2](Screenshots/Gargantula2.png) | ![Gargantua View 3](Screenshots/Gargantula3.png) |

## Features

* **Pure Raw WebGL:** Built from scratch in a single self-contained HTML file with custom vertex and fragment shaders—zero external libraries or frameworks.
* **Point-Line-Filament Architecture:**
  * **Opaque Point Cloud (`gl.POINTS`):** Dense 3D particle surfaces with subtle grain sparkle, temperature shading, and seeded per-vertex variation.
  * **Gossamer Webbing (`gl.LINES`):** Low-alpha translucent filaments connecting matched depth bands for delicate parallax and spatial structure.
  * **Plasma & Shear Filaments (`gl.LINES`):** Two-vertex base-to-tip hair strands streaming along orbital tangents and outer corona edges with depth-biased rendering.
* **Relativistic Visuals:**
  * Central event horizon shadow occluding background geometry.
  * Differential Keplerian-inspired orbital swirl across the equatorial accretion disk.
  * Iconic gravitational lensing arch bending light over and under the black hole shadow.
  * Doppler-shifted color palette transitioning from white-gold and amber-cream to burnt orange, copper-crimson, and deep charcoal.
* **Interactive & Responsive:** Smooth mouse/pointer parallax tilt, gentle idle camera drift, `Spacebar` pause/resume toggle, deterministic seeded PRNG, and high-DPI Retina scaling.

## Controls

| Input | Action |
| :--- | :--- |
| **Mouse / Pointer Move** | Smoothly tilt and orbit the camera perspective |
| **Spacebar** | Pause or resume the real-time animation |

## Getting Started

Because the project has no build step or external dependencies, running it locally takes seconds:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PrathameshDalavi06/gargantua-webgl.git
   cd gargantua-webgl
   ```

2. **Open in browser:**
   Double-click `index.html` (or serve it with any local static server such as `npx serve .` or VS Code Live Server).

## Project Structure

```text
├── index.html          # Complete WebGL shaders, geometry generator, and render loop
├── Gargantula1.png     # Preview capture 1
├── Gargantula2.png     # Preview capture 2
├── Gargantula3.png     # Preview capture 3
└── README.md
```

## Author

**Prathamesh Dalavi**

* GitHub: [@PrathameshDalavi06](https://github.com/PrathameshDalavi06)

## License

This project is open-source and available under the [MIT License](LICENSE).
