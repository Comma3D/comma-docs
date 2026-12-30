---
title: uMeshPatch
weight: 1
aliases:
  - /help/umeshpatch/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Mesh** | `uMeshPatch` |

Fills closed boundary curves with a relaxed triangle mesh, or with one NURBS surface that follows the boundary within a tolerance.

#### Steps

1. Run `uMeshPatch` and select the boundary curves. Each curve, or group of curves that join, must form a closed loop. Every loop gets its own patch.
2. Check the options. Lengths are in the units of the file; for a mesh the prompt also shows about how many vertices it will get. The command always stops here, also when the curves were selected before.
3. Press Enter to create. Press Esc to stop; nothing is added then.

#### Options

| Option | Values | What it does |
| --- | --- | --- |
| Output | Mesh, Nurbs (default Mesh) | Triangle mesh, or one NURBS surface trimmed with the boundary curves. |
| BoundaryEdgeLength | Number | Mesh only. Target edge length along the boundary. The first value comes from the size of the boundary. The last value is kept and converted when the next file uses other units. |
| Grading | 1 to 1000, default 2.0 | Mesh only. Edge growth toward the middle. 1 means uniform. |
| RelaxIterations | 1 to 5000, default 200 | Mesh only. Number of smoothing passes. |
| SlideBoundary | Fixed, Slide (default Slide) | Mesh only. Whether boundary vertices may slide along the boundary. Corners stay. |
| RelaxMode | Laplacian, Tensile (default Tensile) | Mesh only. Smoothing method. |
| Tolerance | Number, default the file tolerance | Nurbs only. Largest distance allowed between the surface and the boundary. |
| Shape | Taut, Smooth (default Taut) | Nurbs only. Taut stays close to the mesh, like a stretched membrane. Smooth bends as little as possible and can bulge. |
| MatchAttributes | No, Yes (default Yes) | Gives each patch the layer and attributes of the first curve of its boundary. |
| DeleteInput | No, Yes (default No) | Deletes the boundary curves of the patches that were created. |

#### Good to know

- A mesh of more than about 200,000 vertices is not started. The command line names the smallest `BoundaryEdgeLength` that fits.
- Holes are not supported: a loop inside another loop gets its own patch.
- When the NURBS surface cannot reach `Tolerance`, the command line gives the largest distance and where it is. Split the boundary there or use `Output=Mesh`.
- To join neighbouring surfaces smoothly, use `uNurbsPatch`.
