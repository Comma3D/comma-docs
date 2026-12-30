---
title: uSectionDrawing
weight: 3
aliases:
  - /help/usectiondrawing/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Drafting** | `uSectionDrawing` |

Makes sections, plans and elevations of the model with everything behind the cut: hidden lines removed, cut parts hatched, the parts behind filled, with levels, dimensions and a title block. It opens in its own window and is also a Windows program that works without Rhino.

#### Steps

1. Run `uSectionDrawing`. With objects selected the window takes only those, else the whole model.
2. Choose the cut above the 3D view: along X or Y, a level, along or across the model, a line, a face, 2 points, a curve, or one of the four elevations.
3. Drag the orange arrow to move the cut, the round handles to turn it and the square one to change the depth, or type the values.
4. Set scale and paper above the drawing. Click the title block to fill it in.
5. Click `Insert in Rhino` and pick the lower left corner, or press Enter to keep the position of the drawing. It arrives as one group. Or save it as PDF, DXF, Rhino or SVG.
6. After a change in the model, click `Update from Rhino`. The drawing does not follow the model by itself.

#### Options

| Option | Values | What it does |
| --- | --- | --- |
| CPlane | World, 3 points | X, Y, levels and elevations follow this plane. |
| Section along a curve | Offset, Depth, Heights ×, Start station | Click a curve, such as a road axis: the section follows it and is laid out flat, with stations below. Heights × draws heights larger than lengths; levels and dimensions keep the true values. Along and Across make a straight section at the point you clicked. |
| Solid fill | Depth 254 to 251, layer colour, material | Colour of the parts behind the cut. With depth, nearer parts are lighter. |
| Override colour | Lines, Solid fill, Cut hatch | Own colours for the selected objects or layers. Click an object or a layer name first. |
| View direction and lock | Top, Bottom, Front, Back, Left, Right, lock | Turns the 3D view. With the lock on, dragging moves the view and never turns it. |
| Display | Shaded, Rendered, Ghosted, Wireframe | How the 3D view shows the model. The drawing does not change. |
| Mesh lines | Clean, Strong, All | Clean leaves out the lines between the flat pieces of a curved mesh, such as a pipe. Strong does so for very coarse pipes of 6 to 8 sides too. All draws every fold above 25°. |
| Hidden lines | Off, Chosen, All | Dashed lines for edges that are covered by other parts. With Chosen, select a layer or an object and set Hidden to Show. |
| Layer mapping | 2D level 1 to 4 | The layer, colour and line weight of each kind of line. An object without a level is level 1. A level you set in the window of Rhino is saved on the object as `u2DLevel`, the same as with the command u2DLevel. |
| Dimension, Level, Measure | Click points | Adds dimensions and levels to the drawing. Select one and press Delete to remove it. |

Hidden objects and layers that are off are in the layer list too, switched off. Tick them to draw them. Hidden objects have their own entry, `Hidden objects`, below their layer.

Parts smaller than 0.6 mm on paper are left out; change this in the drawing options. Level 0 is always Z = 0 of the world.

Along a curve, the depth ends at the centre of the tightest bend on the side you look at. The drawing then says how far it goes.

#### Several drawings

The list **Drawings** at the left holds all drawings of the model. Each one keeps its own cut, depth, scale, paper, hidden layers, dimensions and title. Colours and the layer mapping are the same for all.

1. Click `+` for a new drawing, then choose its cut. The other drawings stay as they are. `Duplicate` also copies the dimensions.
2. Click a drawing in the list, or its name in the 3D view, to open it. Double-click it in the list to rename it, drag it to sort. Upright sections get the letters A-A, B-B and so on by themselves.
3. On a plan, click `Section on this plan` (S), then where the section starts, where it ends and the side to look at.
4. With `Several sections`, add parallel sections at equal distances. When the open section belongs to a curve, such as a road axis, they are square to the curve, one at each station.
5. Tick the drawings to save and choose `Ticked drawings` next to Save. PDF gets one page for each drawing. In DXF and Rhino they stand side by side at 1:1; in Rhino each is a group with its title below.

Plans show where the other sections cut: the letter, the number of the sheet and an arrow the way the section looks. The marks follow the sections. Double-click a mark to open its section. `Section marks` turns them off.

The list is kept on this computer for each file name. It is not stored in the `.3dm`, so another computer does not have it. A Rhino file without a name keeps its list only until the window closes.

#### Windows program

After you install or update CommaRh, start Rhino once. **uSectionDrawing** is then in the Start menu, and you can pin it to the taskbar. It opens `.3dm` and `.ifc` files and uses the CommaRh licence of this computer. Your model stays on the computer: the program opens no connection.

Both need the Microsoft Edge WebView2 Runtime, which is part of Windows 11. If it is missing, uSectionDrawing says so.

Removing CommaRh in the Package Manager leaves the program. To remove it too, delete its shortcut and the folder `%LOCALAPPDATA%\CommaRh\uSectionDrawing`.
