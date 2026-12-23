# SherpAI

**Intelligence for the physical world.**

SherpAI is an integrated Physical AI and geospatial intelligence platform unifying real-world 3D simulation, autonomous mobility experiments, digital twins, computer vision, remote sensing, spatial data engineering, transportation intelligence, and environmental analytics across **22 specialized workspaces**. Ann Arbor, Michigan, serves as the primary urban environment for mapping, digital twin reconstruction, and simulation.

> **Live Application:** [https://sherp-ai-seven.vercel.app/](https://sherp-ai-seven.vercel.app/)
>
> **Developer:** Tseten Sherpa ([github.com/sherpster](https://github.com/sherpster))
>
> **Source Code:** **Source code is private — available upon request for technical interviews and implementation reviews.**

![Next.js](https://img.shields.io/badge/Next.js_16-black?logo=next.js)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_5-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Godot](https://img.shields.io/badge/Godot_4.8-478CBF?logo=godotengine&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostGIS-4169E1?logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-black?logo=vercel)

![SherpAI Homepage](assets/screenshots/homepage.webp)

---

## Platform Overview

SherpAI is structured as a modular monorepo combining a **Next.js 16** web workbench, **4 deployed companion applications**, **10 domain-specific product modules**, **PostGIS / PySpark data pipelines**, and a **native Godot 4.8 (Metal + Jolt)** open-world driving simulation for Apple Silicon.

| Domain | Scope |
| --- | --- |
| **Physical AI & Real-World Simulation** | Browser-based Ann Arbor driving simulation with traffic and pedestrians, embedded open-world simulations, globe-style exploration, and native Godot 4.8 offline driving |
| **Geospatial & Transportation Intelligence** | 2D/3D/satellite mapping, multimodal routing, road infrastructure analytics, and Monte Carlo autonomous route scoring |
| **Computer Vision & Remote Sensing** | Local satellite building footprint extraction (SAM 3 / SAM 3.1 / SAMPolyBuild), street-level entrance detection (Facade Mapper), and dashcam video perception (YOLO11n / NanoDet / SAM 3) |
| **Spatial Data Engineering & Map Intelligence** | CSV/GeoJSON spatial ETL (FastAPI / PySpark / PostGIS), map version comparison, human-in-the-loop footprint review, and MapDiff AI change detection |
| **Environmental & Energy Intelligence** | Global 3D Climate TRACE emissions atlas, national NDC progress tracking, land-use carbon reversal risk modeling, SYR mitigation visualizations, and ThermalPredict AI RGB-to-thermal estimation |
| **Real Estate & Urban Intelligence** | Ann Arbor address, parcel, and building record lookup with 2D, 3D, and simulated front-door walkthrough views |

---

## Features & Workspaces

Availability key: **Hosted** runs directly on Vercel; **Companion App** runs on its dedicated Vercel deployment embedded inside SherpAI; **Hybrid** supports browser-only workflows hosted with full backend capabilities locally; **Local Only** requires a local runtime (Python, GPU/MPS model worker, or Apple Silicon Godot build).

### Physical AI & Real-World Simulation

| Workspace | Availability | Capabilities |
| --- | --- | --- |
| **Driving Simulation** | Hosted | Plan and replay car or truck routes through reconstructed Ann Arbor streets (11,534 buildings, 4,218 road & path segments in the 2 km scene) with simulated traffic, pedestrians, weather, camera views, simulated M-Buses, and offline 2 km / 5 km scene preparation. |
| **Driving Simulation 2** | Hosted *(embedded)* | Static OpenStreetDrive rules-only browser simulation starting on Thompson Street beside Munger Graduate Residences. |
| **Future Simulation** | Hosted *(embedded)* | Bundled neon open-world driving game (based on `threejs-punk-drive`, SherpAI-branded) with districts, vehicle garage, drift scoring, and in-game radio. |
| **Shooting Simulation** | Hosted *(embedded)* | Bundled Ann Arbor open-world browser game (`meridian-engine`) featuring driving, missions, and a police wanted system. |
| **Gaming Simulation** | Local Mac Only | Offline native Ann Arbor Free Roam driving experience built with **Godot 4.8** (Forward+ Metal, Jolt physics) for Apple Silicon, launchable in a tab or standalone window. |
| **World Simulation 1** | Hosted | Globe-style 3D browser map exploration by car, foot, or drone with selectable cities, time of day, and weather controls. |
| **World Simulation 2** | Hosted *(WebGPU)* | Browser world simulator supporting walking, driving, cycling, and flying across Ann Arbor, New York, and a Chicago preview. Requires a WebGPU-capable browser. |
| **Autonomy Roadmate** | Companion App | Experimental route comparison lab (`Munger Graduate Residences → Hadley Gym` and OSRM trips). Scores candidate routes under Balanced, Conservative, Data-rich, and Low-complexity profiles using Monte Carlo trials and statistical tests (bootstrap, Wilson, sign, McNemar). |

### Geospatial & Transportation Intelligence

| Workspace | Availability | Capabilities |
| --- | --- | --- |
| **Explore Map** | Hosted | Interactive 2D, 3D, and satellite Ann Arbor map with address and campus search, building/tree/city layers, and distance/area measurement. |
| **Navigation** | Hosted | Integrated route planner inside Explore Map supporting **Car**, **Truck**, **Walk**, and **Cycle** modes with origin/destination pins. |
| **Traffic GeoAI** | Companion App | Spatial road infrastructure explorer for inspecting street features, signals, transit stops, and driving routes within a configurable radius across preset cities (Ann Arbor, NYC, LA, Chicago, London, Tokyo). |
| **Apartment Simulation** | Hosted | Real Estate Explorer combining Ann Arbor public GIS property records, parcel boundaries, 2D/3D/aerial building views, and simulated front-door walkthroughs. |

### Computer Vision & Remote Sensing

| Workspace | Availability | Capabilities |
| --- | --- | --- |
| **CV Building Footprints** | Local Only | Satellite building detection and footprint extraction using **SAM 3** (optional SAM 3.1 / SAMPolyBuild) with a review queue and PostGIS storage. |
| **CV Scan Satellite** | Local Only | Combines **Facade Mapper** (street-level and satellite entrance/door detection using SAM 3, YOLO v9, and YOLO v8-world) and **Venue Finder** (transit entrance lookup). |
| **Geo-Video** | Local Only | Local dashcam and road-footage perception frame by frame using **NanoDet + OpenCV**, **GeoVision v2** (fine-tuned YOLO11n + lane net), pretrained YOLO11n, SAM 3, and SAM 3.1, with privacy redaction previews and exportable observations. |

### Spatial Data Engineering & Map Intelligence

| Workspace | Availability | Capabilities |
| --- | --- | --- |
| **Data Ingestion Pipeline** | Hybrid | Browser CSV/GeoJSON preview; full validation, cleaning, quality reporting, version comparison, and controlled publishing require a configured **FastAPI / PySpark / PostGIS** backend. |
| **Footprint Review Preview** | Hosted | Human-in-the-loop building geometry review exercise using synthetic reference and candidate outlines with accept/reject decisions and CSV export preview. |
| **MapDiff AI** | Local / Lab | Geographic change detection and map maintenance pipeline (`products/mapping/mapdiff-ai`, PyTorch + evaluation notebooks) comparing observations against published map versions. Not exposed on the hosted Vercel deployment. |

### Environmental & Energy Intelligence

| Workspace | Availability | Capabilities |
| --- | --- | --- |
| **3D Emission Map** | Companion App | Interactive 3D MapLibre emissions atlas powered by **Climate TRACE** data, displaying logarithmic CO₂e beacons by country, state, year (2021–2025), and sector. |
| **NDC Data Explorer** | Companion App | National climate commitment dashboard pairing NDC targets with observed Climate TRACE emissions, reconciliation deltas, and district-level views (shares the hosted explorer with 3D Emission Map). |
| **ThermalPredict AI** | Companion App | Five-stage generative model (**ThermalGen**, SiT + flow transport) estimating relative surface heat intensity from RGB aerial/drone imagery, with optional reference comparison (PSNR, SSIM, LPIPS). |
| **Reversal Risk Assessment** | Hosted | Client-side forest carbon loss simulator comparing land-use conversion pathways (2015–2100) with interactive charts, summary tables, and CSV export. |
| **SYR Visualization** | Hosted | Interactive explorer covering domestic mitigation measures from 64 national climate plans (64 Parties) across **11 interactive views** with source citations and percent/count toggles. |
| **OAS Document Checker** | Hybrid | Browser-only PDF text screening hosted via `pdfjs-dist`; full OCR and AI verification require local Python, Tesseract OCR data, reference documents, and configured API keys. |
| **Monte Carlo Simulations** | Local Only | Local Python cookstove uncertainty models (AMS-II.G & draft CLEAR/MEP015) with configurable draw counts and seeds. |

### Platform & Developer Tools

| Feature | Availability | Capabilities |
| --- | --- | --- |
| **Workspace Directory** | Hosted | Unified catalog (`/work`) linking all 22 workspaces with summaries and published case studies (`ndc-data-explorer`, `thermalpredict-ai`, `cv-scan-satellite`, `ann-arbor-footprints`, `traffic-routing`). |
| **Settings & Guides** | Hosted | Centralized configuration with searchable user and developer guides. |
| **Ask SherpAI (SherpGPT)** | Configured / Auth | Context-aware site assistant backed by the OpenAI Responses API when configured with an authenticated session. |

---

## Application Gallery

All screenshots below are authentic **1920 × 1080** captures taken directly from the live deployed applications and optimized as WebP (2.63 MB total across 16 images).

### Physical AI & Real-World Simulation

| Driving Simulation | World Simulation 1 |
| --- | --- |
| ![Driving Simulation](assets/screenshots/driving-simulation.webp) | ![World Simulation 1](assets/screenshots/world-simulation.webp) |
| *Ann Arbor scene on Thompson Street with 11,534 buildings, simulated traffic, pedestrians, route planner, and Ultra rendering profile.* | *Isometric 3D urban buildings, street network, and walk-anywhere city presets.* |

| Driving Simulation 2 (OpenStreetDrive) | Autonomy Roadmate |
| --- | --- |
| ![Driving Simulation 2](assets/screenshots/driving-simulation-2.webp) | ![Autonomy Roadmate](assets/screenshots/autonomy-roadmate.webp) |
| *Embedded OpenStreetDrive rules-only browser simulator positioned in Central Campus, Ann Arbor.* | *Multi-candidate route scoring and hazard overlays from Munger Graduate Residences to Hadley Gym.* |

### Geospatial, Transportation & Real Estate Intelligence

| Explore Map | Navigation |
| --- | --- |
| ![Explore Map](assets/screenshots/explore-map.webp) | ![Navigation](assets/screenshots/navigation.webp) |
| *Ann Arbor 2D/3D vector map with campus landmarks, buildings, trees, and geographic layers.* | *Multimodal routing drawer supporting Car, Truck, Walk, and Cycle modes.* |

| Traffic GeoAI | Apartment Simulation (Real Estate Explorer) |
| --- | --- |
| ![Traffic GeoAI](assets/screenshots/traffic-geoai.webp) | ![Real Estate Explorer](assets/screenshots/real-estate.webp) |
| *Configurable-radius road infrastructure analysis showing transit stops, parking, and street geometry in Lower Manhattan.* | *Ann Arbor public GIS property records, 3D building footprints, and parcel explorer.* |

### Environmental & Energy Intelligence

| 3D Emission Map | NDC Data Explorer |
| --- | --- |
| ![3D Emission Map](assets/screenshots/emission-map.webp) | ![NDC Data Explorer](assets/screenshots/ndc-dashboard.webp) |
| *Climate TRACE 2025 greenhouse-gas atlas with logarithmic 3D CO₂e beacons across 857 US records by sector.* | *Uganda NDC targets paired with observed Climate TRACE emissions (2015–2025) and methodology checks.* |

| Reversal Risk Assessment | SYR Visualization |
| --- | --- |
| ![Reversal Risk Assessment](assets/screenshots/reversal-risk.webp) | ![SYR Visualization](assets/screenshots/syr-visualization.webp) |
| *Interactive forest carbon loss scenario calculator (2015–2100) comparing three land-use pathways.* | *Domestic mitigation measures across 64 national climate plans and 11 interactive views.* |

### Spatial Data Engineering, ML & Platform Overview

| Footprint Review Preview | ThermalPredict AI (Architecture) |
| --- | --- |
| ![Footprint Review Preview](assets/screenshots/footprint-review.webp) | ![ThermalPredict AI Architecture](assets/screenshots/thermal-predict.webp) |
| *Human-in-the-loop comparison of synthetic reference and candidate building outlines with reveal slider.* | *Five-stage RGB-to-thermal generation pipeline (256×256 input, encoder, conditioning, generator, false-color output).* |

### Workspace Directory

![Workspace Directory](assets/screenshots/work-directory.webp)

*Unified `/work` catalog covering all 22 workspaces and published case studies.*

---

## High-Level Stack & Architecture

| Domain | Technologies |
| --- | --- |
| **Web Shell & Monorepo** | Next.js `16`, React `19`, TypeScript `5.8`, pnpm, Turborepo, ESLint `9`, Playwright, `@axe-core/playwright` |
| **Geospatial & 3D Rendering** | MapLibre GL JS `6`, Three.js, `@turf/turf`, `@mapbox/vector-tile`, `rbush`, Leaflet, Martin tile server |
| **Companion Frontends** | React, Vite, TypeScript, Tailwind CSS, shadcn/ui, TanStack Start / Router |
| **Backends & Data Engineering** | FastAPI, Express, Uvicorn, Python, PySpark, PostgreSQL / PostGIS, Drizzle ORM, SQLite, MongoDB, Supabase |
| **Computer Vision & ML** | PyTorch, ONNX, Meta SAM 3 & SAM 3.1, SAMPolyBuild, YOLO11n / YOLO v9 / YOLO v8-world, NanoDet + OpenCV, ThermalGen (SiT + flow transport), Tesseract OCR |
| **Native 3D Simulation** | Godot `4.8` (Forward+ on Metal), Jolt Physics, Blender assets, Apple Silicon offline launcher |
| **Cloud & Deployment** | Vercel (main shell + 4 companion deployments), Git, GitHub |

```mermaid
flowchart TD
    A[SherpAI Platform] --> B[Next.js 16 Web Shell]
    A --> C[Companion Apps on Vercel]
    A --> D[Local AI & Simulation Tier]

    B --> B1[Explore Map & Navigation]
    B --> B2[Driving Sim / World Sim 1]
    B --> B3[Real Estate Explorer]
    B --> B4[Reversal Risk / SYR / Footprint Review]
    B --> B5[Embedded Sims: Driving 2, Future, Shooting, World 2]

    C --> C1[3D Emission Map & NDC Explorer]
    C --> C2[ThermalPredict AI]
    C --> C3[Traffic GeoAI]
    C --> C4[Autonomy Roadmate]

    D --> D1[Native Godot 4.8 Gaming Sim]
    D --> D2[CV Footprints & Facade Mapper]
    D --> D3[Geo-Video Tracking & Lanes]
    D --> D4[Geodata ETL / PySpark / PostGIS]
    D --> D5[MapDiff AI / Monte Carlo / OAS OCR]
```

---

## Engineering Focus

* **Physical AI:** Simulating interactions between vehicles, pedestrians, traffic signals, and reconstructed urban road networks.
* **Digital Twins:** Combining OpenStreetMap, City of Ann Arbor GIS, and elevation/imagery layers into interactive 2D and 3D environments.
* **Autonomous Mobility:** Evaluating route reliability and scoring assumptions with Monte Carlo simulation and non-parametric statistical testing.
* **GeoAI & Computer Vision:** Applying foundation segmentation models (SAM 3 / 3.1) and lightweight detectors (YOLO11n, NanoDet) to aerial, satellite, street-level, and video data.
* **Spatial Data Engineering:** Building reproducible ETL pipelines with CSV/GeoJSON validation, quality reporting, PostGIS storage, and versioned map publishing.
* **Human-in-the-Loop Quality:** Providing visual review interfaces for building footprints, map diffs, and document screening before publishing.

---

## Potential Industry Applications

| Industry | Applications |
| --- | --- |
| **Autonomous Vehicles** | Road-scene perception, route scoring, urban simulation, and geographic environment modeling |
| **Mapping & Navigation** | Map maintenance, change detection, multimodal routing, and spatial data validation |
| **Urban Planning** | Digital twins, infrastructure inspection, and 3D city visualization |
| **Transportation & Logistics** | Commercial vehicle routing, network analysis, and corridor evaluation |
| **Real Estate** | Parcel intelligence, building records, and property visualization |
| **Energy & Climate** | Greenhouse-gas emissions atlases, NDC target tracking, forest carbon risk, and urban heat estimation |
| **Remote Sensing** | Aerial building footprint extraction and satellite imagery analysis |

---

## Screenshot Coverage & Remaining Limitations

* **Captured live (16 screenshots, 1920 × 1080 WebP):** All major hosted workspaces and deployed companion applications shown above.
* **Not captured in this headless pass (no fabricated images used):**
  * **Gaming Simulation (Godot 4.8):** Requires a local prepared Apple Silicon Godot build; Godot is not installed in this environment.
  * **CV Building Footprints, CV Scan Satellite (Facade Mapper / Venue Finder), and Geo-Video:** Local-only Python/GPU model workers intentionally filtered out on Vercel.
  * **Data Ingestion Pipeline & MapDiff AI:** Require configured FastAPI/PySpark/PostGIS services.
  * **Monte Carlo Simulations & Full OAS OCR Review:** Require local Python dependencies and API keys.
  * **World Simulation 2:** Requires WebGPU (unavailable in headless Chromium SwiftShader).
  * **Future Simulation:** Shader compilation did not finish within headless SwiftShader timeouts.
  * **Ask SherpAI:** Requires `OPENAI_API_KEY` and an authenticated session.

---

## Notes & Attribution

* This repository is a **public showcase** containing documentation and authentic screenshots only — no application source code, private datasets, model weights, credentials, or internal tokens are stored here.
* Geographic data and imagery attributions are preserved on the captured interfaces (OpenStreetMap contributors, OpenFreeMap, OpenMapTiles, City of Ann Arbor public GIS, Climate TRACE CC BY 4.0, Overture Places, Esri/Maxar imagery, and Nextzen/AWS terrain where displayed).
* ThermalPredict AI produces model-based relative intensity estimates rather than calibrated surface temperatures.
* **Source code is private — available upon request for technical interviews and implementation reviews.**

---

## Developer

**Tseten Sherpa**

Geospatial Data Science · Physical AI · Computer Vision · Transportation Intelligence · Software Engineering

* **GitHub:** [github.com/sherpster](https://github.com/sherpster)
* **Live Application:** [sherp-ai-seven.vercel.app](https://sherp-ai-seven.vercel.app/)

---

**SherpAI — Intelligence for the physical world.**
