# HERITWIN UC2 – Telemark Canal (Vrangfoss) pilot

Working repository for the UC2 pilot in HERITWIN (Horizon Europe, GA 101287315): NTNU with Telemarkskanalen, Telemark fylkeskommune, TBC and Hafenstrom.

**Private.** Contains internal project material. Never commit credentials, S3 keys, raw scan data or anything classified Confidential (e.g. Vrangfoss dam data, D13). Data stays on NTNU S3; this repo holds documents, exports, diagrams and code only.

## Layout
| Folder | What goes here |
|---|---|
| `site/` | Static web pages. `site/explorer/` = UC2 matrix explorer (Needs → Information & Data → Activities). Open `index.html` in a browser. |
| `data/matrix-exports/` | Dated JSON/CSV exports of the UC2 Needs and Action Matrix (master stays on the Norwegian Pilot SharePoint). |
| `docs/decisions/` | Proposals and decision records (D-numbers follow the matrix). |
| `docs/questionnaires/` | Answers to consortium questionnaires (e.g. T3.2). |
| `docs/meetings/` | Meeting notes and agendas. |
| `diagrams/` | draw.io sources and PNG/PDF exports (e.g. UC2 data silos). |
| `tools/` | Scripts: matrix export, explorer data build, later the object register, semantic model and data pipelines. |

## Conventions
- File names: `<topic>_<YYYY-MM-DD>.<ext>`; one export per matrix read.
- The matrix on SharePoint is the source of truth; exports here are snapshots.
- Items not yet in the matrix are marked "proposed".
- Sensitivity follows NTNU classes: Open, Internal, Confidential (never here), Strictly confidential (never here).

## Updating the explorer
1. Export the matrix to `data/matrix-exports/` (new dated file).
2. Run `tools/build_explorer_data.py` (to be generalised to read the export) and rebuild `site/explorer/index.html`.
