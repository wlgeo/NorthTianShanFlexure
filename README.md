# Tian Shan flexural modeling

Code and prepared profile data accompanying *Glacial erosion outpaces tectonic surface uplift in the high mountain belts of Central Asia*. The notebooks reproduce flexural inversions for 168 individual sections in eight section zones (A–H) under 21 modeling scenarios.

## Reproduce the results

Create the Conda environment from the repository root with [`environment.yml`](environment.yml), then select its Python kernel in Jupyter.

```shell
conda env create -f environment.yml
conda activate tianshan-publication
jupyter notebook
```

The environment uses Python 3.13.7 and conda-forge. The Excel export uses Windows Times New Roman font files to size columns.

Run notebooks 02–04 in order. Each loads notebook 01.

- [`01_Settings.ipynb`](01_Settings.ipynb) defines the reference parameters and shared functions.
- [`02_Baseline.ipynb`](02_Baseline.ipynb) Prepare profiles, select fitting starts, calibrate present-day Te, fit topographic load heights, and save the Baseline results and figures.
- [`03_SensitivityAnalysis.ipynb`](03_SensitivityAnalysis.ipynb) Use Baseline as Scenario 1 and save the fit results for Scenarios 2–21.
- [`04_ExportSummary.ipynb`](04_ExportSummary.ipynb) Read the saved fits for Scenarios 1–21 and export both workbooks.

Notebook 03 reuses a complete Baseline that matches the current inputs and model settings. If the Baseline file is missing, notebook 03 computes it without drawing figures. If the file exists but is incomplete or incompatible, regenerate Baseline with notebook 02.

## Inputs and model

- `data/profiles/*_sections_points.zip` contains the five sampling-point Shapefiles with observed present-day surface elevations and compacted layer thicknesses.
- `data/tectonic/tectonic.*` defines the adopted basinward boundary of the mountain-front fold belt.

The Anjihaihe Formation base is the common reference horizon and is assumed to have been approximately horizontal at the onset of deposition. The present-day geometry uses the sampled thicknesses of the five stratigraphic units. Earlier basin geometries are restored by pointwise decompaction and horizontal restoration. Horizontal restoration uses separate cumulative shortening ratios for the basin and mountain belt. The fitting interval starts at the lowest point of the Anjihaihe Formation base at or basinward of the adopted cutoff and extends into the basin.

For each individual section, the model first calibrates the effective elastic thickness (Te) of the Junggar Basin by fitting deflection to the present-day Anjihaihe Formation base under the observed topographic load. It then fits the equivalent rectangular topographic load height relative to the flexural datum for each model age, using the corresponding basin geometry, mountain width and Te. The elastic half-plate model uses a 100 m finite-difference grid and applies basin sediment load only where the basin deflects below the flexural datum.

## Modeling scenarios

### Lithology-dependent decompaction parameters

| Parameter set | Surface porosity Φ₀ | Compaction coefficient c (km⁻¹) |
|---|---:|---:|
| Sandstone | 0.49 | 0.27 |
| Shale | 0.63 | 0.51 |

Scenario 1 uses shale parameters for the Anjihaihe Formation and sandstone parameters for the Dushanzi, Taxihe and Shawan formations, following Sclater and Christie (1980). Quaternary sediments are not decompacted in any scenario.

### Reference cumulative shortening ratios

| Formation/Stratigraphic Unit | Age at end of deposition (Ma) | Basin shortening (%) | Mountain shortening (%) |
|---|---:|---:|---:|
| Quaternary | 0 | 0.0 | 0.0 |
| Dushanzi | 2.58 | 19.6 | 1.2 |
| Taxihe | 13.2 | 25.4 | 5.7 |
| Shawan | 17.5 | 29.6 | 7.4 |
| Anjihaihe | 23.3 | 33.9 | 9.6 |

The shortening ratio is cumulative shortening divided by restored width. Reference ratios apply to all sections. Basin ratios follow Zhou et al. (2020), and mountain ratios use the shortening rate and reference width derived from Allen et al. (1994).

### Parameter combinations for Scenarios 1–21

| Scenario category | Scenario | Quaternary | Dushanzi | Taxihe | Shawan | Anjihaihe | Cumulative basin shortening ratio | Cumulative mountain shortening ratio | N (10¹² N/m) | ΔTe (km) |
| --- | ---: | --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| Reference model | 1 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 0 | 0 |
| Sensitivity tests for decompaction and shortening | 2 | Not decompacted | Sandstone | Sandstone | Shale | Shale | 1 | 1 | 0 | 0 |
|  | 3 | Not decompacted | Sandstone | Shale | Shale | Shale | 1 | 1 | 0 | 0 |
|  | 4 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1.1 | 1 | 0 | 0 |
|  | 5 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 0.9 | 1 | 0 | 0 |
|  | 6 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1.1 | 0 | 0 |
|  | 7 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 0.9 | 0 | 0 |
| Sensitivity tests for horizontal compression and past-period Te | 8 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 0 | 1 |
|  | 9 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 0 | 2 |
|  | 10 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 0 | 5 |
|  | 11 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 0 | 10 |
|  | 12 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 5 | 0 |
|  | 13 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 5 | 1 |
|  | 14 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 5 | 2 |
|  | 15 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 5 | 5 |
|  | 16 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 5 | 10 |
|  | 17 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 10 | 0 |
|  | 18 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 10 | 1 |
|  | 19 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 10 | 2 |
|  | 20 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 10 | 5 |
|  | 21 | Not decompacted | Sandstone | Sandstone | Sandstone | Shale | 1 | 1 | 10 | 10 |

Scenarios 2–3 test the effect of lithological assumptions on reconstructed topographic load height, given the shale interbeds in the Shawan and Taxihe formations. They select fitting starts from their own restored geometries. Scenarios 4–21 retain the Scenario 1 fitting-start identifiers.

Scenarios with the same N share the present-day Te calibration. Positive ΔTe represents a decrease in Te toward the present day. The offset is added to the calibrated Te only for pre-Quaternary reconstructions.

## Outputs

All results are written under `outputs/`.

- `Baseline/Baseline_results.pkl` contains the fitting starts and numerical results for Scenario 1.
- `SensitivityAnalysis/Scenario_<n>/Scenario_<n>_results.pkl` contains the numerical results for each of Scenarios 2–21.
- `Baseline/Figures/` contains seven Baseline summary figures at 300 dpi in PNG format.
- `summary_results.xlsx` contains a `README` worksheet and four result worksheets covering best-fit Te and topographic load height by section zone and individual section for all 21 scenarios. Scenario 1 (Reference) is highlighted in red.
- `Te_reduction_results.xlsx` contains the `Te reduction` worksheet, which reports mean topographic load heights at the end of Dushanzi Formation deposition and the end of the Quaternary, along with topographic height loss, for Scenarios 1 and 8–11.

To redraw Baseline figures from saved results, run sections **1. Load settings and dependencies**, **2. Shared definitions**, and **4. Result figures** in notebook 02. The fitted curves use the best-fit parameters and finite-difference settings saved in the Baseline PKL.

The summary workbook uses population standard deviations. Regional height statistics are calculated across the eight section-zone means. The Dushanzi–Quaternary difference in best-fit topographic load height is calculated for paired individual sections before summarizing by zone. Shaded bands in the grouped fit figures show sample standard deviations among individual sections.

## Data sources, citation and license

The accompanying manuscript describes the DEM, isopach maps and structural data used to prepare the inputs. The restoration parameters draw on Sclater and Christie (1980), Allen et al. (1994) and Zhou et al. (2020), with full references in `summary_results.xlsx`. The code is licensed under the [Apache License 2.0](LICENSE).
