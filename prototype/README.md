# CocoSmart — Animated Prototype

A single-file, animated **prototype demo** of CocoSmart, Mohammed Arif's academic
project (2024–25) for sustainable coconut cultivation in Tumkur, Karnataka
(Kalpataru Nadu).

**Live prototype:** https://cocosmart.vercel.app *(animated demo — see disclaimer)*

## ⚠️ Prototype disclaimer

This page is a **simulation**. The real CocoSmart system runs on hardware —
an NVIDIA Jetson Nano edge device fed by farm cameras / a drone and soil
sensors in the grove. Without that hardware there is no live output to show,
so this prototype animates what the real dashboard looks like and how a scan
behaves: detection boxes, maturity counts, disease flags, telemetry,
yield forecast, and farmer advice. All numbers on the page are simulated
sample values, clearly labelled as such.

## How the real system works

1. **See the grove** — a drone or fixed camera captures palm-crown images
   tree by tree; soil probes report moisture, pH and NPK.
2. **Think at the edge** — on the Jetson Nano, **YOLOv11** counts coconuts
   and classifies maturity (immature / tender / mature), while
   **MobileNetV2** detects leaf disease (leaf blight, yellowing, wilt,
   healthy). Inference runs in under 2 seconds, on the farm, no cloud needed.
3. **Serve the data** — a Flask / FastAPI backend stores counts, disease
   flags and telemetry in PostgreSQL / InfluxDB.
4. **Advise the farmer** — a React dashboard shows the harvest plan, and an
   LLM turns it into plain recommendations in **English and Kannada**.

## Results from the real project

- **93%** coconut detection accuracy
- **87%** leaf disease detection accuracy
- **< 2 s** inference on Jetson Nano
- **1000+** labelled images collected from Tumkur farms
- Targets the ~**28% yield gap** caused by poor diagnosis

## About this file

`index.html` is fully self-contained (vanilla HTML/CSS/JS, inline SVG,
Google Fonts only, no external images). Open it in any browser, or serve the
folder statically — that's all the Vercel deployment does.

Main project repository:
https://github.com/Arifcodes11/Sustainable-Coconut-Cultivation-with-edge-computing-and--data-analytics
