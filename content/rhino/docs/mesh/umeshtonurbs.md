---
title: uMeshToNurbs
weight: 2
aliases:
  - /help/umeshtonurbs/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Mesh** | `uMeshToNurbs` |

Converts meshes, typically imported IFC meshes, into NURBS polysurfaces. It recognises planes, cylinders, cones, spheres, tori and extruded faces, and turns decks, barriers and corridors into smooth faces along their line. Every result is compared with the mesh; what cannot be converted safely stays a mesh and is reported.

#### Steps

1. Run `uMeshToNurbs`. The prompt reads `Select IFC meshes (Enter = all meshes)`. Select meshes, or press Enter to take every mesh in the model, including hidden and locked ones.
2. Choose `Quality`: `Fast`, `Balanced` (default) or `Tight`. Choose `Output`: `Replace` (default) or `Copy`. `Tolerance` and `TimeLimit` can stay as they are.
3. Optional: set `Advanced` to Yes to show `Mode`, `Method`, `HealOpen`, `MaxFaces`, `CheckObjects` and `Report`. These settings stay until `Advanced` is set to No or Rhino closes.
4. Press Enter to start. A progress meter runs; press Esc to cancel.
5. Read the summary: `exact NURBS`, `faceted` (flat faces only), `partial` (the converted pieces become NURBS, the others stay meshes and are selected) and `kept as mesh`. A second line counts the approximate results, see below.
6. Read the suggestions for meshes that were not converted. If `Report` is Yes a CSV file is written.

#### Options

| Option | Values | What it does |
| --- | --- | --- |
| Quality | Fast, Balanced, Tight (default Balanced) | Fast makes flat faces only, without recognition. Balanced recognises round and smooth faces. Tight does the same with stricter circle and merge settings and does not heal open meshes. |
| Output | Replace, Copy (default Replace) | Replace deletes the source meshes; Copy keeps them. |
| Advanced | No, Yes (default No) | Shows the advanced options below. No sets them back to their defaults. |
| Mode | Auto, Primitives, Pipe, Extrude, Freeform | Auto and Primitives use the surface recognition. The others force one of the older ways: pipe, extrusion or freeform. |
| Method | Smart, Faceted, Analytic | Conversion method. |
| HealOpen | No, Yes (default Yes) | Tries to close small gaps in open meshes before conversion. |
| Tolerance | 0 to 100, default 0 | Fit tolerance. 0 detects the resolution of the IFC data automatically. |
| TimeLimit | 1 to 600 seconds, default 5 | Time allowed for each object. |
| MaxFaces | 0 to 1000000, default 0 | Only meshes with at most this many faces are converted. 0 turns the filter off. |
| CheckObjects | KeepMesh, ToBrep | What to do with pieces that need checking: keep them as meshes, or convert them to faceted breps. |
| Report | No, Yes | Writes a CSV named &lt;name&gt;_NURBS_&lt;yyyyMMdd_HHmm&gt;_report.csv next to the document, or on the Desktop if the document is not saved. |

Use Copy first on large files so the original meshes stay available for comparison. Approximate results leave the file tolerance, by at most 0.5 mm or by the rounding of the mesh coordinates. A turn of more than 20 degrees along a deck or barrier stays a sharp edge. A long corridor can take several seconds. For polysurfaces, such as Civil 3D solids, use `uSmoothPolySrf`.
