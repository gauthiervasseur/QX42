# QX42

Drag-and-drop business intelligence for a single CSV file, dressed in the INFINITI look
from `../styles/infiniti.css`. Named after Douglas Adams' 42: the answer to all known questions.

**To use it, open `QX42.html`.** It is one self-contained file (about 5 MB) with Plotly, the demo
data, the INFINITI marks and the app code inlined. Double-click it on Windows or Mac and it opens
in Chrome, Edge, Firefox or Safari. Nothing to install, no internet needed, and data never leaves
the computer. To share it, send that one file.

QX42 is the Crossfoot engine (`AFP-Workshop/3. Transform_Interrogate/Crossfoot/app`) with a new
skin, new defaults and a new demo. The 12 chart types, pivot engine, filters, sheets, theme CSS,
save/open and PNG/SVG/CSV export are unchanged. Calculated measures and the file size guard come
from its sibling DWA42 (`DWA1/applications/DWA42`, the same engine in the DataWise Academy look).

## What changed from Crossfoot

| Crossfoot (AFP)                                     | QX42 (INFINITI)                                                        |
|-----------------------------------------------------|------------------------------------------------------------------------|
| App folder: index.html + css/ js/ vendor/ assets/   | One file, `QX42.html`                                                 |
| AFP navy bar, palette rule, orange CTA, Libre Franklin | Navy #020B24 bar with the INFINITI logo and a taupe rule, warm grey ground, crisp corners, tracked capitals, square bullets; Infiniti Brand when installed, else Helvetica Neue / Arial |
| AFP / AFP Night chart themes                        | INFINITI / INFINITI Night, both palettes checked with the dataviz validator (lightness band, chroma, CVD separation, contrast) |
| Meridian debt book (month-end stocks, k EUR)        | Fictional INFINITI dealer sales (flows, $): 23 dealers, 17 US markets, Q50 to QX80, Nov 2023 to Oct 2026 |
| Rates and % start as Average                        | Also prices, shares, scores, days, "per unit" and averages            |
| Theme variables `--crossfoot-*`                     | `--qx42-*` (old `--crossfoot-*` theme files still load; so do .crossfoot.json saves) |
| No formulas                                         | Calculated measures: ratios, margins, differences, shares of total     |

## Calculated measures (OLAP formulas)

Click **f(x) New calculation** (under the measures, or next to the Values shelf).

- **Guided**: pick a template (Ratio, Rate %, Difference, Product, Share of total, Per record),
  then the aggregate and field for A and B and the operator (÷ × + − %). A sentence spells out
  what will be computed.
- **Formula**: type freely, with buttons for operators, aggregates and functions, and field chips
  that insert `SUM([Field])`. Errors are explained and the culprit is highlighted.
- A live preview shows the result in total and per member of a dimension. Format as Number,
  Percent, Currency $ or Currency €, with 0 to 2 decimals.

Grammar: `SUM AVG MEDIAN MIN MAX COUNT COUNTD` over one `[Field]` (or `COUNT(*)`), the operators
`+ - * / ^ ( )`, and `TOTAL(x)` (x over every row in view, for shares of total), `ROUND(x, n)`,
`ABS(x)` and `SQRT(x)`. `[Another calculation]` reuses a calculation by name.

Every field sits inside an aggregate, so a formula is evaluated per group from that group's
aggregates: each pivot cell, bar, subtotal and grand total. A gross margin is total gross profit
over total revenue, never an average of monthly margins; a close rate is total units over total
leads, so a 2-lead month no longer weighs as much as a 200-lead month. Division by zero gives an
empty cell.

Calculations are saved with the layout (autosave per file, and `.qx42.json` workbooks).
Renaming one updates the pills and the formulas that use it. The demo ships with five:
Gross Margin %, Lead Close Rate % (`SUM([Units Sold]) / SUM([Leads])`), Avg Transaction Price,
Incentive per Unit Sold and Share of Units.

Engine: `src/js/calc.js` parses and compiles the formula into aggregate slots. A calculated field
has type `calc`; its measure spec brings its own accumulator (`makeAcc`) and computes its
`TOTAL()` slots once per view (`prepare`), which `groupBy` and the pivot call.

## Groups (manual value grouping)

Click **GRP New group** (under the calculations), or right-click a dimension and choose
**Group values…**. Pick the dimension to group, tick values (search, then Enter ticks what the
search found), click **Group** and name the group. **+ Add ticked** moves values into an existing
group; a chip's × takes a value out. The values left in no group go to **Other** (renamable), or
keep their own value.

The result is a new text dimension, listed under **Groups** with a GRP tag: drag it to Columns,
Rows, Color or Filters like any column, in the pivot, the charts and the CSV export. Right-click
it to edit, duplicate or delete it. A new group goes straight to Rows. Groups are saved with the
layout (autosave per file, and `.qx42.json` workbooks); renaming one updates its pills and
filters, deleting one removes them. Text and numeric dimensions can be grouped; dates cannot (use
their Year, Quarter or Month level instead).

Engine: `syncGroups()` in `src/js/app.js` materializes each grouping as a field of type `string`
with a `group` property holding its definition (`{ name, source, groups: [{ name, values }],
other }`). It is rebuilt from the source column whenever a grouping changes or a file loads, and
is left out of the file's identity, the field count and the saved column list.

## Pick marks: keep only, filter out, drill

Click a pivot cell or header, a bar, a point, a donut slice, a heatmap cell or a treemap tile to
select it; **Ctrl**/**⌘**+click adds or removes marks. Right-click opens the menu on the
selection (right-click on an unselected mark selects it alone first; **Ctrl**+right-click, or
Ctrl+click on a Mac, adds it to the selection and opens the menu). Esc clears the selection.

- **Keep only** / **Filter out**: marks on one text or numeric dimension update that field's
  ordinary checkbox filter. Marks that combine dimensions (a pivot cell is row × column, a stacked
  bar is category × color) or a date level (2024, 2024 Q3) make an exact **SEL** filter card
  listing the picked combinations: remove one line with its ×, or switch Keep only / Filter out.
- **Drill down to…**: keeps only the selection and adds the chosen dimension right after the
  deepest dimension the selection uses (rows first, else columns), or shows a finer date level
  (Year → Quarter → Month → Day).
- **Drill up**: undoes the last drill down (its dimension or date level, and its filter). With
  nothing to undo, it removes the innermost dimension, or shows a coarser date level.

These filters apply to the current sheet only, like any new filter (see Filters below). Box, histogram,
KPI and raw scatter points (one dot per row) are not selectable.

## Filters: this sheet or all sheets

A new filter (dropped on Filters, added from a field's menu, or made by Keep only, Filter out or
Drill down) applies to the **current sheet only**. Its **This sheet** button switches it to **All
sheets** (and back, onto the sheet you are on). The Filters tab and shelf show the filters that
apply to the sheet in view; filters set to all sheets are marked ALL on the shelf. **Duplicate**
copies a sheet's own filters to the new sheet; deleting a sheet deletes its own filters; **Clear**
removes the filters in view. Workbooks saved before this change keep their filters on all sheets.

## File size

CSV files up to about 400 MB (around 2 million rows) load; a browser tab holds about 4 GB and a
parsed CSV takes roughly ten times its size on disk. Bigger files are refused at once with a
message naming the file size and suggesting a filter, an aggregate or a split.

## Demo data

`src/samples/infiniti-dealer-sales.csv` (also on the Demo button). One row is one dealer, one
model and one month. Every dealer and figure is made up. Stories to find: the QX80 lift after
its August 2024 redesign, the Q50 run-out in 2025, Atlanta's weak QX80 lead flow (good close
rate, few leads), higher Southeast incentives, and March and December peaks. The **Calculations**
preset (`#demo&preset=calc`) shows the demo calculations by region and model. Fiscal years run
April to March (FY2025 = Apr 2025 to Mar 2026).

## Folder layout

```
QX42/
├── QX42.html            the app: the only file users need
├── themes/              example theme CSS files (infiniti, infiniti-night, corporate, arcade)
├── website/             download page (index.html, css/, assets/ with screenshots and icon)
├── src/                 sources: index.html, css/qx42.css, js/ (calc.js: formulas), vendor/plotly.min.js, samples/
└── tools/
    ├── build.py         regenerates demo data and themes, then inlines src/ into QX42.html
    ├── pages.py         build.py, then assembles the download site in _site/
    └── make_demo_data.py
```

## Build

```sh
python3 tools/build.py            # demo data + themes + QX42.html
python3 tools/build.py --no-data  # rebuild QX42.html only
```

Edit files in `src/`, then rebuild. `src/index.html` also runs on its own for development.

## Compatibility

Crossfoot and DWA42 files keep working: `.crossfoot.json` and `.dwa42.json` workbooks open, and
theme files with `--crossfoot-*` or `--dwa42-*` variables load (they are read as `--qx42-*`).

## Download page (GitHub Pages)

`website/` is the INFINITI-style page where colleagues download the app, the example CSV, or a
starter kit (zip with the app, the CSV, themes and a read-me). `.github/workflows/pages.yml`
runs `tools/pages.py` on every push to `main` and publishes it to
**https://gauthiervasseur.github.io/QX42/**. One-time setup: repo Settings › Pages › Build and
deployment › Source: **GitHub Actions**.

Preview locally:

```sh
python3 tools/pages.py && python3 -m http.server 8642 -d _site   # http://127.0.0.1:8642
```

Share the page link rather than the file: mail filters often block HTML attachments.
The repository and the page are public; the example data is fictional.

## Deep links

`QX42.html#demo&preset=table|bar|line|scatter|treemap|kpi|calc&theme=infiniti|infiniti-night|corporate|arcade&dark|light&mute`

## Pivot column widths

Drag the right edge of any pivot header to resize that column; double-click the edge to fit it to
its content again. Widths are kept per sheet (saved with the layout and the autosave), and text
that no longer fits ends with an ellipsis (hover for the full label). Code: `applyPivotWidths` and
`bindPivotResize` in `src/js/app.js`, the `<colgroup>` and `.col-resizer` grips in `src/js/pivot.js`.
