
# SherpAI

**Intelligence for the physical world.**

SherpAI is an integrated Physical AI and geospatial intelligence platform combining real-world 3D simulation, autonomous mobility, computer vision, remote sensing, spatial data engineering, transportation intelligence, and environmental analytics.

Built around real-world geographic data, SherpAI enables users to explore, analyze, understand, and simulate physical environments through a unified web and native application ecosystem. Ann Arbor, Michigan, serves as the primary urban environment for digital twin development, transportation modeling, and immersive simulation.

> **Live Demo:** [https://sherp-ai-seven.vercel.app/](https://sherp-ai-seven.vercel.app/)  
> **Developer:** Tseten Sherpa  
> **Source Code:** *Private — available upon request.*

![Next.js](https://img.shields.io/badge/Next.js-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478CBF?logo=godotengine&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-black?logo=vercel)

<!-- ![SherpAI Homepage](assets/screenshots/homepage.png) -->

---

## Features

### Physical AI & Real-World Simulation

<!-- ![Driving Simulation](assets/screenshots/driving-simulation.png) -->

| Workspace | Capabilities |
| --- | --- |
| **Driving Simulation** | Interactive driving simulation using real-world geographic road networks, passenger vehicles, commercial trucks, simulated traffic, pedestrian interactions, weather conditions, traffic infrastructure, and multiple camera perspectives. Supports route planning, route replay, and offline preparation of 2 km and 5 km Ann Arbor environments. |
| **Gaming Simulation** | Native Godot-based open-world driving experience optimized for Apple Silicon. Explore prepared Ann Arbor environments with free-roam gameplay, vehicle physics, interactive driving mechanics, 3D buildings, and road infrastructure. Supports standalone and SherpAI-integrated execution with offline gameplay. |
| **World Simulation** | Browser-based 3D world exploration supporting driving, walking, and drone perspectives. Explore geographic environments through an interactive globe, urban infrastructure, terrain, and real-world street networks. |
| **Autonomy Roadmate** | Experimental autonomous mobility and route intelligence workspace. Evaluate alternative routes using configurable scoring assumptions, repeated simulation trials, route selection frequencies, and scenario-based decision analysis. |

### Geospatial & Transportation Intelligence

<!-- ![Explore Map](assets/screenshots/explore-map.png) -->

| Workspace | Capabilities |
| --- | --- |
| **Explore Map** | Interactive 2D, 3D, and satellite mapping with address search, University of Michigan campus exploration, Ann Arbor geographic inventory, building visualization, geographic layers, and distance and area measurement. |
| **Navigation** | Multimodal route planning for passenger vehicles, commercial trucks, pedestrians, and cyclists. Compare alternative routes, travel distances, geographic constraints, and transportation network characteristics. |
| **Traffic GeoAI** | Spatial transportation analysis for inspecting road infrastructure, geographic road features, candidate routes, and transportation network characteristics. Supports geographic decision-making and route evaluation. |
| **Real Estate** | Geographic property intelligence combining address search, parcel boundaries, building records, neighborhood context, simulated property walkthroughs, and listing or transaction comparisons where licensed data feeds are configured. |

### Computer Vision & Remote Sensing

<!-- ![Computer Vision](assets/screenshots/computer-vision.png) -->

| Workspace | Capabilities |
| --- | --- |
| **CV Building Footprints** | AI-assisted building detection and footprint extraction from aerial imagery. Review candidate building geometries, compare outlines, validate detections, and prepare observations for geographic map layers. |
| **CV Scan Satellite** | Computer vision analysis of satellite and aerial imagery for building detection, geographic feature identification, spatial visualization, and remote sensing applications. |
| **Facade Mapper** | Street-facing building and entrance detection review. Explore building facades, entrance locations, street-level geographic context, and potential accessibility mapping applications. |
| **Venue Finder** | Geographic venue discovery and location lookup integrated with the satellite and building analysis workspace. |
| **Geo-Video** | Local dashcam video analysis supporting road-scene object detection, multi-frame object tracking, lane estimation, annotated video visualization, privacy redaction previews, and exportable observations. Extends static image analysis to dynamic transportation environments. |

### Spatial Data Engineering & Map Intelligence

<!-- ![Data Engineering](assets/screenshots/data-engineering.png) -->

| Workspace | Capabilities |
| --- | --- |
| **Data Ingestion Pipeline** | Spatial ETL and data engineering workflows using PySpark, CSV, GeoJSON, and PostGIS. Supports data ingestion, validation, cleaning, data quality reporting, geographic version comparison, and controlled map publishing. |
| **MapDiff AI** | AI-assisted geographic change detection and map maintenance. Compare observations against published map versions, experiment with models, identify candidate changes, and review mapped infrastructure such as crosswalks. |
| **Footprint Review Preview** | Human-in-the-loop building geometry review using reference and candidate footprints. Supports synthetic evaluation datasets, visual comparison, validation decisions, and CSV exports. |
| **Map Version Management** | Compare geographic dataset versions, manage spatial observations, review proposed changes, and publish validated map updates through authorized workflows. |

### Environmental & Energy Intelligence

<!-- ![ThermalPredict AI](assets/screenshots/thermal-predict.png) -->

| Workspace | Capabilities |
| --- | --- |
| **ThermalPredict AI** | Machine learning-based estimation of relative surface heat patterns from RGB aerial imagery. Supports spatial thermal visualization, urban surface analysis, and comparison against optional thermal reference imagery. |
| **3D Emission Map** | Interactive global emissions visualization powered by Climate TRACE data. Explore emissions by country, state, year, sector, and geographic source. Compare mapped emission sources against regional totals and investigate spatial emission patterns. |

### AI Assistance & Platform Tools

| Workspace | Capabilities |
| --- | --- |
| **Ask SherpAI** | Context-aware AI assistant that helps users understand the current workspace, navigate platform features, and interpret available information when configured. |
| **Settings** | Centralized platform configuration, searchable user guides, developer documentation, and feature-specific instructions. |
| **Offline Simulation** | Prepare geographic environments for local execution, reducing reliance on continuous network connectivity during supported simulation workflows. |
| **Data Export** | Export supported geographic observations, review decisions, annotated videos, and analysis outputs for external workflows. |

---

## Application Gallery

### Driving Simulation

<!-- ![Driving Simulation](assets/screenshots/driving-simulation.png) -->

Real-world transportation simulation with interactive vehicles, geographic road networks, traffic behavior, and multiple camera perspectives.

### Native Open-World Gaming

<!-- ![Gaming Simulation](assets/screenshots/gaming-simulation.png) -->

Godot-powered Ann Arbor free-roam experience running locally on Apple Silicon.

### World Simulation

<!-- ![World Simulation](assets/screenshots/world-simulation.png) -->

Interactive geographic exploration through driving, walking, and drone perspectives.

### Computer Vision & GeoAI

<!-- ![CV Building Footprints](assets/screenshots/cv-building-footprints.png) -->

AI-assisted building detection, geographic feature extraction, and spatial geometry review.

### Geo-Video

<!-- ![Geo-Video](assets/screenshots/geo-video.png) -->

Dashcam-based road-scene understanding, object tracking, and lane estimation.

### Real Estate

<!-- ![Real Estate](assets/screenshots/real-estate.png) -->

Property intelligence, geographic building records, and simulated property walkthroughs.

### Environmental Intelligence

<!-- ![ThermalPredict AI](assets/screenshots/thermal-predict.png) -->
<!-- ![3D Emission Map](assets/screenshots/emission-map.png) -->

Machine learning-based thermal estimation and interactive geographic emissions analytics.

### Spatial Data Engineering

<!-- ![MapDiff AI](assets/screenshots/mapdiff-ai.png) -->
<!-- ![Data Ingestion Pipeline](assets/screenshots/data-ingestion.png) -->

Spatial data validation, geographic change detection, and map maintenance workflows.

---

## High-Level Stack & Architecture

| Domain | Technologies & Capabilities |
| --- | --- |
| **Frontend Engineering** | Next.js, React, TypeScript, responsive interfaces, interactive dashboards |
| **3D Graphics & Visualization** | Browser-based 3D environments, interactive geographic rendering, terrain and urban visualization |
| **Native Game Development** | Godot Engine, Apple Silicon, vehicle physics, offline gameplay, open-world simulation |
| **Physical AI** | Vehicle behavior, simulated traffic, pedestrian interactions, route intelligence, physical environment modeling |
| **Computer Vision** | Building detection, image segmentation, object tracking, entrance detection, lane estimation |
| **Machine Learning** | Image-based inference, relative thermal estimation, geographic change detection, model experimentation |
| **Geospatial Engineering** | Interactive GIS, spatial analysis, geographic visualization, GeoJSON, geographic data processing |
| **Data Engineering** | Python, PySpark, spatial ETL, data validation, data quality management, dataset versioning |
| **Spatial Databases** | PostgreSQL, PostGIS, geographic data storage and spatial operations |
| **Transportation Intelligence** | Multimodal routing, commercial vehicle routing, route comparison, transportation simulation |
| **Environmental Analytics** | Climate TRACE, satellite imagery, aerial imagery, relative thermal estimation |
| **Cloud & Deployment** | Vercel, web application deployment, configurable backend services |
| **Software Engineering** | Git, GitHub, modular architecture, testing, CI/CD and security workflows |

---

## System Architecture

```mermaid
flowchart TD
    A[SherpAI Platform] --> B[Physical AI and Simulation]
    A --> C[Geospatial Intelligence]
    A --> D[Computer Vision and ML]
    A --> E[Spatial Data Engineering]
    A --> F[Environmental Intelligence]

    B --> B1[Driving Simulation]
    B --> B2[Native Godot Gaming]
    B --> B3[World Simulation]
    B --> B4[Autonomy Roadmate]

    C --> C1[Explore Map]
    C --> C2[Navigation]
    C --> C3[Traffic GeoAI]
    C --> C4[Real Estate]

    D --> D1[CV Building Footprints]
    D --> D2[CV Scan Satellite]
    D --> D3[Facade Mapper]
    D --> D4[Geo-Video]

    E --> E1[PySpark Ingestion]
    E --> E2[PostGIS]
    E --> E3[MapDiff AI]
    E --> E4[Footprint Review]

    F --> F1[ThermalPredict AI]
    F --> F2[3D Emission Map]
```

---

## Engineering Focus

SherpAI explores the intersection of software engineering, artificial intelligence, geospatial data science, and physical environment simulation.

* **Physical AI:** Understanding and simulating interactions between vehicles, pedestrians, infrastructure, and geographic environments.
* **Digital Twins:** Representing real-world urban environments through interactive geographic and 3D simulation.
* **Autonomous Mobility:** Exploring route intelligence, transportation networks, vehicle behavior, and road-scene perception.
* **GeoAI:** Applying artificial intelligence and machine learning to geographic datasets and imagery.
* **Computer Vision:** Extracting meaningful information from aerial imagery, satellite imagery, street-level observations, and video.
* **Spatial Data Engineering:** Developing reliable geographic data ingestion, validation, transformation, and map maintenance workflows.
* **Performance Engineering:** Improving rendering efficiency, application responsiveness, local execution, and geographic data processing.
* **Software Quality:** Maintaining modular application architecture, automated testing, documentation, CI/CD, and security practices.

---

## Potential Applications

| Industry | Applications |
| --- | --- |
| **Autonomous Vehicles** | Road-scene perception, route intelligence, transportation simulation, and geographic environment modeling |
| **Mapping & Navigation** | Map maintenance, geographic change detection, multimodal routing, and spatial data validation |
| **Urban Planning** | Digital twins, infrastructure visualization, urban exploration, and geographic analysis |
| **Transportation & Logistics** | Commercial vehicle routing, road network analysis, and transportation scenario evaluation |
| **Real Estate** | Property intelligence, building visualization, and simulated property exploration |
| **Energy & Environment** | Emissions visualization, urban thermal analysis, and geographic environmental intelligence |
| **Gaming & Simulation** | Real-world open-world environments, native driving experiences, and interactive geographic exploration |
| **Remote Sensing** | Building detection, geographic feature extraction, and aerial imagery analysis |

---

## Development Philosophy

SherpAI is an independently developed platform focused on connecting digital intelligence with the physical world.

The project emphasizes:

* Real-world geographic data integration
* Modular and extensible software architecture
* Interactive and immersive visualization
* Human-in-the-loop AI validation
* Local and offline computing capabilities
* Performance optimization
* Data quality and reproducibility
* Privacy-conscious computer vision
* Continuous testing and iterative improvement

---

## Notes

* This repository is a **public showcase** containing project documentation, screenshots, architecture overviews, and demonstration materials.
* Application source code, private datasets, model weights, credentials, and proprietary implementation details are not included.
* Hosted feature availability depends on configured backend services and data providers.
* Gaming Simulation and Geo-Video support local execution.
* ThermalPredict AI produces model-based relative heat estimates rather than direct temperature measurements.
* Autonomous mobility and simulation features are experimental and are not intended for safety-critical vehicle operation.
* Third-party geographic data and imagery remain subject to their respective licensing requirements.
* **Source code is private — available upon request for technical interviews, demonstrations, and implementation reviews.**

---

## Developer

**Tseten Sherpa**

Geospatial Data Science | Physical AI | Computer Vision | Transportation Intelligence | Software Engineering

* **GitHub:** [github.com/sherpster](https://github.com/sherpster)
* **Live Application:** [SherpAI](https://sherp-ai-seven.vercel.app/)

---

**SherpAI — Intelligence for the physical world.**
