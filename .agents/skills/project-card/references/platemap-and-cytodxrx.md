# Platemap extraction and CytoDxRx readiness

Use when the user asks for the platemap, whether it follows a WayScience convention, or how to improve it. The platemap is already stored per plate; extract it, do not infer it.

## Extracting the platemap

- Per-well values live in each plate's `assaylayout/*.xml` as `<Layer><Name>..</Name>` blocks of `<Well><Row/><Col/><Value/></Well>`. Layers with no values (e.g. Compound, Concentration) are empty; real conditions are in layers like Cell Type and Cell Count.
- Parse every plate and compare dicts: plates acquired from one plan usually have an identical layout, so write ONE platemap file plus a note, not one per plate.
- Write columns: well (`A01` style, zero-padded), row, col, then the layer values. Emit LF line endings (the csv module defaults to CRLF).
- Print a letter grid of each layer (cell type index, density digit) and the counts of each condition x replicates before describing the layout; blank wells and unequal replicate counts show up there.
- Wells absent from the layout are not imaged or not plated; do not treat as controls.

## Placing the file

- Sample IDs in a platemap: do not assume they are identifying and withhold them. If unsure, ask once; if the user says the data are de-identified, put the real IDs in `metadata/<dataset>/platemap.csv` and keep the card itself free of IDs (point to the file).

- Write the CytoDxRx-ready form in the same place: add the condition column (`cell_type | density`) to `platemap.csv` and a `barcode_platemap.csv` (`plate_barcode`, `platemap_file`) whose plate names are copied from `PLATENAME` in each plate's `.kw.txt`, so one directory serves as both barcode file and platemap dir.

- Folder convention: WayScience profiling repos keep platemaps and barcode tables in a top-level `metadata/` (the sibling cardiac fibrosis screen repo does, with `original_platemaps/`, `updated_platemaps/`, `platemap_fig/` and the notebook that builds them). A top-level `data/` is used only for small derived tables; images and profiles stay on Isilon or Alpine. Numbered module folders (`0.download_data`, `1.…`) are added when processing starts. No repo uses a "data warehouse" folder, and a pipeline repo such as RxRx19a-reanalysis has no `metadata/` at all because its annotations are external, so check the closest sibling project (same collaboration) rather than the nearest-named one before advising on layout.

- Reproducibility: the cardiac sibling repo carries a notebook that regenerates its platemaps. Do the same with package code: a `build_platemap` function that reads every plate's `assaylayout`, asserts all plates share one layout and writes `platemap.csv` and `barcode_platemap.csv` (rebuild against the share and `diff` to prove the committed files reproduce), and a `plot_platemap` function that draws cell type and density panels (16 x 24 grid, empty wells grey) to `platemap.png` beside the CSV. Embed the PNG in the dataset section with a short list of the commands that make it.

- Test the plot code by checking the grid it draws (filled well count, a known well, a known empty well) and byte-comparing a regenerated PNG; there is no image viewer in-session, so say the figure was not eyeballed.

## Checking against CytoDxRx (WayScience/CytoDxRx)

- It reads a platemap CSV (well column + compound-identifier column; optional solvent and role columns, column names are parameters) and a barcode-to-platemap table (plate name -> platemap name). Plate names must match the profile `Metadata_Plate` exactly. Role of each well: compound / control / empty; wells with no compound and no solvent are empty.
- A cell-type x density design has no compound column: build one from the condition label (`cell_type | density`) or the platemap comes out all-empty.
- Test for real instead of guessing: `git clone --depth 1` the repo, `uv sync`, then use `Experiment.from_files(barcode_csv, platemap_dir, (16, 24), BarcodeColumns(...), PlatemapColumns(well=..., compound=...))`, `find_plate_layouts`, `count_compound_replicates`, `render_roles` from a scratch dir. Run with the repo's `.venv/bin/python` and `sys.path.insert(0, repo)` (the package is not released; its `inspect` grading is not implemented, so state conclusions about identifiability as reasoning from the layout, not tool output).
- Design questions that decide identifiability: same layout on every plate (replicates share position), whether cell type/density is a function of column/row block, whether vehicle/control wells exist in more than one column, whether the outer ring spans all conditions.
- Fixes: reformatting is cheap and can be done after acquisition; layout changes (randomize per plate, vary layout across plates, add vehicle wells in several columns) only apply to the next wave, so say plainly that acquired plates cannot be changed.
