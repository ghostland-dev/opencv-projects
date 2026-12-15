# 👁️ Computer Vision & AI Projects

The showcase site for five open-source projects built with OpenCV, YOLOv8, Tesseract, PyTorch and Streamlit. Each one has a live demo you can try in the browser.

**🌐 Site: https://ghostland-dev.github.io/opencv-projects/**

| Project | What it does | Try it |
|---|---|---|
| [🚗 Parking Spot Detector](https://github.com/ghostland-dev/parking-spot-detector) | Free / occupied parking spots from a photo (YOLOv8 + OpenCV) | [Live demo](https://ghostland-dev.github.io/parking-spot-detector/) |
| [🔍 Stream Text Blur](https://github.com/ghostland-dev/stream-text-blur) | Blurs sensitive text in stream frames (Tesseract + OpenCV) | [Live demo](https://ghostland-dev.github.io/stream-text-blur/) |
| [⛏️ Geo Exploration AI](https://github.com/ghostland-dev/geo-exploration-ai) | Multimodal geological analysis, 3D subsurface model, drilling optimization | [Live demo](https://ghostland-dev.github.io/geo-exploration-ai/) |
| [🧠 Creative AI Engine](https://github.com/ghostland-dev/creative-ai-engine) | Ideas, art briefs, poems, music and science concepts (PyTorch prototype) | [Live demo](https://ghostland-dev.github.io/creative-ai-engine/) |
| [🎥 PyQt Screen Recorder](https://github.com/ghostland-dev/pyqt-screen-recorder) | Desktop screen + microphone recorder (PyQt6 + OpenCV) | [Download](https://ghostland-dev.github.io/pyqt-screen-recorder/) |

## How it's built

- A single static `index.html` with no build step and no dependencies, served by GitHub Pages from the `main` branch.
- Each project deploys its own demo to its GitHub Pages site (`ghostland-dev.github.io/<repo>/`) with a workflow in its repo. **Try it here** opens that demo in an embedded window.
- Parking, Stream Text Blur and Geo run fully in the browser (ONNX Runtime Web, Tesseract.js, stlite). Creative AI Engine calls its API on Hugging Face, because PyTorch can't run in the browser.
- `HF_USER` at the top of the script in `index.html` sets the Hugging Face account. While it is the placeholder, the Hugging Face buttons are hidden.

Preview locally: `python -m http.server` then open http://localhost:8000.

## License

[MIT](LICENSE) · Made by **Ismail Mouyahada**
