---
title: uLoftBuild
weight: 4
aliases:
  - /help/uloftbuild/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Brep** | `uLoftBuild` |

Builds a member along an alignment, for example a bridge girder. You draw its section, hold the section with constraints and dimensions, and give the values of the dimensions at stations. The member is one block. When the alignment moves, the member follows.

For a quick loft of a section that does not change, use [uLoftPro](../uloftpro/).

#### Steps

1. Run `uLoftBuild` and click **Select alignment...**. Select one curve, or several that meet end to end.
2. Draw the section in the window with **Line** and **Arc**: click corner after corner, then the first one again. The orange circle is the alignment. Or click **Take from Rhino** and select curves that are drawn flat, at scale 1:1.
3. The command finds the relations that the drawing shows, for example level and upright edges.
4. Add dimensions until the drawing says **Fully defined**.
5. Open the **Station** tab, add distances and type the values that change along the line.
6. Click **Create**. Later, select the member, run `uLoftBuild` again, change it and click **Update**.

**Bridge template...** fills all of this for a balanced cantilever bridge with 3 spans.

#### How constraints work

The corners of a section can move. Every constraint takes away some of that freedom.

- A **relation** says how edges and points lie to each other: level, parallel, symmetric. It has no value.
- A **dimension** has a value: a number (`0.4`), a name (`H`) or a formula (`H/2`). A new name becomes a parameter, with a column on the **Station** tab.
- **Blue** parts can still move, and you can drag them. **Black** parts are held. The corner of the drawing says how much is free.
- When a value changes, the command finds the shape that meets all constraints and is closest to your drawing. It keeps each part on the side where you drew it.
- A dimension that already follows from the others is added as a **reference**: it stands in brackets and only shows its value. A constraint that conflicts with others is refused, and the message names them.
- A value that would turn the shape inside out is refused. The section is checked at every station.

Example: a wall with level and upright edges needs its height `H`, its thickness and its place. When you change `H` from 3 to 5 at one station, only the height there changes.

#### Changing a value

Click a dimension in the drawing and type. Enter takes the value, Esc leaves it.

| You type | What happens |
| --- | --- |
| `2.8` | Changes the parameter of this dimension: at the shown station when stations give it a value, else everywhere. |
| `H` or `H/2` | Uses this parameter or formula. |
| `H = 2.8` | Names the dimension and gives it a value. |

#### Relations

Select points and edges, then click the icon. Or click the icon first and select afterwards.

| Icon | Select | What it does |
| --- | --- | --- |
| Horizontal, Vertical | an edge or two points | level, upright |
| Perpendicular, Parallel | two straight edges | square to each other, same direction |
| Tangent | an edge and an arc, or two arcs that meet | no corner between them |
| Coincident | two points, or a point and an edge | the point lies there |
| Concentric | two arcs | same centre |
| Collinear | two straight edges | on one line |
| Symmetric | two points | same distance left and right of the alignment |
| Equal | two edges or two arcs | same length or radius |
| Fix | a point | stays where it is |

#### Dimensions

| Icon | Select | Measures |
| --- | --- | --- |
| Horizontal distance, Vertical distance | an edge or two points | across, up |
| Length | an edge or two points | along the edge |
| Thickness | a point and an edge, or two edges | square to the edge |
| Angle | two straight edges | degrees |
| Slope | a straight edge | percent |
| Radius | an arc | radius |

#### Mouse and keys

| Input | What it does |
| --- | --- |
| Wheel | Zooms at the pointer. |
| Right drag or middle drag | Moves the drawing. |
| `F`, or double-click beside the outline | Shows the whole section. |
| Click, box | Selects. A click beside the outline clears the selection. |
| `Ctrl+Z`, `Ctrl+Y` | Undo and redo, also of single corners while you draw. |
| `Delete` | Deletes the selected dimension, relation or points. |
| `Esc` | Stops the tool, then clears the selection. |

#### Tabs

| Tab | What it holds |
| --- | --- |
| Parameters | Name, value or formula, and how the value runs between two stations: linear, parabola or step. |
| Station | Distances along the alignment, the section there, where a new part starts, and the values of the parameters. |
| Points | The corners with their places. A formula in X or Y holds a corner from the alignment, without a dimension. |

#### Good to know

- Free curves in a section are replaced by arcs within the file tolerance.
- When you change the curves of a section in Rhino, the member follows. Dimensions keep their values.
- **Sections every** puts more sections between the stations. Use it on a curved alignment.
- The command draws shapes. It does not check strength or stability.
