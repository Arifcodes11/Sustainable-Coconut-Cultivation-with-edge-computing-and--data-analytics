# 🌴 CocoSmart

### Sustainable coconut cultivation with edge computing & data analytics

<p align="center">
  <a href="https://cocosmart-kappa.vercel.app"><b>🟢 Animated prototype — cocosmart-kappa.vercel.app</b></a>
</p>

<p align="center">
  <img src="docs/screenshots/cocosmart-preview.jpg" alt="CocoSmart animated prototype preview" width="680">
</p>

> **The intelligence lives in the grove, not in the cloud.**
> CocoSmart reads coconut maturity and leaf disease on an NVIDIA Jetson
> Nano installed on the farm in Tumkur, Karnataka — fully offline.

An academic major project (2024–25) by **Mohammed Arif**. The linked
site is an **animated recreation** of the hardware system: its sample
values are illustrative and labelled as such, never real farm data.

## 🥥 How the real system works

```text
drone / farm camera ──▶ Jetson Nano (edge AI) ──▶ Flask backend
soil sensors ─────────▶  YOLO maturity count        │
                         MobileNetV2 leaf health    ▼
                              React dashboard + English/Kannada advice
                              (optional cloud sync when online)
```

<p align="center">
  <img src="setup.png" alt="CocoSmart hardware setup with Jetson Nano" width="680">
</p>
<p align="center"><sub>The real hardware setup — Jetson Nano on site, not the animated prototype.</sub></p>

## ✨ What it does

- 🥥 **Maturity classification** — counts immature, tender, and mature
  coconuts per survey flight for harvest planning.
- 🍃 **Disease detection** — leaf blight, yellowing, wilt, and healthy.
- 📴 **Offline-first edge inference** — no internet required on the farm;
  connectivity is only for optional sync and remote viewing.
- 🗣 **Local-language recommendations** in English or Kannada.
- 📊 **React dashboard** for counts, health, and trends.

## 📈 Project-reported results

| Measure | Result |
|---|---|
| Coconut detection accuracy | 93% |
| Leaf-disease detection accuracy | 87% |
| Jetson Nano inference time | under 2 s / image |
| Dataset | 1,000+ labelled images from Tumkur farms (LabelImg) |

These figures are the project's own reported results, not independently
benchmarked. Maturity labels: immature / tender / mature. Disease
labels: leaf blight / yellowing / healthy / wilt.

## 🛠 Stack — in this repo vs. design

| Layer | In this repo |
|---|---|
| Detection | YOLO weights at repo root (`.pt` / `.onnx` / TensorRT `.engine`); YOLOv11 in the project design |
| Disease model | MobileNetV2 (`.h5` weights, [`disease.py`](disease.py)) |
| Backend | Flask + OpenCV ([`main.py`](main.py), [`disease.py`](disease.py)) |
| Dashboard | React + Vite in [`mjr/`](mjr/), Chart.js, Gemini-powered advice |
| Data sync | Firebase Realtime Database (supply your own service-account file — it is not in this repo) |
| Prototype | Three.js animated grove in [`prototype/`](prototype/), deployed on Vercel |

PostgreSQL/InfluxDB storage appears in the design; the code in this
repo syncs through Firebase.

## 🗂 Repository structure & known cleanup

| Path | What it is |
|---|---|
| [`prototype/`](prototype/) | Animated Three.js prototype deployed on Vercel |
| [`mjr/`](mjr/) | React + Vite dashboard |
| [`main.py`](main.py) / [`disease.py`](disease.py) | Flask edge services (Jetson Nano) |
| [`docs/`](docs/) | Screenshots |

Model weights currently live at the repo root, so cloning downloads
several large files. The weights actually referenced by the code are
`best.pt` and `newb.engine` (`main.py`), `Trained_models_coco_disease.h5`
(`disease.py`), and `newb.pt` (export script `new.py`). The remaining
root weights (`best.engine`, `best.onnx`, `coco_disease.h5`,
`newb.onnx`, `yolov5n.engine`, `yolov8n.*`) are unreferenced duplicates
queued for removal, along with the committed `node_modules/` — both need
a single git push rather than per-file deletes, and history will still
contain them until a separate history rewrite is approved. A root
`.gitignore` now prevents new copies from being committed. The Firebase
service-account file is intentionally not in this repo.

## 👤 Author

**Mohammed Arif** — Software Engineer · [@Arifcodes11](https://github.com/Arifcodes11)

*Kalpataru Nadu, read by edge AI. 🌴*
