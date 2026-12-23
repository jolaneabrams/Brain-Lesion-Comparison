# Brain_comparison

Measures FLAIR white matter lesions in two MRI sessions (2023 and 2026) and compares them. It uses FreeSurfer's longitudinal pipeline, so both years are measured the same way, without hand painting.

The analysis is one notebook: [compare_2023_2026.ipynb](compare_2023_2026.ipynb).

## Requirements

- **FreeSurfer 8.2.0** in `/Applications/freesurfer/8.2.0`, with its `license.txt`. `~/.zshrc` loads it in every terminal; the notebook loads it itself.
- **dcm2niix** (installed with Homebrew), to convert the 2023 DICOM scans.
- **Python** with `nibabel`, `numpy`, `scipy`, `pandas` and Jupyter. The `neuro` environment in `~/venvs/neuro` has them.

## Inputs

Set in step 1 and step 2 of the notebook:

| Year | Scans | Where |
|---|---|---|
| 2023 | T1 (`T1w_MPR`), FLAIR (`Sagittal_3D_FLAIR`) | DICOM folders in `../My_brain_2023` |
| 2026 | T1 (`SAG_3D_T1_MP-RAGE_wo`), FLAIR (`SAG_3D_T2_FLAIR_CUBE`) | NIfTI files in `../My_brain_2026/DICOM/...` |

Optional, for step 12: hand-painted lesion masks, listed in `PAINTED` by year. Each must be painted on that year's FLAIR.

## Running it

Open the notebook and run all cells from the top. Every slow step skips itself when its output already exists, so after an interruption you can run everything again.

- The first full run took 4.7 hours on an M3 Pro (12 threads). After that, a rerun takes about a minute.
- Keep the Mac plugged in, awake and with the lid open during the first run. Turning off just the display is fine.
- Don't run the notebook twice at the same time. Both runs would write to the same FreeSurfer folders.
- Progress and errors are logged in `results/logs/`.

## Workflow

| Step | What happens | Time (first run) |
|---|---|---|
| 1 | **Setup:** scan paths, folders, helper functions | seconds |
| 2 | **Convert the 2023 DICOM scans to NIfTI.** The 2026 scans were already NIfTI. | under a minute |
| 3 | **`recon-all` on each year's T1 scan.** Three stages: clean up the scan (including a rough Talairach alignment and skull removal); label tissues and deep structures (caudate, thalamus, ventricles and so on) and build the white matter surface; build the cortex surface and name the cortical areas. | about 1 hour per year |
| 4 | **Make the template** by averaging both years' results (`recon-all -base`) | about 1 hour |
| 5 | **Redo each year's `recon-all`,** starting from the template instead of from scratch (`recon-all -long`). Both years now share one grid. | about 40 minutes per year |
| 6 | **Extend the white matter area labels deeper,** to 15 mm below the cortex instead of 5 mm | a few minutes |
| 7 | **Put both years' T1 and FLAIR scans on the template grid** | a few minutes |
| 8 | **Find the lesions** in both years together with SAMSEG, using the T1 and FLAIR scans (`run_samseg_long`) | about 20 minutes |
| 9 | **Table of lesion sites:** volumes in each year, the change, and the areas each covers | seconds |
| 10 | **Automatically pick the largest left frontal site** and save its masks to view | seconds |
| 11 | **Check the whole lesion was captured:** every structure it covers, edge sensitivity, brightness-only volume, with and without the part behind the ventricle | seconds |
| 12 | **Compare hand-painted masks with SAMSEG's lesion** | under a minute |
| 13 | **3D models of the lesion:** lesion and ventricle surfaces for each year, pictures from the side, top and front, and STL files | about a minute |

## Points that are easy to get wrong

- **Talairach:** the scans are never moved into Talairach space. FreeSurfer works out a rough alignment to it as a starting point, then works in the brain's own space. All volumes are actual volumes, in mm³.
- **What `recon-all` produces:** besides tissues and deep structures, it builds the cortical surfaces and names the cortical areas, such as rostral middle frontal or insula. Those names are what tell you which areas a lesion lies under.
- **The deeper labels in step 6:** deep structures were already labelled in step 3. Step 6 gives a name to deeper *white matter*. FreeSurfer normally names white matter after the cortical area above it only within 5 mm of the cortex, and calls anything deeper "unsegmented white matter". Step 6 extends that to 15 mm, so lesions near the ventricles get an area name.
- **What counts as one lesion:** voxels that touch in 3D, in either year, or that are less than 2 mm apart. A piece that looks separate in some slices can join the main lesion in others.
- **SAMSEG's lesion rule:** a voxel counts as lesion when its lesion probability is at least 0.3, and only if it's brighter on the FLAIR than average cortex. Faint edges can fall outside it; step 11 measures them.

## Results

From the run on 22 December 2026, with the default settings. These numbers don't update by themselves; after a rerun with new data or settings, update them from the notebook output (`results/logs/`).

### The left frontal lesion (site 8)

| | 2023 | 2026 | Change |
|---|---|---|---|
| **SAMSEG volume** | **6,292 mm³** | **6,400 mm³** | **+108 mm³ (+1.7%)** |
| Without the part behind the middle of the left ventricle | 6,176 mm³ | 6,216 mm³ | +40 mm³ (+0.6%) |
| Part behind the middle of the left ventricle | 116 mm³ | 184 mm³ | +68 mm³ |
| At lesion probability ≥ 0.1 / 0.5 / 0.7 | 6,803 / 5,985 / 5,661 | 6,883 / 6,111 / 5,777 | +1.2% to +2.1% |
| Probability-weighted | 5,955 mm³ | 6,061 mm³ | +1.8% |
| Brightness only (lesion plus its faint rim) | 8,157 mm³ | 8,058 mm³ | −99 mm³ (−1.2%) |

**No meaningful change between 2023 and 2026.** Where the lesion's edge is drawn changes its volume by about ±10%. The difference between the years is under 2% by every measure, and goes in opposite directions for SAMSEG (+1.7%) and brightness only (−1.2%). The two sessions also used different scanners and resolutions, and the 2026 FLAIR was probably taken after contrast, so differences this small can come from the scans alone.

**Shape:** one solid lesion (6,291 mm³ in a single piece in 2023), elongated: about 70 mm front to back, 37 mm top to bottom, 24 mm side to side. It runs alongside the front half of the left lateral ventricle, with a thin extension to the ventricle's back end.

**Where it lies** (2023; 2026 is within 1 percentage point). It's in white matter under these areas, not in the cortex itself:

| White matter under | Share | Volume |
|---|---|---|
| Rostral middle frontal | 25% | 1,546 mm³ |
| Insula | 18% | 1,159 mm³ |
| Lateral orbitofrontal | 16% | 999 mm³ |
| Pars triangularis (inferior frontal) | 14% | 890 mm³ |
| Superior frontal | 10% | 645 mm³ |
| Caudal anterior cingulate | 6% | 373 mm³ |
| Posterior cingulate | 3% | 199 mm³ |
| Rostral anterior cingulate | 3% | 161 mm³ |
| Pars opercularis | 2% | 113 mm³ |
| Left caudate (edge) | 2% | 114 mm³ |
| Left lateral ventricle (edge) | 1% | 77 mm³ |

**Beyond SAMSEG's edge** (step 11, brightness only): a faint rim of about 1.8–2.0 mL, mostly white matter under the lateral orbitofrontal, insular and rostral middle frontal areas, plus about 180 mm³ in the left caudate each year. It's brighter than normal white matter, but not brighter than cortex, which SAMSEG requires.

### All lesions

| Site | Where (main area) | 2023 | 2026 | Status |
|---|---|---|---|---|
| 8 | Left frontal white matter (above) | 6,292 mm³ | 6,400 mm³ | both years |
| 6 | Corpus callosum, middle and back parts | 287 mm³ | 222 mm³ | both years |
| 4 | Right rostral anterior cingulate white matter | 168 mm³ | 137 mm³ | both years |
| 9 | Left pericalcarine white matter (occipital) | 124 mm³ | 112 mm³ | both years |
| 2 | Right supramarginal white matter | 41 mm³ | 36 mm³ | both years |
| 1 | Right precuneus white matter | 0 | 21 mm³ | 2026 only |
| 5 | Right posterior cingulate white matter | 0 | 15 mm³ | 2026 only |
| 3 | Right pericalcarine white matter | 72 mm³ | 0 | 2023 only |
| | **Total** | **6,984 mm³** | **6,944 mm³** | |

The small lesions that appear in only one year are all under 100 mm³, within measurement noise.

### Hand-painted 2023 mask (`me23.nii`) vs SAMSEG

| | Volume |
|---|---|
| Painted mask | 15,013 mm³ |
| SAMSEG site 8 | 6,292 mm³ |
| Both | 5,355 mm³ |
| Painted only | 9,727 mm³ |
| SAMSEG only | 937 mm³ |

- **Agreement (Dice): 0.50,** where 1 means identical. The painting covers 85% of SAMSEG's lesion, but only 36% of the painted voxels are in it.
- **The painted-only area is mostly a margin around the lesion:** half of it within 2.8 mm of SAMSEG's edge, 90% within 6 mm. It's about as bright as normal white matter (median 0.8 standard deviations above it; the lesion is 6.0 above).
- **The painting is in 18 pieces.** Besides the main piece (13,870 mm³), there's an 832 mm³ piece next to the front of the left ventricle with no SAMSEG lesion, and smaller specks, probably stray brush strokes.
- **SAMSEG-only voxels** are mainly lateral orbitofrontal white matter (44%) and the extension to the ventricle's back end (19%).

## Settings you can change

| Setting | Step | Default | What it controls |
|---|---|---|---|
| `MIN_VOLUME_MM3` | 9 | 5 | Hide lesion sites smaller than this |
| `MERGE_GAP_MM` | 9 | 2 | Pieces closer than this count as one site |
| `FRONTAL_AREAS` | 10 | 11 Desikan-Killiany frontal areas | Which areas count as "frontal" when picking the site |
| `SITE` | 10 | largest left frontal site | Set a number from the step 9 table to pick a site yourself |
| `CUTOFFS` | 11 | 0.1, 0.3, 0.5, 0.7 | Lesion probability cut-offs to compare |
| `BRIGHT_Z` | 11 | 2.0 | How much brighter than normal tissue (in standard deviations) counts as bright |
| `GROW_LIMIT_MM` | 11 | 15 | How far beyond SAMSEG's edge the brightness check may reach |
| `CORTEX_MARGIN_MM` | 11 | 1 | White matter rim next to the cortex that the brightness check stays out of |
| `PAINTED` | 12 | the 2023 painted mask | Painted masks to compare, by year |
| `SMOOTH_STEPS` | 13 | 5 | How much to smooth the 3D models (0 = blocky voxel edges) |
| `VIEWS` | 13 | side, top, front | Camera turns for each 3D picture |

## Outputs

Everything goes into `results/`:

| Path | What it is |
|---|---|
| `nifti_2023/` | 2023 scans converted to NIfTI |
| `subjects/` | FreeSurfer subjects: `me2023`, `me2026`, the template `me_base`, and `me2023.long.me_base`, `me2026.long.me_base` |
| `samseg_inputs/` | Both years' T1 and FLAIR on the template grid, and the FLAIR alignments |
| `samseg_long/` | SAMSEG results: `tp001` (2023), `tp002` (2026), `base` |
| `site<N>_<year>.nii.gz` | The chosen lesion site's mask for each year |
| `site<N>_<year>_bright_only.nii.gz` | Step 11's brightness-only region for each year |
| `painted_compare/` | Painted masks on the template grid, and the colour-coded comparison |
| `lesion3d/` | 3D models (`.surf` for Freeview, `.stl` for other 3D programs) and pictures; `lesion3d_site<N>_both_years.png` is the overview |
| `logs/` | Logs of every slow step and of full notebook runs |

## Viewing results in Freeview

Run these from this folder (`cd ~/Desktop/GitHub/Brain_comparison`). Replace `<N>` with the site number from step 10:

```bash
# Both years' FLAIR with the lesion masks
freeview -v results/samseg_inputs/FLAIR_2023.mgz results/site<N>_2023.nii.gz:colormap=heat:opacity=0.5 \
            results/samseg_inputs/FLAIR_2026.mgz results/site<N>_2026.nii.gz:colormap=heat:opacity=0.5

# 3D model, 2026: drag to rotate, scroll to zoom
freeview -f results/subjects/me2026.long.me_base/surf/lh.pial:color=lightgray:curvature_method=off:opacity=0.15 \
            results/lesion3d/ventricle_lh_2026.surf:color=dodgerblue:curvature_method=off \
            results/lesion3d/lesion_site<N>_2026.surf:color=red:curvature_method=off \
  -viewport 3d -layout 1 -hide-3d-slices

# Painted vs SAMSEG, 2023 (blue = both, white = painted only, red = SAMSEG only)
freeview -v results/samseg_inputs/FLAIR_2023.mgz results/painted_compare/painted_vs_samseg_2023.mgz:colormap=lut:opacity=0.6
```

## Data and privacy

- Scan files and result files are not in git. `.gitignore` excludes `results/` and every `.dcm`, `.nii`, `.nii.gz` and `.mgz` file. DICOM files usually contain personal details in their headers.
- The **Results** section and the 3D pictures in `images/` *are* in git. They're personal medical information, so keep the repository private if you ever push it to GitHub.
- This folder is on the Desktop, which syncs to iCloud ("Desktop & Documents Folders"), so `results/` is also stored in iCloud. A folder whose name ends in `.nosync` is skipped by iCloud.
- The measurements are not a diagnosis. Interpreting them is for a radiologist or doctor.

## 3D views of the left frontal lesion

Made by step 13 in the run on 22 December 2026. Red is the lesion (site 8), blue the left lateral ventricle, grey the see-through left hemisphere.

### Side view, 2023 and 2026

| 2023 | 2026 |
|---|---|
| ![2023 side view](images/lesion3d_site8_2023_side.png) | ![2026 side view](images/lesion3d_site8_2026_side.png) |

### All views

![Side, top and front views for 2023 and 2026](images/lesion3d_site8_both_years.png)

These pictures are copies. Step 13 writes new ones to `results/lesion3d/`, which git ignores, so after a rerun copy them here again:

```bash
cp results/lesion3d/lesion3d_site8_both_years.png results/lesion3d/lesion3d_site8_202[36]_side.png images/
```
