# 4D Hypercube – Tesseract Visualization

A tesseract rotating through the fourth dimension, projected down to 3D.

**Live demo:** https://itzsomnath.github.io/4D-Hypercube/

## Overview

A hypercube has 16 corners in four dimensions. This sketch rotates them in the XY and ZW planes, projects them into 3D with a perspective projection, and joins them into the two cubes and connecting edges that make up a tesseract.

## Features

- 16 four-dimensional vertices with a custom `P4Vector` class
- XY and ZW rotation matrices
- 4D → 3D perspective projection
- Small matrix library (`matrix.js`) for the maths

## How it works

Each frame every vertex is multiplied by two 4 × 4 rotation matrices. Its `w` coordinate then sets the projection scale, `1 / (distance − w)`, so points further away in the fourth dimension shrink. The projected points are joined edge by edge.

## Built with

- JavaScript
- [p5.js](https://p5js.org/) (WEBGL mode)
- Matrix maths
- HTML
- CSS

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
4D-Hypercube/
├── index.html
├── style.css
├── sketch.js
├── matrix.js
├── P4Vector.js
└── README.md
```

## Credits

- Based on Coding Challenge #113 “4D Hypercube (Tesseract)” by Daniel Shiffman — The Coding Train.

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
