# 🌴 CocoSmart — Sustainable Coconut Cultivation with Edge Computing and Data Analytics

<p align="center"><a href="https://cocosmart-kappa.vercel.app"><b>🟢 Animated prototype — cocosmart-kappa.vercel.app</b></a></p>

<p align="center"><img src="docs/screenshots/cocosmart-preview.jpg" alt="CocoSmart preview" width="680"></p>

> **Animated prototype — hardware system, works offline on Jetson Nano.** The real system runs on an NVIDIA Jetson Nano on the farm, fed by a drone/camera and soil sensors in Tumkur, Karnataka — fully offline, no cloud required. The linked site is an animated recreation of that system; its sample output is illustrative and labelled as such, never real farm data.

*Academic major project (2024–25) by Mohammed Arif.*

## 📌 Abstract

Coconut cultivation in Tumkur faces challenges such as unpredictable yield, disease outbreaks, water stress, and lack of data-driven farming practices. This project proposes a smart system that uses AI models, deployed on edge devices like Jetson Nano, to detect coconut maturity and diseases from images, forecast yield using analytics, and generate local-language recommendations using LLMs. A web dashboard allows farmers and stakeholders to view actionable insights in real-time.

---

## 🎯 Key Features

- **Coconut Maturity Classification**: Identifies and counts coconuts at different stages (immature, tender, mature).
- **Disease Detection**: Identifies common diseases affecting coconut leaves (e.g., leaf blight, yellowing).
- **Edge Computing**: Real-time processing on Jetson Nano using onboard AI models.
- **LLM-Powered Recommendations**: Provides personalized suggestions in English or Kannada based on detected conditions.
- **React Dashboard**: A modern frontend interface to visualize the processed insights from the farm.

---

## 🧱 System Architecture

A drone or camera captures images of the coconut trees. These are processed on the edge device (Jetson Nano), which runs trained AI models (YOLOv11 for maturity, MobileNetV2 for disease). Results are sent to a backend (Flask) and displayed on a React dashboard. A large language model interprets the results and provides localized farming advice.

<p align="center"><img src="setup.png" width="680" alt="CocoSmart hardware setup with Jetson Nano"></p>
<p align="center"><sub>Real hardware setup — Jetson Nano edge device (not the animated prototype)</sub></p>

---

## 🌿 Technologies Used

| Layer              | Technologies                         |
|--------------------|--------------------------------------|
| Object Detection   | YOLO (Ultralytics, TensorRT `.engine` on Jetson Nano; YOLOv11 in design) |
| Disease Detection  | MobileNetV2                          |
| Edge Hardware      | NVIDIA Jetson Nano                   |
| Backend            | Flask (in repo: `main.py`, `disease.py`) |
| Frontend           | React.js                             |
| Data / sync        | Firebase Realtime Database (in repo code); PostgreSQL / InfluxDB in design |
| LLM Integration    | OpenAI GPT / Google Gemini API       |
| Tools              | LabelImg, Git, Postman, Netlify, etc.|

---

## 📊 Results

| Parameter                     | Performance            |
|------------------------------|------------------------|
| Coconut Detection Accuracy   | 93%                    |
| Disease Detection Accuracy   | 87%                    |
| Jetson Nano Inference Time   | Under 2 seconds        |
| Dashboard Update Speed       | Real-time (1s latency) |
| LLM Response Time            | 2–3 seconds            |

---

## 📂 Dataset Overview

- ✅ 1000+ labeled coconut images captured from Tumkur farms.
- ✅ Manually annotated using LabelImg.
- ✅ Labels for maturity: Immature, Tender, Mature.
- ✅ Labels for disease: Leaf blight, Yellowing, Healthy, Wilt.

---

## 🗺️ Regional Impact – Tumkur (Kalpataru Nadu)

- 🥥 Major contributor to Karnataka’s coconut yield.
- 🚱 Faces drought and climate stress.
- 📉 Approx. 28% yield gap due to poor diagnosis and timing.
- 🌱 This project directly assists farmers with timely, AI-based decisions in a localized format.

---

---

## 🖥️ Animated prototype (this repo's `prototype/`)

Single-page site in [`prototype/`](prototype/) — Three.js 3D coconut grove with a scanning drone, Inter/Sora typography, vanilla JS — deployed at [cocosmart-kappa.vercel.app](https://cocosmart-kappa.vercel.app). It recreates how the hardware system looks and works; sample values are illustrative. See [`prototype/README.md`](prototype/README.md).

## Author

**Mohammed Arif** — [@Arifcodes11](https://github.com/Arifcodes11)

---

© 2024–2025 Mohammed Arif. All rights reserved.
