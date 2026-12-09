# Changelog — SheetDiff: XLSX Editor & Diff

## [1.0.3] - 2026-12-10
- Updated Marketplace title to **SheetDiff: XLSX Editor & Diff**.
- Synced 14-day free trial messaging across UI and documentation.

## [1.0.2] - 2026-12-09
- Zero-warning compatibility across IntelliJ Platform 2024.3 – 2026.1+ (`ActionUtil.performAction` with 2024.3 fallback).

## [0.1.0] - 2026-12-09
### Added
- JetBrains-native `.xlsx`, `.xlsm`, and `.xls` viewer with bottom sheet tabs, zebra striping, type-aware rendering, auto-fit columns, live search/filter (`Ctrl+F`) with match highlighting, and live selection aggregates (`Sum` / `Avg` / `Min` / `Max`).
- Lossless in-place editing: inline editing + editable `fx` formula bar, Insert/Duplicate/Delete rows & columns (with POI native `shiftColumns` formula adjustment), TSV Cut/Copy/Paste, Fill Down (`Ctrl+D`), Fill Right (`Ctrl+R`), Clear Range (`Delete`), bounded Undo/Redo with batch operations, and atomic `fsync`-verified saves.
- Structural Git & File Diff viewer (`FrameDiffTool`) with LCS alignment, dynamic Key-Column matching (`Key: A (SKU)`), renamed header & renamed sheet detection, formula-only diffing, Next/Previous change navigation, and 1-click **Copy PR Diff Report (Markdown)**.
- Developer exporters: 1-click Copy as Markdown Table, JSON Array, or RFC-4180 CSV (with formula-injection neutralization).
- Security & robustness hardening: XXE & ZIP-bomb inspection across all XML entries, SHA-256 external modification conflict guard, Excel (`~$`) and LibreOffice (`.~lock.`) lock-file detection, Save-All & unsaved-close hooks, fast streaming mode for 1M+ cells, and zero `.csv` file-type interference.
