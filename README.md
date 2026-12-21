# KINETIC

A procedural visual engine for experimental graphics, image processing, and generative motion — running entirely in the browser.

[Live Demo](https://nawal-io.github.io/kinetik/)

## Overview

KINETIC is an interactive creative coding tool that transforms images, videos, and live camera feeds into customizable visual compositions.

It combines computational image processing, procedural graphics, real-time animation, and audio-reactive effects within a single browser-based workspace.

No installation, external frameworks, or backend services required.

## Features

- Image, video, and webcam input
- Interactive before-and-after comparison
- Topographic contour generation
- Sobel edge detection
- Vector fields and geometric patterns
- Halftone and experimental dithering
- Procedural motion and frame feedback
- Audio-reactive visualization
- Layer ordering, visibility, and opacity controls
- Custom color grading and blending modes
- Local preset management and JSON import/export
- PNG, GIF, and video export
- Multiple aspect ratios
- Keyboard-accessible command palette
- Built-in English and Indonesian documentation

## Technical Implementation

| Component | Technology |
| --- | --- |
| Interface | HTML5, CSS3, Vanilla JavaScript |
| Rendering | Canvas 2D, OffscreenCanvas |
| Background processing | Web Workers |
| Contour generation | Marching Squares |
| Edge detection | Sobel operator |
| Dithering | Bayer, Atkinson, Floyd–Steinberg |
| Audio processing | Web Audio API |
| Video recording | MediaRecorder API |
| Media capture | MediaDevices API |
| Preset storage | Local Storage |

## Architecture

The application is delivered as a self-contained HTML file, with rendering logic, interface components, and worker code embedded in the document.

Image analysis and visual rendering are handled through a Web Worker and OffscreenCanvas, separating computational workloads from the main interface.

Media processing takes place locally in the browser.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/nawal-io/kinetik.git
cd kinetik
```

Open `index.html` in a modern browser.

Alternatively, run a local server:

```bash
python -m http.server 8000
```

Then visit:

http://localhost:8000

## Workflow

1. Import an image or video, or enable the webcam.
2. Adjust procedural effects and visual parameters.
3. Experiment with colors, layers, and motion.
4. Compare the original and processed results.
5. Save a preset or export the composition.

Press `Ctrl + K` or `Cmd + K` to open the command palette.

## Browser Compatibility

A modern Chromium-based browser is recommended.

Webcam and microphone access require HTTPS or localhost. Video export formats depend on the browser's supported codecs.

## Author

Nawal

- [Portfolio](https://nawal-io.github.io/)
- [GitHub](https://github.com/nawal-io)
