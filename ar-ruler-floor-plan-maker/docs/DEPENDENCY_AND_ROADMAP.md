# Dependency and Roadmap: AR Ruler & Floor Plan Maker

## 1. Technical & Play Policy Dependencies
- **Core Stack:** `com.google.ar:core` (ARCore SDK) + SceneView / OpenGL ES or Filament overlay for 3D anchors, Jetpack Compose Custom `Canvas` for interactive 2D editable floor plans, `Room` for multi-room project storage, Android `PdfDocument` for scaled architectural PDF exports.
- **Device & Policy Caveats:**
  - `CAMERA` runtime permission + `<uses-feature android:name="android.hardware.camera.ar" android:required="false" />` (keep `required="false"` so non-ARCore devices can still install and use the Manual 2D Floor Plan Sketcher, avoiding Play Store device-catalog exclusion).
  - Verify 16KB native page alignment for ARCore / Filament native `.so` dependencies before Play release.

## 2. Phased Roadmap
1. **Phase 1 (MVP — 5–6 Weeks):** ARCore surface detector + calibration guidance, point-to-point distance & ceiling height, auto-generated **Editable 2D Room Polygon Canvas** (tap wall to fix exact length), room area/wall-area math, PNG/PDF export.
2. **Phase 2 (Pro & Multi-Room):** Multi-room snap stitching, doors/windows/furniture symbols, branded contractor PDF quotes, One-Time & Pro Billing.
3. **Phase 3 (Hardware Pro Moat):** Bluetooth laser distance meter BLE integration (Bosch/Leica) for true millimeter pro workflows.
