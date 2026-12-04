# Tian Shan flexural modeling

Code and prepared profile data accompanying *Glacial erosion outpaces tectonic surface uplift in the high mountain belts of Central Asia*.

## Scope

The notebooks reproduce finite-difference flexural inversions for 168 individual sections in eight section zones (A–H). The 21 scenarios comprise one reference model, six tests of decompaction and shortening parameters, and 14 tests of horizontal force and past-period effective elastic thickness (Te). The packaged inputs contain present-day surface elevations and layer thicknesses sampled from DEM and isopach rasters.

## Model overview

The model assumes low relief and an approximately horizontal Anjihaihe Formation base at the onset of deposition (32.7 Ma). Each reconstruction represents cumulative flexural equilibrium at the end of deposition of a stratigraphic unit, with basin fill reaching its reference surface. The model ages are 0, 2.58, 13.2, 17.5 and 23.3 Ma for the Quaternary, Dushanzi, Taxihe, Shawan and Anjihaihe units, respectively.

For each individual section, present-day Te is calibrated by least-squares fitting to the observed Anjihaihe Formation base, using observed mountain topography as the prescribed load. Topographic-load height is then fitted by least squares for each of the five model ages, including the present day, using an equivalent rectangular load and the corresponding mountain width and basin geometry. Heights are measured relative to the corresponding flexural datum. For the present day, the datum is the mean basin surface elevation within the fitting interval.

The elastic half-plate model uses a uniform 100 m finite-difference grid. Buried mountain load and sedimentary load are updated iteratively from the preceding deflection while exposed topography is held fixed. Sedimentary load is applied where the basin deflects downward. The converged solution represents static load–deflection equilibrium.

## Environment

Use Python 3.13.7 and the Conda packages specified in `environment.yml`. ArcGIS Pro, ArcPy and Esri package builds are not required. NumPy and SciPy perform the numerical calculations; PyShp, Shapely and pyproj handle the spatial inputs.

From this repository directory, create the environment and start Jupyter:

```shell
conda env create -f environment.yml
conda activate tianshan-publication
jupyter notebook
```

`environment.yml` installs the dependencies from conda-forge. Start Jupyter from the activated environment and use that environment's Python kernel for all notebooks.

The direct dependency versions are pinned in `environment.yml`. Conda resolves the BLAS/LAPACK backend together with NumPy and SciPy. To inspect the numerical-library build in the active kernel, run `numpy.show_config()` and `scipy.show_config()`.

Excel column sizing uses the Windows Times New Roman font files, so the current export workflow is tested on Windows. Figures use Arial.

## Quick example

1. In `01_Settings.ipynb`, set `SELECTED_SECTIONS = ['AC00']` and save the notebook.
2. Open `02_Baseline.ipynb` and run its cells from top to bottom.
3. Find `Baseline_results.pkl` in `outputs/Subset_AC00/Baseline/` and the figures in its `Figures/` subdirectory.

Use `SELECTED_SECTIONS = ALL_SECTION_CODES` for all 168 individual sections. Subsets have separate output directories.

## Calculation workflow

For the full workflow, run notebooks 02, 03 and 04 in that order from the Publication directory. Each loads the saved `01_Settings.ipynb`, which sets the section selection and reference parameters.

| Notebook | Direct execution steps |
|---|---|
| `01_Settings.ipynb` | Paths, section selection, model parameters, pointwise decompaction and finite-difference functions. |
| `02_Baseline.ipynb` | Prepare profiles and select fitting starts → fit present-day Te → fit topographic load heights → save `Baseline_results.pkl` → draw result figures. |
| `03_SensitivityAnalysis.ipynb` | Load shared definitions → set scenario parameters → reuse or calculate Baseline, then calculate restoration Scenarios 2–7 → calculate the N/Te grid, reusing modern Te at each N → save the results for Scenarios 2–21. |
| `04_ExportSummary.ipynb` | Read the saved Baseline and scenario PKLs → export `summary_results.xlsx`. |

Notebook 03 can also be run directly. It reuses a complete Baseline that matches the current inputs and model settings, or computes and saves a missing Baseline without generating figures. Notebook 04 can be run on its own once the results for the current section selection and scenario grid are available.

### Restoration scenarios

| Scenario | Restoration parameters |
|---|---|
| 1 | Pointwise decompaction with reference parameters and cumulative shortening ratios. |
| 2 | Apply shale decompaction parameters to the Shawan Formation as well as the Anjihaihe Formation. |
| 3 | Apply shale decompaction parameters to the Taxihe and Shawan formations as well as the Anjihaihe Formation. |
| 4–5 | Increase and decrease the reference cumulative basin shortening ratios by 10%, respectively. |
| 6–7 | Increase and decrease the reference cumulative mountain shortening ratios by 10%, respectively. |

Scenarios 1–7 share the present-day Te calibration. Scenarios 2–3 select fitting starts from their own decompacted basal geometries. Scenarios 4–7 reuse the decompacted thicknesses and fitting-start sample identifiers from Scenario 1 and update their horizontal coordinates.

### Horizontal-force and Te-offset scenarios

Set `horizontal_force_cases` and `Te_sensitivity_cases` in notebook 03. N is in N/m and Te offsets are in metres. The default grid is:

| Horizontal force N (10¹² N/m) | Past-period Te offsets (km) | Default scenario numbers |
|---|---|---|
| 0 | 0, 1, 2, 5, 10 | 1, 8–11 |
| 5 | 0, 1, 2, 5, 10 | 12–16 |
| 10 | 0, 1, 2, 5, 10 | 17–21 |

N is positive for compression and negative for tension. Each selected N is applied to all stratigraphic times. The prescribed Te offset is added to the Te calibrated at that N only for the pre-Quaternary reconstructions. Modern Te and the fitting starts do not vary across offsets at the same N.

The Quaternary Te calibrations at N = 0, 5 × 10¹² and 10 × 10¹² N/m are shared by Scenarios 1–11, 12–16 and 17–21, respectively. Scenarios 8–21 use the reference geometry and fitting-start sample identifiers. The zero-force, zero-offset combination is Scenario 1 and uses the Baseline PKL.

## Export tables and figures

Notebook 02 saves the Baseline numerical results in `Baseline_results.pkl`, including the fitting-start table and modeled curves. To regenerate figures, run the cells under **1. Load settings** and **4. Result figures**. These cells read the saved result without refitting. Grouped fits, trends and boxplots are generated for Baseline in EPS, PDF and PNG. Individual-section figures and sensitivity-scenario figures are not exported.

Notebook 03 uses Baseline for Scenario 1 and writes Scenarios 2–21 as `SensitivityAnalysis/Scenario_<n>/Scenario_<n>_results.pkl`. To export the workbook from existing runs, open `04_ExportSummary.ipynb` and run it from top to bottom. It reads the saved PKLs for the current section selection and writes `summary_results.xlsx` alongside `Baseline/`. Scenario 1 appears in the workbook as **Scenario 1 (Reference)**.

## Inputs

- `data/profiles/*_sections_points.zip`: sampling-point Shapefiles and their companion files for the five stratigraphic units. The notebooks read their attributes directly to prepare profiles and use their coordinates to calculate distances to the fold-belt boundary. No profile CSV input is required.
- `data/tectonic/tectonic.*`: adopted basinward boundary of the mountain-front fold belt.

Reference decompaction parameters and shortening ratios are read from notebook 01. Scenario 1 uses the same Settings values as notebook 02; Scenarios 2–7 modify those values in notebook 03. Editing these inputs changes the restoration computed by `load_section_profiles`.

### Pointwise restoration

`load_section_profiles` in notebook 02 reads the sampled compacted thickness of every layer from the Shapefile attributes and uses `decompact_point_thickness()` in notebook 01. For each basin point, the porosity law is exponential in burial depth. Conserving solid thickness, `brentq` finds the restored thickness of each retained unit, progressing from its restored surface down to the Anjihaihe Formation base. The bracket is the measured thickness to five times that thickness, with an absolute root tolerance of 10⁻¹⁰ m. The present-day reconstruction sums the five sampled layer thicknesses without decompaction. A missing required thickness leaves the reconstructed basal value as NaN; zero thickness remains zero.

Restored distances are calculated from present-day distance divided by one minus the cumulative shortening ratio. Basin and mountain ratios are applied separately. The resulting `origDist` and `dcCurToBs` fields are passed directly to fitting-start selection and inversion. This code is used by both analysis notebooks; no additional preparation notebook is required.

### Profile fields

| Field | Meaning | Unit |
|---|---|---|
| `Name` | `BSN_` or `MNT_` followed by the individual-section identifier | — |
| `spID` | Consecutive sample identifier starting at one within each profile part | — |
| `deformDist` | Present-day distance from the associated mountain front | m |
| `origDist` | Horizontally restored distance, calculated by the notebooks | m |
| `elev` | Observed present-day surface elevation | m a.s.l. |
| `dcCurToBs` | Quaternary: sum of sampled present-day layer thicknesses. Earlier units: cumulative restored thickness calculated by the notebooks | m |
| `Qua_cThick` … `Anj_cThick` | Present-day compacted thickness of each stratigraphic unit | m |

Basin distances are positive; the model negates mountain distances to obtain negative mountain coordinates. `L10`–`L01`, `C00`, and `R01`–`R10` identify the 21 individual sections in each zone. Shapefile NoData attributes (`-99999` or empty numeric fields) are treated as NaN. The notebooks calculate restored distances and earlier basal depths from the sampled attributes. The present-day cumulative thickness is recalculated as the sum of all five sampled layers; the supplied `dcCurToBs` attribute is not used as an input. Parameter changes for sensitivity scenarios are defined directly in notebook 03; no input CSV is required.

Notebook 01 contains the shared settings, pointwise decompaction and finite-difference functions. Notebook 02 contains the profile and fitting workflow. Notebook 03 defines the sensitivity scenarios. The spatial grid spacing is 100 m. `afterFoldAtLowest` first restricts each basin profile to points at or basinward of the fold-belt cutoff and then selects the lowest basal point. The cutoff uses planar distances to the fold-belt boundary and selects the larger sample identifier among the two closest samples. For the present day, the basal elevation is `elev - dcCurToBs`; for earlier reconstructions, maximum restored basal depth identifies the minimum. Scenarios 1–3 recalculate starts from their own geometry; Scenarios 4–7 retain Scenario 1 sample identifiers.

## Results

Full-population results are written under `outputs/`:

```text
outputs/
|-- Baseline/
|   |-- Baseline_results.pkl
|   `-- Figures/
|-- SensitivityAnalysis/
|   `-- Scenario_2/ ... Scenario_21/
|       `-- Scenario_<n>_results.pkl
`-- summary_results.xlsx
```

Subset runs use the same structure under `outputs/Subset_<individual sections>/`.

Saved `.pkl` files contain fitting starts, fitted curves and per-section results. The five worksheets are `README`, `Best-fit Te summary`, `Best-fit Te details`, `Best-fit height summary` and `Best-fit height details`. The workbook highlights **Scenario 1 (Reference)** in red and retains the underlying numerical precision.

Shaded bands in the grouped fit figures show the sample standard deviation among individual sections. Workbook summaries use the population standard deviation. Overall height means weight the section zones equally, and the overall SD is calculated across the zone means. The Dushanzi–Quaternary height difference is calculated for each paired individual section first. The overall mean and SD of this difference are then calculated across the zone mean differences.

## Data sources and citation

The prepared inputs are derived from the stratigraphic isopach, topographic and structural datasets described and cited in the accompanying manuscript. Restoration parameter references include Sclater and Christie (1980), Allen et al. (1994), and Zhou et al. (2020); full citations are listed below and included in the generated sensitivity workbook. Cite the accompanying manuscript and the final versioned repository when reusing this package. The code is licensed under the Apache License 2.0; see `LICENSE`.

## Input and parameter references

- Zhou Y, et al. (2020). Cenozoic tectonic patterns and their controls on growth strata in the northern Tianshan fold and thrust belt, northwest China. *Journal of Asian Earth Sciences* 198, 104237. Stratigraphic geometry and basin shortening constraints.
- Ji J, Luo P, White P, Jiang H, Gao L, Ding Z (2008). Episodic uplift of the Tianshan Mountains since the late Oligocene constrained by magnetostratigraphy of the Jingou River section, in the southern margin of the Junggar Basin, China. *Journal of Geophysical Research: Solid Earth* 113. Stratigraphic age constraints.
- Li C, Dupont-Nivet G, Guo Z (2011). Magnetostratigraphy of the Northern Tian Shan foreland, Taxi He section, China. *Basin Research* 23, 101–117. Stratigraphic age constraints.
- Sun J, Xu Q, Huang B (2007). Late Cenozoic magnetochronology and paleoenvironmental changes in the northern foreland basin of the Tian Shan Mountains. *Journal of Geophysical Research: Solid Earth* 112, B04107. Stratigraphic age constraints.
- Allen MB, Windley BF, Zhang C (1994). Cenozoic tectonics in the Urumqi-Korla region of the Chinese Tien Shan. In *Active Continental Margins — Present and Past*. Mountain shortening constraints.
- Sclater JG, Christie P (1980). Continental stretching; an explanation of the post-Mid-Cretaceous subsidence of the central North Sea basin. *Journal of Geophysical Research* 85, 3711–3739. Decompaction parameters.
- Zhao J, et al. (2018). Basement structure and properties of the southern Junggar Basin. *Journal of Geodynamics* 121, 26–35. Density parameters.

