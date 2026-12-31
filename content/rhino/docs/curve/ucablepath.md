---
title: uCablePath
weight: 5
aliases:
  - /help/ucablepath/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Curve** | `uCablePath` |

Draws smooth prestress cables along a reference line. You give the points of the cables in cut sections, place the sections at stations of the line, and set what is allowed at each point. The cables go through all points and keep a minimum radius.

#### Steps

1. Run `uCablePath` and click **Reference line...**. Select one curve, or several that join.
2. Draw each cut section flat in Rhino, at scale 1:1, anywhere in the drawing. Click **New section...** and answer three questions:
   - the boundary curves of the section (Enter for none);
   - the cable points: points, circles or blocks, together with the texts that give their numbers;
   - the point of the section that lies on the reference line.
3. Click **Add stations...** and type distances and section names, for example `0 Top, 9000 Joint, 22000 Bottom`. Distances are in mm along the line in plan. **Repeat...** copies a group of stations to the next spans.
4. Click a point in the drawing of the window or in the viewport, and set its type and direction.
5. Read the **Result** tab. A place with a radius that is too small is red, in the window and in the viewport.
6. Click **Create cables**. Click it again after a change: the cables get their new shape and keep their layer.

#### Cable numbers

The number connects the sections: point 1 of every section is cable 1. The numbers are read from the texts (`1` or `L01`). Without texts the points are numbered from left to right. **Number...** changes them. A cable starts and ends where its number starts and ends, so one set can have cables of different lengths.

#### Changing a point

- Move the point in the flat section in Rhino, or type `y` and `z` in the table of the **Sections** tab. Each follows the other.
- `y` is the distance to the right of the reference line, looking along it. `z` is the height above it.
- A change in a section reaches every station that has this section. On the **Station** tab you can change one station only.

In the drawing of the section, turn the wheel to zoom, drag with the right button to move, and double-click to see the whole section.

#### Between two stations

Where a cable has the same `y` at two neighbouring stations, it runs parallel to the reference line, on a straight line and on a curve. It leaves the parallel only:

- beside the straight part of a coupler or an anchor, by a few millimetres on a sharp curve;
- at a corner of the reference line;
- when you give the point another direction (**Pick vector...** or **turned ... left**);
- when the minimum radius cannot be reached otherwise. The **Result** tab then says between which stations and by how much.

Where `y` changes, the cable moves over in a smooth curve between the two stations. On a curved line, place stations close enough there.

#### Side shift

When two couplers need more room beside each other, select the point and type **Side shift of the cable** in mm (+ to the right, − to the left). The straight part moves as a whole, the heights stay, and the cable comes back to its own path within the length you give. With 0 the command takes the shortest length that keeps the minimum radius.

#### Both sides

Draw the cables of one side only and tick **Both sides** on the **Rules for the whole cable** tab. Every cable also gets its mirror image across the reference line. The image of cable 3 is called 3M.

#### Coordinate table

**File** → **Coordinate table for Excel...** writes the `y` and `z` of all cables to an `.xlsx` file: every so many mm, at the stations, or at a list of distances. You can start a new sheet at every station with a chosen section, count from the end, and add a column for the duct.

#### How the sections stand

| Sections stand | What it does |
| --- | --- |
| vertical, square in plan (default) | The section stands vertical and is square to the line in plan, as in Civil 3D. |
| square to the line in 3D | The section is square to the line in space, so it leans with the slope. |

`Skew` on the **Station** tab turns one section, for a skew joint.

#### Point types

| Type | What it does |
| --- | --- |
| Tangent point | The cable is parallel to the reference line. |
| Real coupler | Straight 900 mm on both sides, may turn up and down by 20°. |
| Virtual coupler | As above, without the straight part. |
| Pass point | Only goes through the point. |
| Anchor | Straight 500 mm at the end of the cable. |

You can change these values and add your own types on the **Point types** tab. **Save as...** keeps them for other drawings.

#### Good to know

- The set is saved in the Rhino file. Save the file and run the command again to go on.
- **File** exports a set to a `.ucable` file and imports a set, or only its sections, in another drawing. An imported section has no link to a 2D drawing.
- The command does not check the distance to the concrete surface or between cables.
