# Pouria Khosravi

I’m a civil engineer based in Milan. I work on geospatial analysis, point cloud processing and Scan-to-BIM at **WeScan Solutions** in Bergamo. I earned my MSc in Civil Engineering for Risk Mitigation at **Politecnico di Milano** in 2025.

[Website](https://pouria-khosravi.github.io/) · [CV (PDF)](https://pouria-khosravi.github.io/Pouria-Khosravi-CV.pdf) · [GitHub projects](https://github.com/Pouria-khosravi?tab=repositories) · [Hugging Face](https://huggingface.co/P-khosravi) · [LinkedIn](https://www.linkedin.com/in/pouria-khosravi/)

## Point cloud processing and Scan-to-BIM

A gap in a laser scan could be a doorway or a wall hidden behind a cabinet. In my [Scan-to-BIM project](https://github.com/Pouria-khosravi/scan-to-bim), I use the scanner positions to check which parts of each wall were visible. The software reconstructs walls, doors and windows and writes an IFC model.

[![A simulated office seen from the same viewpoint as a point cloud on the left and as reconstructed walls, doors and windows on the right.](assets/office-reconstruction.jpg)](https://github.com/Pouria-khosravi/scan-to-bim)

*Simulated office, 9.7 million points from 10 stations. The reconstruction found all 9 walls and 18 of 20 openings. Cabinets obscured the two missing windows.*

I also work on semantic segmentation of indoor scans. For objects such as radiators, I [project masks from several panoramas onto the point cloud](https://github.com/Pouria-khosravi/geo-object-detection#what-it-does) and check visibility from each camera.

## Geospatial analysis

**Mobile mapping and tunnels.** I register panoramic imagery to LiDAR scans, correct drift in the camera trajectory and fit cross-sections to tunnel surveys. My [tunnel viewer](https://github.com/Pouria-khosravi/tunnel-lining-twin) links each location on the 3D model to a panorama and an unrolled map of the lining.

**Natural hazards.** At Orrido di Bellano, our group reconstructed a rock face from 110 photographs and compared joint orientations with field measurements and smartphone LiDAR. My GIS work at Politecnico di Milano included mapping avalanche hazard in Lombardy and validating geospatial data for post-earthquake building surveys.

## Software and demos

- [Point cloud streaming](https://github.com/Pouria-khosravi/pointcloud-lod-streaming) uses an octree to load visible parts of a scan in a browser or in Revit.
- [Panorama walkthrough](https://github.com/Pouria-khosravi/panorama-walkthrough) links registered 360° images to floor plans and uses depth to move between viewpoints.
- [Revit Agent](https://github.com/Pouria-khosravi/revit-agent) provides access to the Revit API through an MCP server. The [mock environment](https://github.com/Pouria-khosravi/revit-mcp-agent) runs without Revit.
- [Revit family search](https://huggingface.co/spaces/P-khosravi/revit-family-manager) compares a survey photograph with four rendered views of each of 64 family types. [Code example](https://github.com/Pouria-khosravi/family-visual-search)
- [Orthophoto detection](https://huggingface.co/spaces/P-khosravi/geo-object-detection) maps manhole covers and drainage grates. [Model weights](https://huggingface.co/P-khosravi/manhole-detection-yolo26)

## Research

**[Semi-Automated Bridge Inspection using Drones and Deep Learning](https://doi.org/10.2749/incheon.2026.0815)**<br>
Tommaso Panigati, Zahra Jalali, **Pouria Khosravi**, Pier Francesco Giordano and Maria Pina Limongelli. *IABSE Congress Reports*, vol. 26, pp. 815–822, Incheon, 2026.

[Unpublished master’s thesis](https://www.politesi.polimi.it/handle/10589/240866) with Zahra Jalali Varnamkhasti, Politecnico di Milano, July 2025.
