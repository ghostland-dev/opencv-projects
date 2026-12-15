# Computer Vision & AI Projects

[![Author](https://img.shields.io/badge/Author-Ismail%20Mouyahada-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ismail-mouyahada)

The showcase site for five open-source projects built with OpenCV, YOLO11, Tesseract, PyTorch and Streamlit. Each one has a live demo you can try in the browser.

**Site: https://ghostland-dev.github.io/opencv-projects/**

| Project | What it does | Try it |
|---|---|---|
| [Parking Spot Detector](https://github.com/ghostland-dev/parking-spot-detector) | Free / occupied parking spots from a photo (YOLO11 + OpenCV) | [Live demo](https://ghostland-dev.github.io/parking-spot-detector/) |
| [Stream Text Blur](https://github.com/ghostland-dev/stream-text-blur) | Blurs sensitive text in stream frames (Tesseract + OpenCV) | [Live demo](https://ghostland-dev.github.io/stream-text-blur/) |
| [Geo Exploration AI](https://github.com/ghostland-dev/geo-exploration-ai) | Multimodal geological analysis, 3D subsurface model, drilling optimization | [Live demo](https://ghostland-dev.github.io/geo-exploration-ai/) |
| [Creative AI Engine](https://github.com/ghostland-dev/creative-ai-engine) | Ideas, art briefs, poems, music and science concepts (PyTorch prototype) | [Live demo](https://ghostland-dev.github.io/creative-ai-engine/) |
| [PyQt Screen Recorder](https://github.com/ghostland-dev/pyqt-screen-recorder) | Desktop screen + microphone recorder (PyQt6 + OpenCV) | [Download](https://ghostland-dev.github.io/pyqt-screen-recorder/) |

## How it's built

- A single static `index.html`, served by GitHub Pages from the `main` branch. Each project deploys its own demo to `ghostland-dev.github.io/<repo>/` with a workflow in its repo; **Play here** opens it in a window.
- **Shared progress.** Every demo loads [`kit/arcade.js`](kit/arcade.js): a top bar with XP, levels and 21 badges. All demos live on the same origin, so progress is shared through `localStorage` and this page updates live (the `storage` event) while you play in the embedded window. Nothing is sent anywhere.
- Parking, Stream Text Blur and Geo run fully in the browser (ONNX Runtime Web, Tesseract.js, stlite). Creative AI Engine needs PyTorch, so its page shows an offline preview with real pre-generated outputs (run it locally for your own prompts). The recorder has an in-browser version plus desktop downloads.

Preview locally: `python -m http.server` then open http://localhost:8000.

## License

[MIT](LICENSE)

## Author

**Ismail Mouyahada**, software engineer and DevOps engineer: CI/CD, Kubernetes, cloud platforms and open-source security tools. Open to DevOps, platform engineering and software roles.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ismail--mouyahada-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ismail-mouyahada)
[![GitHub](https://img.shields.io/badge/GitHub-ghostland--dev-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ghostland-dev)
[![Website](https://img.shields.io/badge/Website-ismail--mouyahada.com-111111?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.ismail-mouyahada.com)

