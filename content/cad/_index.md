---
title: CommaCad
layout: hextra-home
---

{{< brand-logo name="comma" height="4rem" >}}

<div class="hx:mb-12">
{{< hextra/hero-subtitle >}}
  Layer tools, dimensions, curves, drafting, and views for AutoCAD 2025, 2026, and 2027.
{{< /hextra/hero-subtitle >}}
</div>

<div class="hx:mb-6 hx:flex hx:flex-wrap hx:gap-3">
{{< hextra/hero-button text="Download installer (26.1.1)" link="https://github.com/Comma3D/comma-docs/releases/download/CommaCad-v26.1.1/CommaCad_Setup_v26.1.1.exe" >}}
{{< hextra/hero-button text="Release notes" link="https://github.com/Comma3D/comma-docs/releases?q=CommaCad&expanded=true" >}}
{{< hextra/hero-button text="Report an issue" link="https://github.com/Comma3D/comma-docs/issues" >}}
</div>

## Install

1. Close AutoCAD.
2. Run `CommaCad_Setup_v26.1.1.exe`.
3. Start AutoCAD 2025, 2026, or 2027. CommaCad loads by itself.
4. Type **UCOMMA** to open the tools palette, and **COMMAREGISTER** to activate your licence.

## Commands

| Command | What it does |
| --- | --- |
| **UCOMMA** | Tools palette: layers, annotation, transform, draft, and view. **UQLAYER** opens the same palette. |
| **COMMAREGISTER** | Licence Manager: activate a Trial or Pro key, or remove the key in use. |
| **UORIENT**, **UROTATE**, **UDUPLICATE** | Orient and rotate by reference points, copy in place. |
| **UCUTDIMEXT**, **UCUTDIMLINE**, **UDIMALIGN**, **UDIMSPACE**, **UDIMNUDGE** | Trim, align, space, and nudge dimensions. |
| **UJOIN**, **USPLITBY**, **USPLITAT** | Join curves, split by cutting objects or at points. |
| **UWELDSECTION**, **UJUSTIFYMC** | Weld section symbol; set text to Middle Center. |
| **UVPORTS**, **UV1** to **UV4** | Model viewport layouts. |
| **ULEVEL**, **ULEVELREFRESH**, **UANNOTATESETUP** | Elevation marks and their settings. |
| **USELSIMILAR** | Select similar objects, with a live panel. |
| **UHATCHSYNC** | Match hatch pattern and origin. |
| **UPASTEBLOCK**, **URENAMELAYER** | Paste as block; rename layers. |
| **UINVERTLAYEROFF**, **UOFFLAYEROBJECT**, **UHIDELAYEROBJECT**, **UISOLATELAYEROBJECT** | Layer visibility. |

Some tools need a Trial or Pro licence. If something breaks, please [open an issue](https://github.com/Comma3D/comma-docs/issues) and leave licence keys out of it.
