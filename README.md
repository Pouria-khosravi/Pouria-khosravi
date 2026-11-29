<img src="assets/banner.jpg" alt="Point cloud streaming, scan-to-BIM, tunnel lining twin and panorama walkthrough" width="100%">

### Hi, I'm Pouria 👋

I build software for **3D reality capture**: the tools between a laser scan or a set of 360°
photos and a building model. That means streaming point clouds too big to download into a
browser, walking through panoramas, reconstructing walls and openings from scans, and connecting
it all to Revit.

Most projects below are clean rewrites of things I built in production: same architecture and
decisions, synthetic data, and **one command to run each**. geo-object-detection is my original
research code, cleaned up for publishing.

🌐 **[pouria-khosravi.github.io](https://pouria-khosravi.github.io)**, the portfolio site (with a live point cloud)

---

#### 3D & reality capture

| | |
|---|---|
| **[pointcloud-lod-streaming](https://github.com/Pouria-khosravi/pointcloud-lod-streaming)** | Octree LOD, one file read with HTTP range requests, a point budget, GPU-side de-quantisation and eye-dome lighting, plus a reference Revit point cloud engine. |
| **[scan-to-bim](https://github.com/Pouria-khosravi/scan-to-bim)** | Scan → walls, doors and windows → IFC4. Two-face thickness, visibility-based openings, scored against ground truth (0.7 mm median wall error). |
| **[panorama-walkthrough](https://github.com/Pouria-khosravi/panorama-walkthrough)** | Raw WebGL2 360° viewer with depth-marched parallax transitions, floor map, levels and deep links. |
| **[tunnel-lining-twin](https://github.com/Pouria-khosravi/tunnel-lining-twin)** | 3D bore, panoramas and the unrolled lining map driven by one selection. |
| **[geo-object-detection](https://github.com/Pouria-khosravi/geo-object-detection)** | Detections in panoramas ray-cast into point clouds; manholes on orthophotos with a YOLO model I trained. |

#### BIM, apps & AI tooling

| | |
|---|---|
| **[revit-agent](https://github.com/Pouria-khosravi/revit-agent)** | The tool itself: lets Codex, Claude Desktop and Claude Code open, inspect and edit Revit 2025–2027 models, with a Windows installer. |
| **[revit-mcp-agent](https://github.com/Pouria-khosravi/revit-mcp-agent)** | Runnable demo of its architecture against a mock Revit: undoable transactions, dry runs, guardrails. |
| **[bim-crossfilter-dashboard](https://github.com/Pouria-khosravi/bim-crossfilter-dashboard)** | Power BI-style report where filtering the data filters the 3D model. |
| **[survey-photo-360](https://github.com/Pouria-khosravi/survey-photo-360)** | 360° photo surveys on floor plans, with careful auth and lossless EXIF stripping. Standard library only. |
| **[family-visual-search](https://github.com/Pouria-khosravi/family-visual-search)** | Revit family catalogue with 3D previews and blended shape/metadata similarity. |
| **[Defect-detection](https://github.com/Pouria-khosravi/Defect-detection)** | My thesis: semi-automated bridge inspection with drones and deep learning. |

---

**Stack:** TypeScript · WebGL2/GLSL · three.js · React · Python (NumPy, SciPy, FastAPI) · Revit API / pyRevit · IFC · C# · Rust · computer vision (YOLO, SAM, DINO, CLIP) · MCP
