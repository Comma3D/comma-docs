---
title: uNurbsPatch
weight: 2
aliases:
  - /help/unurbspatch/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Surface** | `uNurbsPatch` |

Makes one NURBS surface through a closed boundary of curves and surface edges. The surface follows the boundary within a tolerance and can join the neighbouring surfaces smoothly.

#### Steps

1. Run `uNurbsPatch` and select the boundary: curves, edges of surfaces, or both. They must join into a closed loop. Every loop gets its own surface.
2. Look at the preview. The command line gives the largest distance from the boundary and, next to other surfaces, the largest angle.
3. Change the options. The preview is updated after each change.
4. Press Enter to create. Press Esc to stop; nothing is added then.

#### Options

| Option | Values | What it does |
| --- | --- | --- |
| Continuity | Position, Tangency, Curvature (default Tangency) | How the surface joins the neighbouring surfaces. Position only touches, Tangency has no crease, Curvature also has the same bend. Shown when the boundary has surface edges. |
| EdgeContinuity | Click edges | Sets the Continuity of single edges: choose the level, then click close to each edge. Shown when the boundary has two or more surface edges. |
| Shape | Smooth, Taut (default Smooth) | Smooth bends as little as possible and can bulge. Taut is flatter, like a stretched membrane. |
| Tolerance | Number, default the file tolerance | Largest distance allowed between the surface and the boundary. |
| Untrimmed | No, Yes (default No) | Makes a surface whose own four sides are the boundary. Shown when a boundary has four sides. |
| InnerPoints | Points, point clouds, curves | The surface passes through these points or curves. Shown when there is one boundary. |
| MatchAttributes | No, Yes (default Yes) | Gives the surface the layer and attributes of the first object of its boundary. |
| DeleteInput | No, Yes (default No) | Deletes the boundary curves. Surfaces whose edges were used stay. |

#### Good to know

- Holes are not supported: a loop inside another loop gets its own surface.
- At some corners the edges do not allow a smooth join. The surface is then less smooth close to that corner, and the command line gives the number of corners.
- When the surface cannot reach `Tolerance`, the command line gives the place. Add a curve to split the boundary there, or raise `Tolerance`.
- For a mesh in the same boundary use `uMeshPatch`.
