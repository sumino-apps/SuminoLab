# Sources & Limitations: 3D Print Cost & Spool Manager

## 1. Research Sources Consulted
- Google Play Store listings and maker reviews for **Spool: 3D Print Cost Calculator**, **PrintCost / PrintCalc / PrintMate**, and **Filament Manager**.
- Public slicer metadata conventions for Bambu Studio, OrcaSlicer, PrusaSlicer, and Cura (`.3mf` archive & `.gcode` summary headers/footers).

## 2. Evidence Boundaries
- Slicer metadata comments evolve across major slicer versions; maintain a fixture test suite of real sliced exports and provide clean manual override fields whenever a slicer omits time/grams.
