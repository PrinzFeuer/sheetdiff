# SheetDiff: XLSX Editor & Diff

[![JetBrains Marketplace](https://img.shields.io/jetbrains/plugin/v/37205?label=JetBrains%20Marketplace&color=22a06b)](https://plugins.jetbrains.com/plugin/37205)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/37205?label=Downloads)](https://plugins.jetbrains.com/plugin/37205)
[![Rating](https://img.shields.io/jetbrains/plugin/r/rating/37205?label=Rating)](https://plugins.jetbrains.com/plugin/37205)

**[Install from JetBrains Marketplace →](https://plugins.jetbrains.com/plugin/37205)**

**View, losslessly edit, and structurally Git-diff Excel workbooks (`.xlsx`, `.xlsm`, `.xls`) directly inside IntelliJ IDEA, PyCharm, WebStorm, Rider, DataGrip, PhpStorm, and GoLand.**

100% local · Zero telemetry · Never touches your `.csv` file associations.

![SheetDiff Structural Git Diff](./docs/screenshots/01_structural_git_diff_dark.png)

---

## Why SheetDiff?

Developers keep test fixtures, pricing sheets, translation tables, and config workbooks in Git — yet IDEs only show blind binary diffs or force context switches to external spreadsheet apps.

- **Structural Git & File Diff:** Compares `.xlsx` / `.xlsm` / `.xls` in Git Log, Local History, and *Compare Files* — distinguishing added/deleted rows from modified cells without shifting every row below.
- **Key-Column Matching:** Match re-sorted rows by `ID` / `SKU` column (auto-labeled with real header names like `Key: A (SKU)`) to isolate true value edits with zero noise.
- **Renamed Header, Renamed Sheet & Formula-Only Diffs:** Explicitly flags renamed column headers (`Price → Unit Price`), renamed sheets (`Q3 → Q4`), and formula-only changes (`=50+50 → =25*4`).
- **1-Click PR Diff Report (Markdown):** Copy a clean GitHub/GitLab-ready Markdown diff table straight into Pull Request reviews.
- **Lossless In-Place Editing:** Replays edits in-place onto the original workbook — preserving fonts, borders, number formats, column widths, comments, freeze panes, formulas, merged regions, and untouched sheets.
- **Safe & Fast by Default:**
  - Atomic `.tmp` writes with `fsync` + post-write workbook verification
  - External modification (SHA-256) conflict detection (`git checkout` / Excel edits)
  - Windows Excel (`~$`) & LibreOffice (`.~lock.`) lock-file detection
  - Leading-zero preservation (`01067` stays text, `12D` stays SKU)
  - Fast streaming read-only mode (1,000,000 cells read in < 0.5 s)
  - Built-in XXE & ZIP-bomb protection, CSV/Markdown/JSON injection neutralization

---

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Edit active cell | `F2` / Double-click |
| Filter rows | `Ctrl+F` (`Esc` to clear) |
| Copy / Cut / Paste (TSV) | `Ctrl+C` / `Ctrl+X` / `Ctrl+V` |
| Fill Down / Fill Right | `Ctrl+D` / `Ctrl+R` |
| Clear selected cells | `Delete` / `Backspace` |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Shift+Z` or `Ctrl+Y` |
| Save atomically | `Ctrl+S` |
| Compare two workbooks | Select 2 `.xlsx` files → Right-click → **Compare Files** (`Ctrl+D`) |

---

## Developer Utilities

- **Live Selection Aggregates:** Instant `Count`, `Sum`, `Avg`, `Min`, `Max` in the status bar.
- **Copy As:** 1-click export of any selection or sheet to **Markdown Table**, **JSON**, or **RFC-4180 CSV**.
- **Context Menu:** Insert Row Above/Below, Duplicate Row, Multi-Row/-Column Delete, Filter by This Cell Value, Auto-Fit Columns.

---

## Free vs. Pro (14-Day Free Trial Included)

| Feature | Free (Forever, No Popups) | Pro |
|---|---|---|
| Fast Multi-Sheet Viewer (`.xlsx`, `.xlsm`, `.xls`) | Yes | Yes |
| Streaming Mode for Large Files (1M+ cells) | Yes | Yes |
| Live Search/Filter, Match Highlighting & Formula Bar | Yes | Yes |
| Live Selection Stats (`Sum` / `Avg` / `Min` / `Max`) | Yes | Yes |
| Copy as TSV / CSV / Markdown / JSON | Yes | Yes |
| Lossless In-Place Editing & Row/Column Operations | — | Yes |
| Structural Git Diff, Key-Column Match & PR Markdown Export | Preview | Full |

---

## Support & Links

- **JetBrains Marketplace:** [SheetDiff: XLSX Editor & Diff](https://plugins.jetbrains.com/plugin/37205)
- **Website:** [https://prinzfeuer.github.io/sheetdiff/](https://prinzfeuer.github.io/sheetdiff/)
- **Report a Bug:** [Open a Bug Report](https://github.com/PrinzFeuer/sheetdiff/issues/new?template=bug_report.md)
- **Feature Request:** [Request a Feature](https://github.com/PrinzFeuer/sheetdiff/issues/new?template=feature_request.md)
- **Privacy Policy:** [PRIVACY.md](./PRIVACY.md)
- **License Agreement (EULA):** [EULA.md](./EULA.md)
- **Changelog:** [CHANGELOG.md](./CHANGELOG.md)

---

### More JetBrains Plugins by PrinzFeuer
- **[ParquetDiff: Avro Viewer & SQL](https://plugins.jetbrains.com/plugin/37217)** — Unlimited `.parquet`/`.avro` viewer, DuckDB SQL console & Schema/Row Git diff
- **[SQLiteDiff: DB Viewer & Editor](https://plugins.jetbrains.com/plugin/37218)** — Zero-config SQLite 3 browser, WAL-safe transactional editor & Schema/Row Git diff
- **[LogStream: Log & JSONL Viewer](https://plugins.jetbrains.com/plugin/37219)** — Multi-GB `.log`/`.jsonl`/`.ndjson` explorer, Live Tail, Error Grouping & Structural Log Diff
