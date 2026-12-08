# Changelog

All notable changes to OwnYourPDF are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.2] - 2026-12-07

### Added

- **Unified Desktop & cross-platform `oyp` CLI release:** Publishes the Authenticode-signed Windows 10/11 x64 Desktop installer, portable Windows x64 `.zip`, and standalone self-contained `oyp` CLI & stdio MCP server archives for Windows x64, Linux (`x64`, `arm64`), and macOS (`arm64`, `x64`) together under one release with a unified `SHA256SUMS.txt`.
- **Windows installer `PATH` integration for `oyp`:** The Windows installer bundles `cli\oyp.exe` (with vendored `oyp_pdfium.dll` and CLI docs), registers `App Paths\oyp.exe`, and adds `{app}\cli` to `PATH` by default (opt-out checkbox in setup; cleanly removed on uninstall).

### Changed

- **Unsaved-markups confirmation dialog:** Closing the window or opening another PDF with unsaved markups now prompts with a modal confirmation dialog (`Save`, `Discard`, `Cancel`; `Enter` saves, `Esc` or closing the dialog cancels; failed saves keep the dialog open with the error message).

### Fixed

- **Tinted-paper print-shrink detection:** `oyp verify --fills-page` now detects Chrome/Skia print shrink-to-fit on drawings with non-white or tinted full-page paper backgrounds rather than only pure white fills.
- **Packaged CLI docs & reliability polish:** `oyp help` references only files bundled with the installed distribution, plus minor packaging and reliability hardening.

## 1.0.0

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

[1.0.2]: https://github.com/travw/ownyourpdf-releases/releases/tag/v1.0.2
