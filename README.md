# Pouria Khosravi

I’m a civil engineer based in Milan. I work on point cloud processing, geospatial analysis and Scan-to-BIM at **WeScan Solutions** in Bergamo. I earned my MSc in Civil Engineering for Risk Mitigation at **Politecnico di Milano** in 2025.

[Website](https://pouria-khosravi.github.io/) · [CV (PDF)](https://pouria-khosravi.github.io/Pouria-Khosravi-CV.pdf) · [Repositories](https://github.com/Pouria-khosravi?tab=repositories) · [Hugging Face](https://huggingface.co/P-khosravi) · [LinkedIn](https://www.linkedin.com/in/pouria-khosravi/)

## Point cloud processing

The curb in this survey is only a few centimetres high. Fitting one surface across it would smooth the step away. I separated the asphalt and planting bed, fitted two Revit Toposolids and checked their elevations against points left out of the fit.

[![Classified survey points with two trees and a curved curb, the two Revit surfaces, and a cross-section through the change in grade.](assets/curb-section.jpg)](https://pouria-khosravi.github.io/#terrain)

*Field survey in local coordinates. [Move the cross-section](https://pouria-khosravi.github.io/#terrain) to see how the curb height changes. The orange dots are the nearest returns on each side.*

For indoor surveys, I’ve used a pretrained Point Transformer V3 to classify walls, floors and openings. I also [project masks from panoramas onto the scan](https://github.com/Pouria-khosravi/geo-object-detection#what-it-does), checking visibility from each camera before assigning a label.

## Geospatial analysis

**Mobile mapping.** I aligned tunnel panoramas with LiDAR, corrected drift in the trajectory and checked the changes against neighbouring camera positions. My [tunnel viewer](https://github.com/Pouria-khosravi/tunnel-lining-twin) links each observation on the lining to a panorama, a 3D model and an unrolled map. [Inspect a tunnel section](https://pouria-khosravi.github.io/#tunnel).

**Natural hazards.** At Orrido di Bellano, our group reconstructed a rock face from 110 photographs and compared joint orientations with field measurements and smartphone LiDAR. My GIS work included mapping avalanche hazard in Lombardy and validating geospatial data for post-earthquake building surveys.

## Scan-to-BIM

A gap in a wall scan can be an opening or a patch hidden behind furniture. In my [reconstruction project](https://github.com/Pouria-khosravi/scan-to-bim), I use scanner positions to check which parts of a wall were visible. The software reconstructs walls, doors and windows and writes an IFC model.

[![A simulated laser scan and its workshop reference model from the same viewpoint. The detail shows the fixed Revit window overlaid on the opening.](assets/workshop-window.jpg)](https://pouria-khosravi.github.io/#segmentation)

*I simulated 19 scans of this workshop and fitted a Revit window to one measured opening. [Compare the scan with the reference model](https://pouria-khosravi.github.io/#segmentation) or [download the IFC4 example](https://pouria-khosravi.github.io/assets/data/workshop.ifczip).*

## Software and examples

- [Point cloud streaming](https://github.com/Pouria-khosravi/pointcloud-lod-streaming) uses an octree to load visible parts of a scan in a browser or in Revit.
- [Panorama viewer](https://pouria-khosravi.github.io/#viewer) connects a 360° view to a floor plan in React. The [FastAPI example](https://github.com/Pouria-khosravi/Pouria-khosravi.github.io/tree/main/examples) shares saved views between clients.
- [Object detection and segmentation](https://pouria-khosravi.github.io/#detection) compares bounding boxes and masks for building services. I also train models for mapping objects in [orthophotos](https://huggingface.co/spaces/P-khosravi/geo-object-detection).
- [Revit Agent](https://github.com/Pouria-khosravi/revit-agent) provides access to the Revit API through an MCP server. The [mock environment](https://github.com/Pouria-khosravi/revit-mcp-agent) runs without Revit.
- [Revit family search](https://huggingface.co/spaces/P-khosravi/revit-family-manager) compares a survey photograph with rendered views of family types. [Adjust the weights](https://pouria-khosravi.github.io/#family-search) of OpenCLIP and DINOv2 to see how the ranking changes.

## Research

**[Semi-Automated Bridge Inspection using Drones and Deep Learning](https://doi.org/10.2749/incheon.2026.0815)**<br>
Tommaso Panigati, Zahra Jalali, **Pouria Khosravi**, Pier Francesco Giordano and Maria Pina Limongelli. *IABSE Congress Reports*, vol. 26, pp. 815–822, Incheon, 2026.

[Unpublished master’s thesis](https://www.politesi.polimi.it/handle/10589/240866) with Zahra Jalali Varnamkhasti, Politecnico di Milano, July 2025.
