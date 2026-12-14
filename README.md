# 👁️ Computer Vision & AI Projects

The showcase site for five open-source projects built with OpenCV, YOLOv8, Tesseract, PyTorch and Streamlit. Each one has a live demo you can try in the browser.

**🌐 Site: https://ghostland-dev.github.io/opencv-projects/**

| Project | What it does | Try it |
|---|---|---|
| [🚗 Parking Spot Detector](https://github.com/ghostland-dev/parking-spot-detector) | Free / occupied parking spots from a photo (YOLOv8 + OpenCV) | [Live demo](https://huggingface.co/spaces/__HF_USER__/parking-spot-detector) |
| [🔍 Stream Text Blur](https://github.com/ghostland-dev/stream-text-blur) | Blurs sensitive text in stream frames (Tesseract + OpenCV) | [Live demo](https://huggingface.co/spaces/__HF_USER__/stream-text-blur) |
| [⛏️ Geo Exploration AI](https://github.com/ghostland-dev/geo-exploration-ai) | Multimodal geological analysis, 3D subsurface model, drilling optimization | [Live demo](https://huggingface.co/spaces/__HF_USER__/geo-exploration-ai) |
| [🧠 Creative AI Engine](https://github.com/ghostland-dev/creative-ai-engine) | Ideas, art briefs, poems, music and science concepts (PyTorch prototype) | [Live demo](https://huggingface.co/spaces/__HF_USER__/creative-ai-engine) |
| [🎥 PyQt Screen Recorder](https://github.com/ghostland-dev/pyqt-screen-recorder) | Desktop screen + microphone recorder (PyQt6 + OpenCV) | [Download](https://github.com/ghostland-dev/pyqt-screen-recorder/releases/latest) |

## How it's built

- A single static `index.html` with no build step and no dependencies, served by GitHub Pages from the `main` branch.
- **Try it here** opens the project's Hugging Face Space in an embedded window.
- To change the Hugging Face account, edit `HF_USER` at the top of the script in `index.html`.

Preview locally: `python -m http.server` then open http://localhost:8000.

## License

[MIT](LICENSE) · Made by **Ismail Mouyahada**
