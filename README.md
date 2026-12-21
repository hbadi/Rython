# Rython

The Python environment for Autodesk® Revit®.

Rython runs CPython inside Revit 2025, 2026 and 2027: a console, an editor,
Jupyter notebooks, and a Manager for your own apps and ribbon plugins.

This repository hosts the installers only: see [Releases](../../releases).

## Install

Windows 64-bit, Revit 2025, 2026 or 2027. Close Revit first.
Download one file from the latest release:

| File | For |
|---|---|
| `Rython.v.<version>.exe` | most users: installs for the current user, no administrator rights |
| `Rython.v.<version>.msi` | IT deployment (GPO, SCCM, Intune), per-user |
| `Rython.v.<version>.bundle.zip` | the Autodesk bundle, for a manual install |

Python is included: there is nothing else to install.

**Coming from RevitShell?** Rython is its new name. The installer replaces it, and your
settings, apps and libraries move to the Rython folders at the first start.

## Problems

Open an issue in this repository.

Rython is not affiliated with Autodesk. Autodesk and Revit are trademarks of Autodesk, Inc.
