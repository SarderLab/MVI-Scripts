# iptcr Pipeline

Computes **iptcr** for CD34-LCA slides stored on Athena, and draws the result on the slides.

| Notebook | What it does |
|---|---|
| `mvi_pipeline.ipynb` | The pipeline: download slide → segment → iptcr → save results / upload layers |
| `validate_iptcr.ipynb` | Checks whether the iptcr is trustworthy (vs. existing scores and Banff ptc / AMR / DSA) |

Run `mvi_pipeline.ipynb` first; `validate_iptcr.ipynb` reads its results.

---

## What `mvi_pipeline.ipynb` does, per slide

1. Downloads the slide from Athena to `WORK_DIR` (deleted again afterwards).
2. Reads it at **0.912 µm/px**, the resolution both models were trained at, whatever the scanner or file
   type (`.ndpi`, `.svs`); background is skipped.
3. **PTCs:** PTC U-Net (`best_model.h5`) on overlapping 224 px tiles; overlaps are blended, centre-weighted.
4. **Glomeruli and arteries:** TransUNet on its own 512 px tiles so whole glomeruli fit in one tile.
5. **Leukocytes (brown):** colour deconvolution with stain vectors measured on our slides, plus a hue check,
   so red CD34 walls are not mistaken for brown.
6. **PTCs not counted:** specks, PTCs inside glomeruli/arteries, PTCs embedded in brown aggregates,
   and (optional) PTCs outside an ROI layer such as "cortex".
7. **iptcr** = PTCs with ≥ 1 leukocyte inside or touching them ÷ PTCs counted.
   Also reported with the older "≥ 3 / 8 / 15 % of the PTC is brown" rules for comparison.

### Layers (same 5 as the approved data, with an `AI ` prefix)

| Layer | Contents |
|---|---|
| `AI glomerulus` | Glomeruli |
| `AI artery` | Arteries |
| `AI ptc` | Counted peritubular capillaries |
| `AI dab_inflamed` | Dense brown infiltrate regions (≥ 24,000 µm², as in the approved data) |
| `AI dab_normal` | All other brown (individual leukocytes) |

---

## `mvi_pipeline.ipynb`

### Step 1: Settings (top cell)

| Setting | What to put |
|---|---|
| `INSTANCE` | `"athena"` or `"devathena"` |
| `FOLDER_IDS` | The Athena folder ID(s); subfolders are included |
| `ITEM_ID` | One slide's item ID for a test. **Comment out the second `ITEM_ID` line to run the whole folder.** |
| `WORK_DIR` | A folder on `/blue` for downloads and results |
| `PTC_MODEL_PATH`, `GLOM_MODEL_PATH` | Paths to the two `.h5` models |
| `ACTION` | `"check"`, `"run"` or `"upload"` (see below) |
| `RERUN` | `True` = process slides again; `False` = skip slides already done |
| `UPLOAD_TO_ATHENA` | `True` = add the AI layers to the slide on Athena after each slide |
| `WRITE_METADATA` | `True` = also save `AI_iptcr` etc. in each slide's metadata on Athena |

Most other settings can stay as they are; the ones worth tuning are under **Tuning** below.

### Step 2: Run

1. Open the notebook in a **GPU** Jupyter session with the TensorFlow kernel.
2. Set the settings, then **Run → Run All Cells**.
3. Check the first log lines: `GPUs: [...]` (a GPU was found) and
   `analysis size ... at 0.912 um/px` (correct resolution).

A whole folder can take hours: keep the browser tab open, or ask about running it as a batch job.

### The three actions (`ACTION` setting)

| `ACTION` | Changes Athena? | What it does |
|---|---|---|
| `"check"` | No | Lists the slides and which already have iptcr (from this pipeline, Athena metadata, or `REFERENCE_CSV`) |
| `"run"` | Only if `UPLOAD_TO_ATHENA` / `WRITE_METADATA` are `True` | Runs the pipeline |
| `"upload"` | Yes: asks you to type `YES` | Uploads the layers of slides that already ran, without running the models again |

### Step 3: Results (in `WORK_DIR`)

| File | Contents |
|---|---|
| `iptcr_results.xlsx` | One row per slide: iptcr, PTCs counted / inflamed / excluded, glomeruli, arteries, leukocytes. Sheets for errors and the settings used |
| `iptcr_results.csv` | Same numbers as CSV (read by `validate_iptcr.ipynb`) |
| `tables/<slide>.xlsx` | One row per PTC: status, position (level-0 pixels), area, leukocyte pixels, % brown |
| `xml/<slide>.xml` | The 5 layers as Aperio XML (used by `upload`; can also be imported into HistomicsUI) |
| `qc/<slide>_overview.png`, `_crop1-4.png` | Pictures of the detections: PTC green, inflamed red, glomerulus blue, artery magenta, leukocyte yellow |

**Look at the QC images and the AI layers on Athena for the first slides before trusting the numbers.**

### Reading `iptcr_results`

| Column | Meaning |
|---|---|
| **`iptcr`** | **The score**: PTCs with ≥ 1 leukocyte ÷ PTCs counted (paper definition) |
| `n_ptc_counted`, `n_ptc_inflamed` | Bottom and top of that fraction |
| `iptcr_pct3`, `iptcr_pct8`, `iptcr_pct15` | Same score with the old rule "≥ 3 / 8 / 15 % of the PTC is brown", for comparison with older scores. Set `IPTCR_PERCENTS = []` to drop them |
| `n_ptc_detected` | All PTCs found = counted + the three `excl` columns |
| `n_ptc_excl_glom_artery`, `_dab_aggregate`, `_roi` | PTCs dropped, and why |
| `n_glomeruli`, `n_arteries`, `n_leukocytes`, `n_dab_aggregates` | Counts found |
| `tissue_mm2`, `mpp_analysis`, `downsample`, `minutes` | Tissue area, resolution used (~0.912), processing time |

---

## `validate_iptcr.ipynb`

### Step 1: Settings (top cell)

| Setting | What to put |
|---|---|
| `RESULTS_CSV` | `<WORK_DIR of mvi_pipeline>/iptcr_results.csv` |
| `OUTPUT_DIR` | Where to save the validation report |
| `CLINICAL_XLSX` | The MVI clinical Excel (Banff ptc, g, AMR, DSA) |
| `REFERENCE_CSV` | Older iptcr scores to compare with (e.g. `Scores.csv`), or `None` |

### Step 2: Run all cells

It needs **at least 5 slides** that also have clinical data (about **20+** for reliable conclusions), so run
`mvi_pipeline.ipynb` on the whole folder first.

### Step 3: Read the report

`validation_summary.txt` (also printed) and plots in `OUTPUT_DIR`:
- agreement with existing iptcr scores (Pearson / Spearman, error, Bland–Altman),
- correlation of iptcr with the pathologists' **Banff ptc** and **g**, AUC for **ptc ≥ 2** and **AMR**,
- iptcr by **DSA strength**,

for each iptcr rule, so you can see which rule matches the pathologists best.
**A working model shows iptcr rising with Banff ptc and DSA strength**, as in Delsante et al. 2019.
To show the plots in the notebook:
```python
from IPython.display import Image, display
display(Image(f"{OUTPUT_DIR}/iptcr_by_banff_ptc.png"))
```

---

## Tuning (compare with the approved layers on a few slides first)

| Problem seen on Athena / QC images | Setting to change |
|---|---|
| Glomeruli in pieces | `GLOM_READ_SIZE = 1024` |
| Too many / too few PTCs | Raise / lower `PTC_THRESHOLD` (default 0.5) |
| Red capillary walls marked as brown | Raise `DAB_THRESHOLD` (e.g. 0.35) |
| Faint brown cells missed | Lower `DAB_THRESHOLD` (e.g. 0.18) |
| `AI dab_inflamed` regions too small / too few | Lower `INFILTRATE_MIN_AREA_UM2` |
| Separate brown clusters joined | Lower `INFILTRATE_MERGE_PX` (e.g. 3) |
| Only cortex should count | `ROI_LAYER_NAME = "cortex"` (name of an Athena layer on each slide) |

After changing settings, re-run with `RERUN = True`; the old AI layers are replaced, not duplicated.

## Troubleshooting

| Message | Fix |
|---|---|
| `NameError: name '...' is not defined` | A cell wasn't run: **Run → Run All Cells** (or restart the kernel and run all) |
| `UnboundLocalError ... 'ptc'` | Part of `analyse()` is missing: replace that whole function with the one in this repo |
| `'polygon' is not one of ['polyline']` | Old version of the upload code: use this repo's notebook |
| `HTTP error 401` / `403` | Not logged in / no permission on that folder |
| `GPUs: none` | Restart Jupyter with a GPU |
| `No module named ...` | Install it (main README, step 2) and restart the kernel |
