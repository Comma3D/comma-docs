---
title: uMacro
weight: 1
aliases:
  - /help/umacro/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **Drafting** | `uMacro` |

Edits many equal parts at once. You change one of them with any Rhino command, and `uMacro` puts the result on every equal copy, also on copies that are moved or turned.

#### Steps

1. Run `uMacro` and select one sample. Select several objects when they repeat together.
2. The window lists the equal copies among the visible, unlocked objects.
3. Edit the sample with any Rhino command: cut holes, trim, add or delete objects. The result is drawn at every copy.
4. Untick what should not be copied, or the copies that should stay as they are.
5. Click **Apply**. One Undo takes it all back.

#### Window

| Part | What it does |
| --- | --- |
| Copy this | The objects of the sample after your edit. |
| To these | The copies. Select a row to see that copy in orange. |
| Turn | A part that fits in more than one way, such as a square plate, is turned to the next way. |
| Apply | Puts the result on all ticked copies. |

#### Good to know

- Copies keep their name, user text and groups.
- A copy that you changed or deleted after the start is skipped, and the command line says so.
- Mirrored and scaled parts are not copies.
- Text, dimensions, lights and clipping planes cannot be a sample.
- Scripts and command macros are in **uQuickToolsConfig**.
