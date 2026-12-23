# SherpAI

**Intelligence for the physical world.**

SherpAI is a geospatial workspace for exploring Ann Arbor, comparing trips, inspecting property records, and reviewing computer vision and map data. It also includes a native driving game and seven specialized analysis tools.

> **Live Demo:** [https://sherp-ai-seven.vercel.app/](https://sherp-ai-seven.vercel.app/)  
> **Source Code:** *Private — available upon request for interviews or technical review.*

---

## Features

### Geography & Simulation

| Workspace | What you can do |
| --- | --- |
| **Explore Map** | Search addresses and campus buildings, switch between 2D, 3D, and satellite views, inspect the Ann Arbor inventory, and measure distance or area. Compare car, truck, walking, and cycling routes in **Navigation**. |
| **Driving Simulation** | Plan and replay car or truck routes with simulated traffic, weather, and multiple camera views. Prepare 2 km or 5 km Ann Arbor scenes for offline driving. |
| **Gaming Simulation** | Drive the prepared Ann Arbor world in Free Roam on Apple Silicon Mac using a local Godot build launched in a SherpAI tab or standalone window. Runs offline. |
| **World Simulation** | Explore streets by car, on foot, or by drone in the browser, with a globe view to choose locations. |
| **Real Estate** | Search Ann Arbor addresses, parcels, and building records. Inspect simulated walk-throughs and compare listings or transaction history where a licensed feed is configured. |

### Mapping & Review

| Workspace | What you can do |
| --- | --- |
| **Data Ingestion Pipeline** | Validate and clean CSV or GeoJSON, review data quality reports, and compare map versions. Authorized operators can save observations and publish versions. |
| **MapDiff AI** | Try the model lab, compare an observation against a published map, and review proposed changes to mapped features such as crosswalks. |
| **Footprint Review Preview** | Compare reference and candidate outlines on synthetic data and export review decisions as CSV. |

### Analysis Tools

| Workspace | What you can do |
| --- | --- |
| **CV Building Footprints** | Detect building candidates in aerial imagery and review their outlines before adding them to a map layer. |
| **CV Scan Satellite** | Scan satellite imagery for buildings, review street-facing entrance detections in Facade Mapper, and look up venues. |
| **Geo-Video** | Review dashcam footage locally. Compare object tracks and lane estimates, check redaction previews, and export annotated video or observations. |
| **ThermalPredict AI** | Estimate relative surface heat from RGB aerial imagery and compare it with an optional thermal reference. |
| **Traffic GeoAI** | Inspect road features around an area and compare candidate routes. |
| **3D Emission Map** | Explore Climate TRACE emissions by country, state, year, and sector, comparing mapped sources with area-wide totals. |
| **Autonomy Roadmate** | Compare routes under different scoring assumptions and examine how often each route wins across trials. |

**Settings** includes searchable user and developer guides, and **Ask SherpAI** answers questions about the current page when configured.

---

## High-Level Stack & Architecture

* **Web App:** Next.js, TypeScript, interactive 2D/3D mapping & simulation
* **Computer Vision & ML:** Aerial/satellite building detection, road-video tracking & lane estimation, relative thermal estimation, MapDiff AI
* **Data & Geospatial:** PostGIS, PySpark ingestion pipeline, GeoJSON/CSV validation, Climate TRACE emissions data
* **Native Simulation:** Local Godot-based Ann Arbor Free Roam experience (Apple Silicon)
* **Hosting:** Deployed on Vercel

---

## Notes

* This repository is a **public showcase** containing only documentation and project overview materials — no application source code, datasets, or credentials are stored here.
* Hosted tool availability depends on which backend services are configured; Gaming Simulation and Geo-Video run locally.
* Interested in reviewing the implementation? **Source code is private — available upon request for interviews or review.**
