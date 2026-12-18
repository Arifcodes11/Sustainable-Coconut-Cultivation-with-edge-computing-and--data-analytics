# CocoSmart — Animated Prototype (v2)

A proper single-page website presenting CocoSmart, Mohammed Arif's academic
project (2024–25) for sustainable coconut cultivation in Tumkur, Karnataka
(Kalpataru Nadu).

## Why an animated prototype?

CocoSmart cannot be demoed live from a browser — not because it needs the
internet, but because it needs its hardware. The real system runs on an
**NVIDIA Jetson Nano installed on the farm**, fed by a **drone or farm camera**
and **soil sensors** in a coconut grove. Once installed it runs **fully
offline, with no cloud**: inference, storage, dashboard and recommendations
all happen on the farm, so it works in internet-less areas; syncing to the
cloud for remote viewing is optional, only when connectivity is available.
Without that hardware here, there is no live feed to show.

This site is therefore an **animated recreation**: a real-time 3D grove
(Three.js) with a scanning drone, plus the kind of output the system
produces, so visitors can see how it looks and works. Sample values in the
demo are illustrative and labelled as such; the only measured figures shown
are the project's own results.

## What's on the page

- **Overview** — what CocoSmart does, with project-result stats.
- **Hardware notice** — why there is no live demo, and what the real
  deployment needs (Jetson Nano, drone/camera, soil sensors — but no
  internet and no cloud).
- **3D demo** — Three.js coconut grove (24 palms, sensor nodes, fog,
  shadows), a drone with spinning rotors and a scan cone. Drag to rotate;
  **Run scan** flies a survey pass and maturity labels (Mature / Tender /
  Immature with confidence) appear on detected coconuts.
- **Output** — sample scan report, clearly labelled "Sample output ·
  illustrative": maturity counts, a leaf-health finding, a farmer
  recommendation with English/ಕನ್ನಡ toggle, and sample sensor readings.
- **How the real system works** — Drone/Camera → Jetson Nano
  (YOLOv11 maturity + MobileNetV2 disease) → Flask/FastAPI →
  React dashboard + LLM recommendations in English/Kannada.
- **Offline-first** — "Built for internet-less farms": local inference
  (<2 s), local dashboard over the farm network, data stored on site,
  cloud sync optional.
- **Results** — from the project README only: 93% coconut detection,
  87% disease detection, <2 s Jetson Nano inference, 1000+ labelled images
  from Tumkur farms, ~28% regional yield-gap context.

## Tech

Single-page site (`index.html` + `favicon.svg` logo, also used as the nav
mark): Inter + Sora typography (JetBrains Mono
for data labels, Noto Sans Kannada for Kannada), Three.js 0.160 via CDN
import map, vanilla JS. Responsive, `prefers-reduced-motion` respected,
rendering pauses off-screen, WebGL fallback message included.

## Links

- Live prototype: https://cocosmart-kappa.vercel.app
- Project repository: https://github.com/Arifcodes11/Sustainable-Coconut-Cultivation-with-edge-computing-and--data-analytics

---

© 2024–2025 Mohammed Arif. All rights reserved.
