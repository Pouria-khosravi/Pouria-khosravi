# Pouria Khosravi

I’m a civil engineer based in Milan, Italy. At **WeScan Solutions** I work on point cloud segmentation, image registration and object detection in survey data. I completed my MSc in Civil Engineering for Risk Mitigation at **Politecnico di Milano** in 2025.

[Website](https://pouria-khosravi.github.io/) · [CV (PDF)](https://pouria-khosravi.github.io/Pouria-Khosravi-CV.pdf) · [Hugging Face](https://huggingface.co/P-khosravi) · [LinkedIn](https://www.linkedin.com/in/pouria-khosravi/)

## Computer vision for survey data

**[Manhole covers and drainage grates](https://github.com/Pouria-khosravi/geo-object-detection)**<br>
I trained a YOLO26 model to locate covers and grates in orthophotos. The detection run reached 0.822 mAP50. My pipeline combines predictions from overlapping tiles and writes the masks to a GeoPackage in the survey coordinate system.

[![YOLO26 predictions and confidence scores on four orthophoto tiles. Blue masks indicate covers and orange masks indicate grates.](assets/orthophotos.jpg)](https://huggingface.co/spaces/P-khosravi/geo-object-detection)

[Interactive demo on Hugging Face](https://huggingface.co/spaces/P-khosravi/geo-object-detection) · [Model weights and evaluation](https://huggingface.co/P-khosravi/manhole-detection-yolo26) · [Orthophoto pipeline](https://github.com/Pouria-khosravi/geo-object-detection/tree/main/pipelines)

**[Point clouds and panoramic images](https://github.com/Pouria-khosravi/geo-object-detection#what-it-does)**<br>
I project image masks onto a registered point cloud to locate objects in 3D. A visibility check excludes points behind the object, and observations from several cameras help confirm each label.

**[Visual search for Revit families](https://github.com/Pouria-khosravi/family-visual-search)**<br>
I built a tool to find the Revit family that most closely matches a survey photograph. The [Hugging Face demo](https://huggingface.co/spaces/P-khosravi/revit-family-manager) compares a window photo with four views of each of 64 family types. You can adjust the weights for OpenCLIP, DINOv2 and catalog metadata, then inspect the matches in 3D.

## Selected software

- [Scan-to-BIM](https://github.com/Pouria-khosravi/scan-to-bim) reconstructs walls, doors and windows from a simulated office scan and exports an IFC model.
- [Tunnel inspection](https://github.com/Pouria-khosravi/tunnel-lining-twin) links survey panoramas with the 3D tunnel and an unrolled map of the lining.
- [Point cloud streaming](https://github.com/Pouria-khosravi/pointcloud-lod-streaming) uses an octree to load visible parts of a scan in a browser or in Revit.
- [Panorama walkthrough](https://github.com/Pouria-khosravi/panorama-walkthrough) displays registered 360° images with floor plans and depth-based transitions.
- [Revit Agent](https://github.com/Pouria-khosravi/revit-agent) is an MCP server for inspecting and editing models through the Revit API.

The public examples use simulated surveys or selected demo data. Other repositories cover [BIM data filtering](https://github.com/Pouria-khosravi/bim-crossfilter-dashboard), [360° photo surveys](https://github.com/Pouria-khosravi/survey-photo-360) and a [mock Revit environment](https://github.com/Pouria-khosravi/revit-mcp-agent).

## Research

**[Semi-Automated Bridge Inspection using Drones and Deep Learning](https://doi.org/10.2749/incheon.2026.0815)**<br>
Tommaso Panigati, Zahra Jalali, **Pouria Khosravi**, Pier Francesco Giordano and Maria Pina Limongelli. *IABSE Congress Reports*, vol. 26, pp. 815–822, Incheon, 2026.

[Unpublished master’s thesis](https://www.politesi.polimi.it/handle/10589/240866) with Zahra Jalali Varnamkhasti, Politecnico di Milano, July 2025.
