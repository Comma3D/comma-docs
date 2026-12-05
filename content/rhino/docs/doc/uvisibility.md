---
title: uVisibility
weight: 10
aliases:
  - /help/uvisibility/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Doc** | `uVisibility` |

Opens the Comma Visibility panel. It lists objects by layer and type so you can hide, isolate and show them quickly, and narrow the list with a search, a user text key and value, or a saved condition filter.

#### Steps

1. Select objects and run `uVisibility`, or run it with nothing selected and turn `Sync` on. `Sync` loads the `Visible`, `Selected` or `All` objects of the model and keeps the list live.
2. Group the rows with `Layer` and `Type`. A click turns a grouping on or off; a double-click keeps only that one.
3. Narrow the list:
   - Type in the search box. Every word must match the layer, the type or the key value; `*` and `?` are wildcards.
   - Pick a `Key` and a `Value` to keep the objects that carry that user text value. `(All)` keeps objects that have a value, `(None)` those that have none.
   - Pick a saved filter in `Filter`, or click `Edit…` to build one (see below).
4. Select rows and click `Hide`, `Isolate` or `Show all`. With no row selected, `Hide` and `Isolate` act on every row the list shows. `Select` selects the visible objects of the list; `Clear` shows everything and empties the panel.
5. Click a column header to sort the rows: ▲, then ▼, then back to the original order. Numbers sort as numbers and empty values come last.
6. With `Sync` off, click `Add` (or run [uVisibilityAdd](../../more/uvisibilityadd/)) to add more objects, and `Remove` to take rows out of the panel.

#### Filter

`Edit…` opens the filter dialog. Each row is one condition:

| Column | What it holds |
| --- | --- |
| ☑ | Untick to leave the row out. |
| `(` and `)` | Brackets. Conditions inside brackets are evaluated first. |
| Category | `Object`, `Layer`, `User text`, `Group` or `Block`. |
| Property | Object: `Type`, `Name`. Layer: `Name`, `Full path`, `Parent`. Group and Block: `Name`. User text: type or pick any key, such as `IfcType`. |
| Condition | `Equals`, `Not equals`, `Contains`, `Not contains`, `Starts with`, `Ends with`, `Is empty`, `Is not empty`, and `>`, `<`, `>=`, `<=` for numbers. |
| Value | The value to compare. Text is compared without case; `Equals` accepts `*` and `?`. Number conditions read the number a value starts with, so `200 mm` reads as 200. |
| And/Or | How the row joins the next one. Without brackets `And` comes before `Or`: `A And B Or C` means `(A And B) Or C`. |

Use `Add row`, `Delete row`, `Move up` and `Move down` to arrange the rows, and `New filter` to start again. The line under the rows says how many objects in the panel match, or which row is wrong (for example `Row 3: ( is not closed.`).

Type a name and click `Save` to keep the filter. Saved filters are shared by every file and appear in the panel's `Filter` list. `Delete` removes the saved filter with that name. `Apply` uses the filter in the panel; it shows as `(edited)` when it differs from every saved filter. The `✕` next to `Filter` clears it.

The filter narrows the objects first, then `Key` / `Value`, grouping and the search apply to what is left. `Hide` and `Isolate` act only on the objects in the list.

Example, as in a Tekla selection filter: `Object · Type · Equals · Brep` **And** `User text · IfcType · Equals · IfcBeam` **And** `Object · Name · Equals · SBKL` keeps only the SBKL beams.
