---
title: uIfcInstall
weight: 5
aliases:
  - /help/uifcinstall/
---

| Menu | Command |
| --- | --- |
| `commaMenu` → **IFC** | `uIfcInstall` |

Installs the Python packages that the IFC commands need into the Python that Rhino uses. A dialog shows which packages are present and installs them with one click.

CommaRh installs only the versions it was tested with. Each downloaded file is checked against a fingerprint (sha256) shipped inside CommaRh. A file that does not match is not installed, so a changed or newer release on PyPI cannot reach your machine.

#### Steps

1. Run `uIfcInstall`. The modal dialog `Install IFC Dependencies` opens.
2. Read the status list: `ifcopenshell`, `numpy`, `orjson` (optional, makes JSON handling 5 to 10 times faster) and `ifctester` (optional, only for `uIfcCheck`) with their versions and a check or cross.
3. Click `Install` (or `Reinstall`). The output text area shows the Python found, the source (PyPI or an offline folder) and the pip output.
4. Wait until the status list updates. If `ifctester` fails, only `uIfcCheck` is affected.
5. Click `Close` and restart Rhino.

#### Options

| Option | Values | What it does |
| --- | --- | --- |
| Install / Reinstall | Button | Installs the tested versions. `Reinstall` installs them again over the present ones. |
| Close | Button | Closes the dialog. |

ifcopenshell and numpy are required; orjson and ifctester are optional.

#### Offline install

On a machine without internet access, or behind a proxy that blocks PyPI, ask for the CommaRh IFC package folder and copy it to `%LOCALAPPDATA%\Comma\RH\IfcDeps\py39` (Rhino 8) or `py313` (Rhino 9). `uIfcInstall` then installs from that folder, with the same fingerprint check.

#### Version warning

`uIfcImport` and `uIfcExport` print one line when the installed packages differ from the tested versions, for example after a manual `pip install`. Run `uIfcInstall` to go back to the tested set.
