# vn1v3r50: Infinite Fractal Universe

*2010-2026 © Juan Tomoo 「 杜茂男」*

> "Navigation into the image that is a escatological vision about the universe taking the elements that defines the knowing physics, psychic, mistic, mythic and sensitive." — Original Concept Definition (2010)

## Overview

**vn1v3r50** is a procedural web artwork that explores the intersection of sacred geometry, recursive mathematics, and infinite 3D projection. Originally conceptualized in 2010 as a static high-resolution gigapixel composition, this 2026 iteration evolves the concept into a fully interactive, real-time generated 3D environment using WebGL technologies.

The artwork visualizes a "Cubic Sphere Rosette," a mathematical paradox where a recursive fractal gasket (reminiscent of Apollonian gaskets or gothic rose windows) is generated on the faces of a cube and projected onto a sphere. This projection creates an immersive, seamless 360-degree environment with eight distinct vanishing points (the corners of the cube) and six concentric poles (the faces), representing a kaleidoscope of infinite depth.

## Technical Implementation

The piece is built using **Three.js** and vanilla JavaScript, employing custom procedural geometry algorithms rather than pre-rendered assets.

### Key Algorithms:
1.  **Recursive Geometry Production**: A custom recursive function generates "Rosette" structures. Each iteration spawns child geometries at the vertices of the parent structure, creating a self-similar fractal pattern that theoretically extends to infinity. Parameters such as recursion depth, branching factor, and scaling ratio are exposed for real-time manipulation.
2.  **Spherical Projection Mapping**: The linear geometry is calculated on a normalized 2D plane (UV space) for each of the six faces of a virtual cube. These coordinates are then mapped to 3D space using a normalization vector technique ($v_{sphere} = v_{cube} / |v_{cube}|$), transforming the flat fractal grid into a perfect spherical shell.
3.  **Logarithmic Depth Layering**: To achieve the illusion of an infinite corridor, the system renders multiple concentric "shells" of the fractal geometry. The spacing and opacity of these shells follow a logarithmic scale, allowing the viewer to peer deep into the structure without visual clutter or z-fighting artifacts, supported by a logarithmic depth buffer.

## Usage

The application is a standalone static web page.

### Controls
*   **Navigation**: Click and drag (or touch and move) to rotate the camera 360° around the singularity.
*   **Zoom**: Mouse wheel scales the Field of View (FOV).
*   **Heads-Up Display (HUD)**:
    *   **Eye Icon**: Toggles the visibility of the entire interface for pure viewing.
    *   **Control Panel**: Allows real-time modification of the fractal parameters:
        *   *Structure*: Layer count and spacing.
        *   *Fractal Geometry*: Recursion depth, branching symmetry, and scale.
        *   *Animation*: Rotation speed and "breathing" pulse intensity.

## License

© 2010-2026 Juan Tomoo. All rights reserved.
[https://juantomoo.github.io/](https://juantomoo.github.io/)
