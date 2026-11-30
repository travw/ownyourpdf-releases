# Changelog

All notable changes to OwnYourPDF are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0]

### Added

- **Local-first Windows x64 PDF viewer:** Share-safe reads that never lock files on SMB/NAS drives, single and continuous scroll, thumbnail strip, `Ctrl+F` search, interactive password unlock, and native Windows printing at 100% actual size or fit.
- **CAD navigation & HiDPI rendering:** Right-drag / middle-drag pan from any tool with crisp HiDPI vector zoom backed by vendored stock PDFium.
- **Vector OSNAP measurement & calibration:** Endpoint, Intersection, Midpoint, and Perpendicular snapping with `<6pt` hatch filtering, Shift-ortho 45°/90° lock, two-click calibration, scale presets, and automatic per-detail CAD viewport scale detection.
- **Takeoff & estimating tools:** Length, Aligned Dimension, Polylength, Perimeter, Area with cutouts (even-odd PDF appearances and net area takeoff), and numbered Count pins.
- **Redlines & styling:** Revision clouds, callouts, text notes, arrows, polylines, polygons, rectangles, ellipses with translucent interior fills, multiply Highlight tool, per-tool defaults, undoable vertex reshaping, and CAD command-line aliases.
- **Markups List & exports:** Dockable Markups List with click-to-jump navigation, live takeoff totals, RFC 4180 CSV export, and native zero-dependency `.xlsx` workbook export.
- **In-app Rubber Stamps, Tool Chest & Sheet Overlay:** Vector rubber stamps with presets, dockable Tool Chest with JSON import/export, red/blue Sheet Overlay revision compare with alignment nudge, and in-app page utilities (rotate, reorder, delete, extract, insert, flatten).
- **Atomic incremental saves & safety:** Append-only incremental PDF saves preserving original bytes, CAD layers, and signature byte ranges; dual-engine read-back verification; and automatic untouched original backup on first overwrite.
- **Bundled `oyp.exe` CLI & MCP server:** Self-contained Windows x64 CLI and stdio JSON-RPC 2.0 MCP server under `cli\oyp.exe` with `oyp version --check` build-digest verification.
- **Offline trial & licensing:** 90-day offline trial and perpetual offline Ed25519 (`OYP1`) license keys (`$89` Solo Pro, `$249` 5-Seat Shop Pack), packaged as a signed per-user installer and portable `.zip` with `SHA256SUMS.txt`.

[1.0.0]: https://github.com/travw/ownyourpdf-releases/releases/tag/v1.0.0
