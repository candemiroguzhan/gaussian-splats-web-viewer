# Gaussian Splats Web Viewer 🌐

[![Stars](https://img.shields.io/github/stars/candemiroguzhan/gaussian-splats-web-viewer?style=social)](https://github.com/candemiroguzhan/gaussian-splats-web-viewer) [![Forks](https://img.shields.io/github/forks/candemiroguzhan/gaussian-splats-web-viewer?style=social)](https://github.com/candemiroguzhan/gaussian-splats-web-viewer) [![Issues](https://img.shields.io/github/issues/candemiroguzhan/gaussian-splats-web-viewer)](https://github.com/candemiroguzhan/gaussian-splats-web-viewer/issues) [![Contributors](https://img.shields.io/github/contributors/candemiroguzhan/gaussian-splats-web-viewer)](https://github.com/candemiroguzhan/gaussian-splats-web-viewer/graphs/contributors) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE) ![WebGL2](https://img.shields.io/badge/WebGL2-supported-blue)

A lightweight browser-based viewer for visualizing 3D Gaussian splat data produced by Apple Sharp (ml-sharp). Built with Vite and Three.js, this project demonstrates how ML-generated Gaussian splats can be served locally and rendered interactively in a modern web environment.

> Note: Badge URLs assume the GitHub repository is `https://github.com/candemiroguzhan/gaussian-splats-web-viewer`. If your repo is located under a different owner or name, tell me and I'll update the badges.

## ✨ Features

- 📦 Load and render Gaussian splat `.ply` files in the browser
- ⚡ Three.js / WebGL2-based real-time rendering
- 🧭 Interactive camera controls (orbit, pan, zoom)
- 🧰 Simple, dependency-light setup for rapid testing and prototyping

## 🧪 Technology

- Apple Sharp (ml-sharp) — Gaussian splat generation (source pipeline)
- Three.js — WebGL rendering
- Vite — Development server and bundler
- JavaScript (ES Modules) — Application code
- WebGL2 — Graphics backend

## 📁 Project structure

```
├─ index.html
├─ package.json
├─ public/
│  └─ goksu.ply         # example Gaussian splat file used by the viewer
├─ src/
│  ├─ main.js           # viewer entry point and configuration
│  ├─ counter.js
│  └─ style.css
└─ LICENSE
```

Notes:
- The example `.ply` file is located in `public/goksu.ply`. Replace it with your own Gaussian splat file or update `src/main.js` to point to a different path.

## 📋 Requirements

- Node.js 18+ (recommended)
- A modern browser with WebGL2 support

## ⚙️ Installation

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL provided by Vite (typically `http://localhost:5173`) to view the scene.

## ▶️ Usage

- Place your Gaussian splat `.ply` file in the `public/` directory or host it from a static server.
- Edit `src/main.js` if you need to change the file path or camera defaults.
- Start the dev server and interact with the scene in the browser.

## ⚙️ Configuration

Small viewer parameters (initial camera position, model path, rendering options) are defined in `src/main.js`. For large scenes or production deployments, consider adding streaming, level-of-detail, or server-driven pagination.

## 🤝 Contributing

Contributions and improvements are welcome. You can:

- Open issues for bugs or feature requests
- Submit pull requests with fixes or enhancements

Please respect third-party licenses when adding new dependencies.

## 👤 Author

Oğuzhan CANDEMİR — Geospatial Software Developer

GitHub: [@candemiroguzhan](https://github.com/candemiroguzhan)

## 📄 License

This project is licensed under the MIT License — see the `LICENSE` file for details.

---

## ⭐ Support

If you find this project useful:

- Star the repository ⭐
- Share feedback
- Contribute enhancements

Thank you for your support!
