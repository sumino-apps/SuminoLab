# Documented Product Baseline: AR Ruler & Floor Plan Maker

## 1. Core Positioning
An honest **Hybrid AR + Editable 2D Floor Plan & Room Estimator**—combining fast ARCore corner capture with manual dimension correction, wall-area calculations, and clean client-ready PDF/image floor plans.

## 2. V1 Scope
1. **Honest Calibration & Guided AR Capture:** Surface lighting/texture check (`ARCore` tracking state feedback), floor-corner pinning, point-to-point distance, ceiling height, and quick object bounding box.
2. **Interactive 2D Floor Plan Canvas (Key Differentiator):** Automatically converts captured corners into an editable 2D plan—users can tap any wall to edit exact length, auto-square `90°` corners, add doors/windows, and name rooms.
3. **Instant Room Quantity Math:** Floor area, perimeter, total wall area minus doors/windows (for paint, wallpaper, tiles, baseboards).
4. **Export Engine:** Branded PDF floor plan summary, PNG/SVG scaled diagram, CSV room schedule.
5. **Graceful Non-ARCore Fallback:** Manual 2D room sketcher mode for Android devices that do not support ARCore (avoids losing budget/mid-range Android users completely).

## 3. V2 Pro Differentiation
- Bluetooth Laser Distance Meter support (Bosch/Leica BLE GATT profiles—mirroring *magicplan*'s top pro feature).
- Multi-room stitched apartment/house plans and DXF export.
