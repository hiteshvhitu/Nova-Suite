# Nova Suite

**Nova Suite** is a CAD-based desktop software project aimed at combining **3D model design**, **overhang detection**, and **3D printing slicing** into a single lightweight application.

## Project Objective

The ultimate goal of Nova Suite is to work as an integrated:
1. **3D Model Designer** — Build, inspect, and edit 3D CAD models using a solid geometry kernel.
2. **Overhang Detector** — Analyze 3D models to identify unsupported overhang areas prior to printing.
3. **3D Printing Slicer** — Slice 3D models into layers for 3D printing workflows.

## Technology Stack

- **User Interface:** `PySide6` (Qt for Python)
- **Geometry Kernel:** `cadquery-ocp` (pip-installable OpenCASCADE bindings, chosen as a pip-compatible alternative to `pythonocc`)
- **Numerical Computing:** `numpy`

## Current Project Files

- `requirements.txt` — Minimal pip dependency list (`PySide6`, `cadquery-ocp`, `numpy`). Dependencies are not installed yet.
- `README.md` — Project overview and specification.

## Next Steps (When Ready)

1. Install a compatible Python version (e.g., Python 3.9–3.12) and create a virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
3. Initialize version control once Git is installed:
   ```powershell
   git init
   ```
