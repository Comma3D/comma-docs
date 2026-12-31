---
title: uSmoothPolySrf
weight: 5
aliases:
  - /help/usmoothpolysrf/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Brep** | `uSmoothPolySrf` |

Turns a long object made of many flat faces, such as a Civil 3D corridor solid, a bridge deck or a barrier, into a smooth one with a few curved faces. It finds the profile and the stations by itself. No direction curve is needed.

#### Steps

1. Run `uSmoothPolySrf`. The prompt reads `Select polysurfaces or meshes to smooth`.
2. Select the objects and press Enter. Objects selected before the command are used at once.
3. Each result is compared with its source: corners stay in place, sharp edges stay edges and a closed solid stays closed.
4. Results keep the name, layer, color, material and user text (IFC data) of the source.
5. The command line shows how many objects were smoothed, how many of them are approximate and how many were not done. Objects that were not done stay unchanged and are selected.

#### Options

| Option | Values | What it does |
| --- | --- | --- |
| DeleteOriginal | No, Yes (default No) | Deletes the source of each smoothed object. |

Approximate means that corners moved by more than the file tolerance, or that a straight part got a slight curve. The line shows the distance.

To loft separate surfaces along a direction curve, use uCombineNurbs. The Line and Curve modes of older versions are there.
