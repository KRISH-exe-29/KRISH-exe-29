<!-- Immersive / visual storytelling: six animated chapters and an interactive journey map (GeoJSON). Night and day follow your GitHub theme. Built by scripts/gen_story.py -->

<h1 align="center">The engineer who counted minutes</h1>
<p align="center"><i>a true story in six chapters · by Krishna Raju S</i></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/story/ch1-dark.svg"/><img src="./assets/story/ch1-light.svg" width="100%" alt="Chapter I: The railway"/></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/story/ch2-dark.svg"/><img src="./assets/story/ch2-light.svg" width="100%" alt="Chapter II: The power plant"/></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/story/ch3-dark.svg"/><img src="./assets/story/ch3-light.svg" width="100%" alt="Chapter III: The first deploy"/></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/story/ch4-dark.svg"/><img src="./assets/story/ch4-light.svg" width="100%" alt="Chapter IV: The stage"/></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/story/ch5-dark.svg"/><img src="./assets/story/ch5-light.svg" width="100%" alt="Chapter V: Thirty seconds"/></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/story/ch6-dark.svg"/><img src="./assets/story/ch6-light.svg" width="100%" alt="Chapter VI: The plant runs on it"/></picture></p>

### 🗺️ Follow the route

Pan and zoom: every pin is a chapter.

```geojson
{
 "type": "FeatureCollection",
 "features": [
  {
   "type": "Feature",
   "properties": {
    "name": "The journey",
    "stroke": "#D9480F",
    "stroke-width": 3
   },
   "geometry": {
    "type": "LineString",
    "coordinates": [
     [
      80.2707,
      13.0827
     ],
     [
      77.8,
      11.7863
     ],
     [
      80.2209,
      13.0569
     ],
     [
      72.9133,
      19.1334
     ],
     [
      77.5946,
      12.9716
     ],
     [
      79.7036,
      12.8342
     ]
    ]
   }
  },
  {
   "type": "Feature",
   "properties": {
    "name": "Southern Railway",
    "city": "Chennai",
    "chapter": "2023 · where it started",
    "marker-color": "#D9480F"
   },
   "geometry": {
    "type": "Point",
    "coordinates": [
     80.2707,
     13.0827
    ]
   }
  },
  {
   "type": "Feature",
   "properties": {
    "name": "Mettur Thermal Power Plant",
    "city": "Mettur",
    "chapter": "2024 · megawatts up close",
    "marker-color": "#D9480F"
   },
   "geometry": {
    "type": "Point",
    "coordinates": [
     77.8,
     11.7863
    ]
   }
  },
  {
   "type": "Feature",
   "properties": {
    "name": "Inovate Technologies",
    "city": "Chennai",
    "chapter": "2024 · first production deploy",
    "marker-color": "#D9480F"
   },
   "geometry": {
    "type": "Point",
    "coordinates": [
     80.2209,
     13.0569
    ]
   }
  },
  {
   "type": "Feature",
   "properties": {
    "name": "IIT Bombay · NEC & E-Summit",
    "city": "Mumbai",
    "chapter": "Feb 2025 · rank #7, runner-up",
    "marker-color": "#D9480F"
   },
   "geometry": {
    "type": "Point",
    "coordinates": [
     72.9133,
     19.1334
    ]
   }
  },
  {
   "type": "Feature",
   "properties": {
    "name": "Bühler India",
    "city": "Bengaluru",
    "chapter": "Jun 2025 · 30 min → 30 s",
    "marker-color": "#D9480F"
   },
   "geometry": {
    "type": "Point",
    "coordinates": [
     77.5946,
     12.9716
    ]
   }
  },
  {
   "type": "Feature",
   "properties": {
    "name": "Indo Tech Transformers",
    "city": "Kanchipuram",
    "chapter": "2026 · the plant runs on it",
    "marker-color": "#D9480F"
   },
   "geometry": {
    "type": "Point",
    "coordinates": [
     79.7036,
     12.8342
    ]
   }
  }
 ]
}
```

### Epilogue

The apps in chapter VI, for the curious: [Dispatch](https://github.com/KRISH-exe-29/Dispatch-ITTL) · [Job Lens](https://krishna-ittl.github.io/Candidate-Screener/) · [Test Planner](https://transformer-test-planner.vercel.app) · [Hardware Platform](https://github.com/KRISH-exe-29/Fasteners-Project) · [RTCC Tracker](https://github.com/KRISH-exe-29/Pannel-Box-Transformers-) · [Industrial Data](https://github.com/KRISH-exe-29/indotech-transformers)

<!-- REPOS:START -->

## Latest repos

<sub>Updated automatically from GitHub by a workflow.</sub>

| Repo | What it is | Language | ★ | Last push |
|---|---|---|---|---|
| [ai-courtroom-debate](https://github.com/KRISH-exe-29/ai-courtroom-debate) | ⚖️ AI courtroom: two AI lawyers debate your idea or decision, a blind AI judge scores every move and delivers a verdict. Multi-agent LLM debate with a measured judge. Works with Claude, Gemini, Ollama or your coding agent. | TypeScript | 0 | 2026-12-08 |
| [dmat-practice](https://github.com/KRISH-exe-29/dmat-practice) | Offline exam simulator and practice app for the dMAT (Digitaler Mastertest), in a single HTML file. Unofficial study tool. | HTML | 2 | 2026-12-04 |
| [Dmat](https://github.com/KRISH-exe-29/Dmat) | dMAT Master Practice: source and downloadable build of the offline dMAT exam simulator. The live app is hosted from the dmat-practice repo. | HTML | 0 | 2026-12-04 |
| [mcc-io-planner](https://github.com/KRISH-exe-29/mcc-io-planner) | ⚡ MCC feeder & PLC I/O planner for industrial automation projects. Upload an equipment list and get starter types (DOL/RDOL/SS/VFD), junction-box mapping, I/O card counts and validation. Runs 100% in the browser. Next.js + SheetJS. | TypeScript | 0 | 2026-12-03 |
| [industrial-data-system](https://github.com/KRISH-exe-29/industrial-data-system) | QR-based test data collection system for a power transformer plant, with a 3D model view. React client and Node server. | JavaScript | 3 | 2026-12-03 |
| [Pannel-Box-Transformers-](https://github.com/KRISH-exe-29/Pannel-Box-Transformers-) | RTCC panel and marshaling box tracker for a power transformer plant: inspection stages, pending points and automatic follow-up emails. React, Express and Supabase. | JavaScript | 2 | 2026-12-03 |

<!-- REPOS:END -->

<p align="center"><b>Chapter VII is unwritten.</b> Maybe you're in it: <a href="mailto:krishnarajus2004@gmail.com">krishnarajus2004@gmail.com</a> · <a href="https://linkedin.com/in/krishnarajus2004">LinkedIn</a></p>

<!-- git-koi -->
<div align="center">

<img src="https://raw.githubusercontent.com/KRISH-exe-29/KRISH-exe-29/main/koi/koi.gif" width="256" alt="My git-koi, redrawn every night from my GitHub activity"/>

<sub>My <a href="https://github.com/yalongwastaken/git-koi">git-koi</a>, redrawn every night from my GitHub activity</sub>

</div>
