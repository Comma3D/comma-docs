---
title: uAttribute
weight: 4
aliases:
  - /help/uattribute/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Doc** | `uAttribute` |

Opens the Comma Attribute Manager, a modeless table of object Layer, Name, Color and user-text keys. You edit values in bulk, fill them from a project picklist, group and color objects by a key, and exchange the table with the IFC editor (Model.html) as JSON matched by Id.

#### Steps

1. Run `uAttribute`. The Comma Attribute Manager opens.
2. Choose the scope (`Selected`, `Visible` or `All`) and, with `Object ▾`, which object kinds are read. Click `Sync`.
3. Click `Columns` to choose which user-text keys are shown.
4. Optional: click `Picklist` and load a picklist (Comma template `.xlsx`, Classification Manager workbook or `.json`). Tick one or more filter values (for example LOD or phase) in the menu next to it: the menu stays open while you tick, the table updates when it closes.
5. Optional: click `Filter…` next to the search box to keep only the rows that match a condition. It is the filter of [uVisibility](../uvisibility/): And/Or, brackets, filters saved by name. It hides rows only; the button reads `Filter ●` while one is on.
6. Optional: click a column header to sort: ▲, then ▼, then back to the original order. Numbers sort as numbers and empty values come last.
7. Optional: click `Rules…` to fill values by condition, with a preview (see Rules below).
8. Edit cells. Nothing is written until you click `Set`. Columns with a tinted header and `▾` pick from a list: double-click the cell, type to search, press Enter. The value goes to every selected row when the clicked row is part of the selection.
9. Double-click an **Id** cell to open the **Properties** panel for that object (see below). Double-click a plain cell to zoom to the object.
10. Click `Set` to write the edits to the objects.

#### Picklist

A picklist lists the classes of a project (for example wall, beam, track) with their parameters and allowed values. When a picklist is loaded:

- The class of an object is found from its **layer name**. The first four layer segments (Project, Site, Building, Storey) are skipped when the path is longer than four segments.
- The other layer segments fill dropdown values when they match a value of the list exactly.
- `IfcType` is filled from the class.
- Fixed values of the class are written as they are.

Values are matched as written in the picklist. Nothing is translated. Use the search in the picklist or in Model.html to find a value in another language.

#### Properties panel (double-click Id)

| Part | What it does |
| --- | --- |
| Class | Dropdown of the picklist classes. Type to search. |
| Parameters | The parameters of the class, with dropdowns for listed values. |
| Apply | Writes the panel values to the object(s) of the panel only. |

When you pick another class, a prompt asks what to do with the layer:

| Choice | Result |
| --- | --- |
| Rename layer | Renames the object's layer to the class name. Every object on that layer follows. If a layer with that name exists next to it, the objects are merged into it. |
| New layer | Moves only the selected object(s) to a layer of the class name next to their own layer. |
| Cancel | Nothing changes. |

#### Toolbar

| Option | What it does |
| --- | --- |
| Scope | Selected, Visible, All (default Visible). |
| Sync / Set | Read the objects into the table / write the edits back. |
| Columns | Choose, order and save presets of the shown keys. |
| Group by, Collapse, Clear Color | Color model and rows by a key value, or by `Color (display)` (the colour an object is drawn with, so ByLayer and an equal object colour are one group); collapse rows; restore colors. |
| Filter… | Keep the rows that match a condition filter (shared with uVisibility). |
| Rules… | Fill values by condition, with a preview. |
| Column header | Click to sort ▲ ▼. |
| Picklist, filter ▾, ? | Load or save a picklist, filter its parameters (tick several values), open the picklist guide. |
| Object ▾ | Object kinds read by Sync. |
| Options ▾ | Cal Volume, Cal Area, units (m or mm), Import…, Export…. |
| Select all, None, Show, Hide, Isolate, Restore | Act on the objects of the rows shown. |
| Search | `ST*`, `Trade=STR`, `Layer=Walls::*`, `-Slab`, `STR|ARC`. |

#### Rules

Rules… fills values by condition, so a whole model is filled in one go. A rule has a **When** (the uVisibility filter; empty means every row) and **Set** rows (`key = value`).

1. Click `Rules…`. The list on the left holds the rules of the picklist (read-only) and your own.
2. `New`, or `Copy` a rule. Fill `Name`, `When` (`Edit…`) and the Set rows: pick a key, `Add`, type the value.
3. `Preview` lists every change: row, key, old value, new value and rule. Clashes and errors are listed too.
4. `Fill table` puts the values in the table; `Set` then writes them to Rhino (undo works).

- A rule fills empty cells only, unless `Overwrite values` is on. Two rules that give one key different values on one row clash: the cell is not changed and Preview says so.
- A key of the picklist is written only on rows whose class has it.
- Your rules are saved in `%AppData%\CommaRh\Config\AttributeRules.json`. `Import…` and `Export…` exchange them as a file.

**Groups.** A long list folds into groups (`Main/Sub`). Click a group to open it; its box turns all its rules on or off. The box in the column header does the same for every rule shown (a search narrows it). Shift- or Ctrl-click to select several rules and tick one of them to set them all. Right-click the list for `New rule`, `New group…`, `Copy rule`, `Move up` / `Move down`, `Turn on` / `Turn off`, `Move to`, `Rename group…`, `Delete group` and `Delete rule` (Delete group keeps the rules, one level up). Under the list, `Import…`, `Export…` and `Save picklist…`. The `?` button next to Set opens a step-by-step guide. A group only arranges the list: it does not change what a rule does. A group with no rule in it is not saved.

**Rules in a picklist.** A picklist JSON can carry `rules`; they load with the picklist. `Copy` a picklist rule to change it: the copy keeps the name and replaces the picklist rule (the list shows `· replaces picklist`); delete the copy and the picklist rule runs again. A picklist rule you turn off stays off after a restart. To give a customer a picklist with rules, load your Excel picklist, make the rules, click `Save picklist…` and send the JSON file: it loads like any picklist. It holds the picklist rules and your own rules that are on, so turn off the ones that are only for you.

**Score tab.** The Score tab next to the table shows how much of the picklist is filled: filled cells ÷ required cells (the parameters the class needs for the picklist filter). Views: By class, By group, By parameter, Rule check. Click a line to select those objects in Rhino. Objects without a class are counted apart. `Check rules` compares every rule with the table and marks each cell: Matches, Not filled, Differs, No rule, Clash, Error, Not in list. It never writes anything.
**Values.** Text, with tokens: `{Key}` another attribute, `{Name}`, `{Class}`, `{Id}`, `{Layer}`, `{Layer:n}` (1 is the top level, -1 the object's layer) and geometry in metres `{Length}` `{Width}` `{Height}` `{Thickness}` `{Z.min}` `{Z.max}` `{Area}` `{Volume}`. Use `{{` and `}}` for a brace. A value that starts with `=` is a formula, as in Excel: `+ - * / ( )`, `&` joins text, `=` `<>` `<` `>` `<=` `>=` compare (text without case), text goes in quotes (`""` for a quote), positions count from 1.

| Function | Gives | Example |
| --- | --- | --- |
| `left(t, n)` `right(t, n)` | First or last n characters (1 when n is left out) | `= left({Class}, 2)` gives `GR` |
| `mid(t, start, n)` | n characters from position start | `= mid("GR-AN-GW", 4, 2)` gives `AN` |
| `len(t)` | Number of characters | `= len({Class})` gives `8` |
| `split(t, sep, n)` | Part n of the text cut at sep; -1 is the last part; no such part: nothing is written | `= split({Layer:-1}, "_", 3)` gives `C30` for `01_WALL_C30` |
| `concat(a, b, …)` | The values joined, like `&` | `= left({Class}, 2) & "/" & {Level}` gives `GR/L01` |
| `upper` `lower` `trim` | Case; `trim` also turns runs of spaces into one | `= trim({Name})` |
| `replace(t, old, new)` | Every old replaced (Excel's SUBSTITUTE) | `= replace({Class}, "-", ".")` gives `GR.AN.GW` |
| `text(x, d)` `value(t)` | Number to text with d decimals; text to number | `= text({Area}, 2) & " m²"` gives `12.30 m²` |
| `round(x, n)` `abs` `min` `max` `floor` `ceiling` `mod(a, b)` `sqrt` | Numbers | `= round({Height}, 2)` |
| `if(c, a, b)` `and` `or` `not` `contains(t, s)` | a when c is true, else b; only the branch taken can fail | `= if({Height} > 3, "High", "Low")` |

A formula that gives nothing, or fails, writes nothing; Preview says why.

#### Import and export

- `Export…` writes CSV or JSON keyed by Id.
- `Import…` reads CSV or JSON and updates objects matched by Id. Compressed IFC GlobalIds (22 characters) are accepted too.
- A JSON file downloaded from Model.html (`Attributes`) applies the class change: the `Rhino.Layer` value moves the object to that layer under the same Project::Site::Building::Storey. A key removed in Model.html is cleared on the object.

The table reflects the model at the last Sync. Run Sync again after changing the model in Rhino. The table empties when you open another file in the same Rhino window. Press Set before that: edits that were not Set are lost.
