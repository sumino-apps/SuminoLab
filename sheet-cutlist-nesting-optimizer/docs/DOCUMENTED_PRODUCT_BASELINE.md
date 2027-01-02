# Documented Product Baseline: 2D Sheet-Goods Cut-List Optimizer

## 1. V1 Core Scope (100% Offline, `$0` Server Cost)
1. **2D Guillotine & Max-Yield Sheet Solver:** Pure Kotlin nesting engine supporting blade kerf, sheet perimeter edge trim, per-part grain-direction lock (`allow/disallow 90° rotation`), and multi-stock-sheet sizes.
2. **1D Linear Cut Optimizer:** Separate fast solver for dimensional lumber, molding, rebar, PVC/copper pipes, and aluminum profiles.
3. **Workshop Remnant & Stock Library:** Save standard sheet sizes (`2440×1220 mm`, `8×4 ft`, `7×4 ft`) plus custom leftover offcut dimensions prioritized first in nesting.
4. **Edge-Banding & Sheet Cost Summary:** Auto-computes marked edges (`Top/Bottom/Left/Right`) total linear length, waste %, sheets consumed, and material cost.
5. **Interactive Diagram Viewer & Shop Cut-Sheet PDF:** Pinch-zoom numbered cut blueprints with manual part lock/flip, `CSV` import/export, and `PdfDocument` saw-operator printouts + Drive SAF backup.

## 2. Deliberately Excluded from V1
- Non-rectangular/curved DXF CAD nesting (keep V1 crisp on rectangular sheet panels + linear stock so guillotine math stays fast and reliable).
- Cloud multi-device accounts or remote solver queues.
