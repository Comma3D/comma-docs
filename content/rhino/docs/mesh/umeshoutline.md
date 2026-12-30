---
title: uMeshOutline
weight: 3
aliases:
  - /help/umeshoutline/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Mesh** | `uMeshOutline` |

Creates the outlines of objects as seen from a plane, with their holes. Round parts become circles and arcs. Outlines are placed on layers named Outline::&lt;source layer&gt; and can be merged by layer, by object or all together.

#### Steps

1. Run `uMeshOutline`. The prompt reads `Select objects to outline` (surfaces, polysurfaces, extrusions, meshes, SubD, blocks).
2. Set `Plane`, `Merge` and `Holes` if needed. They are kept until Rhino closes. Objects selected before the command use them at once.
3. Select the objects and press Enter.
4. The outlines are created on the layer `Outline::<source layer path>` (`Outline::Merged` for All) in the color of the source layer, and are selected.
5. The command line reports the number of outlines and holes.

#### Options

| Option | Values | What it does |
| --- | --- | --- |
| Plane | CPlane, World, View (default CPlane) | Direction to look from. With CPlane and World the outline lies on that plane, with View it faces the view at the middle of the objects. |
| Merge | All, ByLayer, PerObject (default ByLayer) | All makes one outline set, ByLayer one per source layer, PerObject one per object. |
| Holes | Yes, No (default Yes) | No keeps only the outer outlines. |

Objects need not be closed. Parts less than 1 mm apart become one outline. A round part of a mesh becomes an arc when at least four of its pieces lie on one circle, so a bolt with 12 sides gives a circle; a hexagon keeps its corners. Parts of a block on hidden layers are left out.
