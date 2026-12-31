---
title: Changelog
weight: 4
---

What changed in each **CommaRh** Package Manager version.

Report a new problem on [Issues](https://github.com/Comma3D/comma-docs/issues?q=is%3Aissue+label%3Arhino). Release tags: [CommaRh-v* on comma-docs](https://github.com/Comma3D/comma-docs/releases).

Short notes for Package Manager users.

## [26.4.0] - 2026-12-30

- New command uLoftBuild (Brep): builds members such as bridge girders along an alignment. Draw any section in the window or take curves from Rhino, hold it with constraints and dimensions, and give the values at stations. Click a dimension to change it. The member follows when its line changes.
- New command uMacro (Drafting): edit one part with any Rhino command, then put the result on every equal copy, moved or turned. One Undo takes it all back.
- New command uCablePath (Curve): draws smooth prestress cables through the points of your cut sections, placed at stations of a reference line, and keeps a minimum radius. It can shift couplers sideways, mirror the cables to the other side of the line, and write a coordinate table for Excel.
- uIfcExport can run from a macro or script: type -uIfcExport (with a hyphen) and give the settings and the file name on the command line.
- uIfcExport, IFC 4.3 bridge mode: checking tools no longer report a missing usage type for each bridge part.
- uIfcImport and uIfcInstall no longer use the Python package orjson, which has a published security problem without a fix. Importing works as before. You do not have to run uIfcInstall again.
- uIfcImport with the xBIM engine: models are now placed at the right coordinates. In files whose site has its own position, the whole model could land in the wrong place without a warning. If you imported such a file with xBIM before, import it again. The IfcOpenShell engine was not affected.
- uIfcImport: repeated parts that become blocks stay in place in files with very large coordinates (UTM).
- uLoftPro: you can draw the section standing on the rail, or in Front or Right view. Before, only a section drawn flat in Top view worked; a standing one gave a broken surface. Flat sections work as before.
- uGap: Max is now the largest gap between the two objects, measured from the source to the nearest point of the target. Before, it was the distance between their far ends. Values you measured with Max in older versions can be too large.
- The old hidden commands uDrawing, uOrient, uHatch2D and uHatch3D are removed. Use uSectionDrawing.
- Safety: an old web page that no command used is removed from the plug-in, and the list of third-party components is complete.
- License: uIfcImport, uNurbsPatch, uMeshPatch, uFindCreateBlock and the Object panel (uObject, uSelectSimilar) now need a license when the 45-day trial of the computer is over. During the trial and with a key nothing changes. A locked command tells you to run commaRegister.

## [26.3.1] - 2026-12-30

- Attribute Manager: Rhino no longer closes when you open another file or delete objects while the window is open.
- Attribute Manager: the table empties when you open another file in the same Rhino window. Press Sync to read the new file. Press Set before you open another file: edits that were not Set are lost.
- Object panel and Select Similar: Rhino no longer closes when a selected object was deleted.
- Layer setup: linetypes that are missing in the file are now created. For rows saved in an older version, open a file that has the linetype, press Get and save once.
- Animation: joints and snapped objects stay in place in the exported video, camera keys look at their target, and players show the right colours.
- Animation: saving another file with the panel open no longer replaces its animation.
- Your saved setups (layers, attributes, rules, filters, moves, Quick Tools) are no longer lost when their file is damaged. Comma keeps the damaged file with the ending .bad and tells you where it is.
- uMeshPatch no longer freezes Rhino with a small edge length: it follows the units of the file, shows how many vertices you will get, refuses meshes that are too large, and Esc stops it. It is also much faster.
- uMeshPatch makes a patch for every closed boundary you select, keeps all corners, and DeleteInput only removes the boundaries that were patched.
- uMeshPatch can make a NURBS surface (Output = Nurbs) that follows the boundary within a tolerance you set.
- New uNurbsPatch (commaMenu › Surface): one NURBS surface through a closed boundary of curves and surface edges. It follows the boundary within a tolerance you set, can join the neighbouring surfaces smoothly (Tangency or Curvature), can pass through points, and shows a preview before you create it.
- uMeshToNurbs recognises round parts much better: bolts, pipes, bends, cones and rounded plates become clean surfaces, and nuts keep their six sides. Each result is compared with the mesh first. The command line tells how many results are approximate (up to 0.5 mm, or the rounding of the file).
- uMeshToNurbs turns bridge decks, barriers and corridors into smooth faces along their line.
- uFindCreateBlock finds more copies: also those whose faces are cut into other triangles.
- Object panel, Select Similar: the new row "Same shape, any position" finds every copy of a part, moved or rotated. It is ticked by default for solids and meshes. Selecting by radius no longer selects lines.
- uMeshOutline shows holes (Holes = No for the old result), draws circles and arcs, joins parts less than 1 mm apart, puts the outline on the plane you chose, and also takes blocks and SubD. It is several times faster on large models.
- uSmoothPolySrf is simpler: select a corridor solid, a deck or a barrier and press Enter. It finds the profile by itself, checks every result against the source, keeps names and IFC data, and selects the objects it could not do. The Line and Curve modes are gone, use uCombineNurbs for them. Macros that set the old options need a change.
- uSectionDrawing keeps several drawings of one model in a list, each with its own cut, scale, paper and dimensions. The list stays on your computer, not in the Rhino file.
- uSectionDrawing: plans show section marks (A-A with the sheet number). Click two points on a plan to make a section, or add a whole series at equal distances or along a curve by station.
- uSectionDrawing saves all ticked drawings at once: one PDF with a page each, or side by side in DXF and Rhino.

## [26.3.0] - 2026-12-23

- New uSectionDrawing (commaMenu › Drafting): sections, plans and elevations of your model with everything behind the cut, hatches, levels, dimensions and a title block. Save as PDF, DXF, Rhino or SVG, or insert the drawing in Rhino.
- uSectionDrawing leaves out the mesh lines of pipes, cables and other curved parts, so the drawing stays clean.
- uSectionDrawing can show hidden parts, such as piles below a slab, as dashed lines.
- uSectionDrawing can cut along a curve, such as a road axis, and lays the section out flat with stations. Heights can be drawn larger than lengths.
- 2D levels are now saved on objects as `u2DLevel`. Old levels are still read.
- uSectionDrawing is also a Windows program: after the update, start Rhino once and find it in the Start menu. It opens .3dm and .ifc files without Rhino and uses your CommaRh license.
- License: you get a message when Windows does not let CommaRh save the key; your previous key stays.

## [26.2.7] - 2026-12-20

- License: activating another Comma app (CommaCad, CommaRvt, CommaTs) on the same computer no longer asks CommaRh for its key again. Each app keeps its own key; your current key is kept on first start.
- License Manager (commaRegister): the License key box shows the key in use, greyed out. Remove clears only the CommaRh key; then you can activate a new one.
- IFC export: the last command-line line is the path of the exported file.
- IFC export no longer shows up in Undo.

## [26.2.6] - 2026-12-06

- Attribute Manager: new Score tab shows how much of the picklist is filled, by class, group and parameter. Click a line to select those objects in Rhino.
- Attribute Manager: Check rules finds values that differ from a rule, cells a rule would fill, clashes and values not in the list. Nothing is changed.
- Attribute Manager: the ? buttons open step-by-step guides for the picklist and for Rules.
- Attribute Manager: the Rules dialog is simpler; New, Copy, Move and Delete are in the right-click menu. Suggest is gone.
- Model.html: Picklist › Score… shows the same score.
- New command icons and a lighter commaMenu.


## [26.2.5] - 2026-12-05

- Attribute Manager: new Rules… fills values by condition for the whole model, with a preview before anything changes. Values can be text with `{Key}` or `{Layer:-1}`, geometry, or a formula as in Excel (`left`, `mid`, `split`, `replace`, `if`, `text` and more).
- Attribute Manager: long rule lists fold into groups (`Main/Sub`); a box in the header turns every rule on or off, and you can select several rules and tick one.
- Attribute Manager: a picklist can carry rules. Copy a picklist rule to change it, and Save picklist… writes the picklist with its rules, so one Excel file and one JSON file are enough for a customer.
- Attribute Manager: Filter… keeps the rows that match a condition (And/Or, brackets, saved by name); click a column header to sort; Group by Color (display).
- Visibility: Edit… builds a condition filter, saved by name; click a column header to sort.
- Visibility: Hide and Isolate with no row selected now act on the rows shown.
- Model.html: Filter… with the same condition filter; Colour by repeats its colours instead of turning grey after 20 values.
- IFC install: installs only the package versions CommaRh was tested with and checks every file. IFC import and export run Python isolated and warn when the installed packages differ.

## [26.2.4] - 2026-11-29

- Attribute Manager: the Properties panel groups parameters by property set (Pset). Click a band to open or close it; ⊞ ⊟ open or close all; Psets ▾ chooses which sets show.
- Attribute Manager: Psets ▾ in the table shows or hides the columns of a property set.
- Attribute Manager: column headers show the underscore in names such as Pset_WallCommon.
- IFC import: shared geometry from the xBIM engine comes back as blocks.
- Model.html: the structure tree can show Groups (IfcGroup, systems, zones).
- Model.html: Properties has Psets ▾ and ⊞ ⊟; Open IFC and Save start in the same folder (Edge, Chrome).

## [26.2.3] - 2026-11-24

- Attribute Manager: scrolling sideways with a picklist no longer closes Rhino.
- Attribute Manager: columns with a list have a tinted header and ▾; double-click a cell to pick a value with search.
- Attribute Manager: the picklist filter menu stays open while you tick values; the table updates once it closes.
- Attribute Manager: Cal Volume, Cal Area, units, Import and Export are under the new Options ▾ button.
- Package Manager: the CommaRh link opens this guide.
- IFC export can also save Model.html next to the IFC (off by default).
- New uBcf window: BCF issues with type, status, priority, assigned to, due date and labels, comments, filters, new issue from the view. Opening a returned copy merges its comments and status.
- Model.html: issues keep the same fields; add comments, change status and save the .bcfzip in the page. Issue adds to the open BCF file.
- Model.html: file summary, structure search, view cube, status bar, Review of the changes before Save, keyboard shortcuts, edit a cell for all selected rows.
- Model.html search finds Japanese, Korean and Chinese text, full-width and half-width letters.
- Model.html: section box and section plane, measure distance and height with a snap marker, display mode under the view cube, expand and collapse the structure tree.
- New uAnimation panel: move parts along curves, lines and axes, play, and export one MP4 video or PNG frames.
- IFC export: xBIM IFC4 files open in more viewers; non-ASCII project names no longer stop the Python engine.
- IFC export writes standard properties with their IFC type (for example IsExternal as a true/false value), so IDS and model checkers read them right.
- IFC import: both engines rebuild the same layers (building level included); blocks come back as blocks.

## [26.2.2] - 2026-11-20

- Visibility panel: Sync takes Visible, Selected or All objects. The value filter has (All), (None) and a clear button; key value search takes wildcards.

## [26.2.1] - 2026-11-20

- Model.html: structure tree (project, site, building, storey, objects), display modes, Table and Properties can be hidden, drag to widen panels.
- Model.html: picklist from Excel, with a check and a prompt for an AI.
- Model.html: one-line toolbar; selecting on large models with a picklist is faster.

## [26.2.0] - 2026-11-19

- Attribute Manager: project picklists fill class, values and IfcType from the layer name. Double-click Id to change the class and move the layer.
- IFC import and export keep units, quantities, types and layers from Revit, Tekla and Allplan files.
- IFC export works with any layer names; the layer is kept as the property Rhino.Layer.
- uIfcExportHtml writes Model.html next to an IFC file: an offline viewer and attribute editor.
- IFC export can group objects by the layers below the storey (IfcGroup, off by default).
- Attribute Manager: picklist filter takes several values; large tables edit much faster.
- Visibility panel filters by key and value; Ctrl / Shift multi-select, Alt+click isolates.
- IFC import puts objects of one name on one layer under the storey; Comma files keep their layers.
- IFC export shows the Site / Building / Storey tree your layers give before you export.
- commaMenu: launcher with search and a short description per command.
- Sort toolbar Loft has Type and Closed. Try Get Circle fits faceted circles to the true radius.
- Cleaner dialogs: buttons fit their text, one action row on the right.
- Runs on Rhino 8 and Rhino 9.

## [26.1.9] - 2026-11-14

- Attribute Manager and Visibility panels: faster Sync, Id-based CSV/JSON, group colors.
- DWG send: hatches stay in place (no Y-mirror); Import Unit default is From DWG.
- Merge layers by level moves objects up the tree; Face from direction has X/Y/Z/Pick preview + Flip.
- Help and About open the online docs website.

## [26.1.8] - 2026-11-11

- Mesh to NURBS handles tubes, fasteners, and multi-piece models better.
- Faster and more stable on large meshes.

## [26.1.7] - 2026-11-06

- Mesh to NURBS improved for beams, columns, and pipes.

## [26.1.6] - 2026-11-05

- DWG / AutoCAD export keeps curves joined more reliably.
- Better handling of large batches and freeform curves.

## [26.1.5] - 2026-11-04

- Cleaner curve export to AutoCAD.
- Simpler quality choice for mesh to NURBS; partial results keep the good pieces.

## [26.1.4] - 2026-11-03

- Fixes for current Rhino 8 / Windows setups.
- Mesh tools easier to find in the menu.
- Clearer IFC export defaults for site and storeys.

## [26.1.3] - 2026-11-03

- Package update (follow-up load fix in 26.1.4).

## [26.1.2] - 2026-10-18

- DWG and annotation stability improvements.
- IFC import layers follow the building structure by default.
- Menu and panels polished.

## [26.1.1] - 2026-10-16

- DWG stability in the Package Manager build.
- Packaging fixes for IFC tools.

## [26.1.0] - 2026-09-01

- Tools grouped by type: Doc, Curve, Surface, Brep, Mesh, Drafting, CAD, IFC.
- New object, tolerance, sort, and block-finding workflows.
- About and licence entry updated for this layout.

## [26.0.3] - 2026-08-26

- Clearer layer naming when using a main layer.

## [26.0.2] - 2026-08-04

- Optional main layer for nested layer buttons.

## [26.0.1] - 2026-07-19

- Mesh conversion and outline improvements.
- Licence and registration polish.

## [26.0.0] - 2026-07-07

- Signed licence keys.
- Typed IFC shared parameters.
