# Flood Susceptibility, Sentinel-1 Validation, and Power-Infrastructure Exposure in Surat District, Gujarat

This repository contains a single self-contained Jupyter Notebook, `gujarat_flood_exposure_assessment.ipynb`, that runs a preliminary, open-data flood susceptibility screening assessment across Surat District, Gujarat, India (`4,334.10 km²` on an aligned `100 m × 100 m` UTM Zone 43N grid, `EPSG:32643`). Physical flood hazard is separated from exposed assets (built-up land and electricity infrastructure), checked against a single-orbit Sentinel-1 SAR flood capture (`2024-07-23`), stress-tested with a 500-run Monte Carlo weight sensitivity analysis, and exported as CSV tables for OpenStreetMap substations and transmission towers.

![Summary map showing Surat flood susceptibility with OSM substations, Sentinel-1 SAR validation on 2024-07-23, and Monte Carlo stability](assets/summary_map.png)

## Audit Refactoring Changes

Compared to the initial baseline version, this refactored notebook addresses six structural issues:

- **Slope removed from weighted sum:** `87.8%` of non-water land sat in the `0°–2°` bin (median `0.51°`), adding near-constant baseline score. Slope is now retained only as an upland-drainage diagnostic (`>= 5°`: `3.7%` of land), and its `0.20` weight was redistributed to Elevation and Rainfall.
- **Rivers and canals scored separately:** OpenStreetMap `waterway=river` (103 features, 652.7 km, unioned with WorldCover class `80` water) is scored separately from `waterway=canal` (296 features, 464.3 km) using distinct distance bands and weights.
- **Hazard separated from exposure:** `ESA/WorldCover/v200` class `50` (Built-up) is no longer scored `5` as a flood hazard. Built-up pixels receive a neutral baseline score of `3` (matching surrounding alluvial cropland) to avoid circularity and are intersected separately as exposed assets.
- **Sentinel-1 SAR validation:** Validated against `COPERNICUS/S1_GRD` (`IW`, `VV`, `DESCENDING` relative orbit `34`) capturing `2024-07-23` vs. the dry pre-monsoon 2024 baseline (`2024-04-15` to `2024-06-01`), masking permanent water with both WorldCover class `80` and `JRC/GSW1_4` (`occurrence >= 80%`).
- **Monte Carlo sensitivity:** 500 runs perturbing each physical hazard weight by `±20%` (re-normalized to `1.0`) quantify area variance and map pixels stable in `>= 80%` of runs.
- **Power infrastructure overlay:** Clipped OpenStreetMap `power=substation` (`169`) and `power=tower` (`10,022`) assets are overlaid and exported to `outputs/`.

## Data & Method

All parameters, weights, thresholds, SAR dates, and paths live in one `CONFIGURATION` cell near the top of the notebook.

- **Boundary:** `FAO/GAUL/2025/level2` (`Gujarat` / `Surat`), rasterized at `100 m` (`433,410` pixels, `4,334.10 km²`).
- **Elevation:** `COPERNICUS/DEM/GLO30` (~30 m native, `bilinear` to 100 m; superseded notice for `GLO30_2024_1` logged).
- **Rainfall:** `UCSB-CHG/CHIRPS/DAILY` summed over June 1 – September 30, 2020–2025 (122 days/season; native ~5.57 km resolution, `bilinear` to 100 m).
- **Land cover:** `ESA/WorldCover/v200` (2021, ~10 m native, tiled `reduceResolution(mode)` to 100 m). Class `80` is masked as permanent water.
- **Drainage:** OpenStreetMap `waterway=river` (plus WorldCover `80`) and `waterway=canal` via Overpass API, converted to separate Euclidean distance rasters (`km`).
- **Physical Flood Susceptibility weights:** Elevation `0.30`, Natural River Proximity `0.25`, Mean Monsoon Rainfall `0.20`, Natural Land Cover `0.15`, Irrigation Canal Proximity `0.10`.
- **Classification cutoffs:** Lower `< 2.75`, Moderate `2.75 <= Index < 3.75`, Higher `>= 3.75`, Permanent Water (WorldCover `80`).

## Key Results

### Physical Flood Susceptibility (Non-Circular)

| Category | Rule | Area (km²) | % of District | % of Non-Water Land |
|---|---|---:|---:|---:|
| Lower Susceptibility | `Index < 2.75` | 1,193.84 | 27.55% | 28.81% |
| Moderate Susceptibility | `2.75 <= Index < 3.75` | 2,363.96 | 54.54% | 57.04% |
| Higher Susceptibility | `Index >= 3.75` | 586.70 | 13.54% | 14.16% |
| Permanent Water | WorldCover class `80` | 189.60 | 4.37% | — |
| **Total** | Exact mass balance | **4,334.10** | **100.00%** | **100.00%** |

Composite index on non-water land ranges from `1.250` to `4.650` (mean `3.027`, median `3.150`, SD `0.686`).

### Built-up Exposed Assets (`WorldCover 50` = `301.72 km²`)

| Susceptibility Tier | Built-up Area (km²) | % of Built-up Area |
|---|---:|---:|
| Lower Susceptibility | 6.56 | 2.17% |
| Moderate Susceptibility | 176.43 | 58.47% |
| Higher Susceptibility | 118.73 | 39.35% |

Removing circular built-up hazard scoring reduces the share of built-up area in the top tier from `96.63%` (baseline) to `39.35%`.

### Sentinel-1 SAR Validation (`2024-07-23` vs. Pre-Monsoon 2024, Orbit `34`)

Dual threshold `dVV <= -3.0 dB` and `VV <= -15.0 dB` outside permanent water (`189.60 km²` masked) detected **`91.18 km²`** of wet surface:

| Metric | Area (km²) | % of Observed Flood |
|---|---:|---:|
| Hits (observed inside Higher) | 43.29 | 47.48% |
| Misses — Moderate | 46.20 | 50.67% |
| Misses — Lower | 1.69 | 1.85% |
| Unflooded Higher (False Positives) | 543.41 | — |

Tier-normalized flooded density drops monotonically: **`7.38%`** in Higher (`43.29 / 586.70 km²`), **`1.95%`** in Moderate (`46.20 / 2,363.96 km²`), and **`0.14%`** in Lower (`1.69 / 1,193.84 km²`).

### Monte Carlo Weight Sensitivity (500 runs, ±20%)

- Higher Susceptibility across 500 runs: **`13.64% ± 2.27%`** of non-water land (`565.44 ± 94.13 km²`; range `7.32%–20.59%`), compared to `14.16%` baseline.
- Stable Higher (`>= 80%` of runs): **`463.93 km²`** (`11.19%` of land); core `>= 90%`: **`428.57 km²`** (`10.34%`).

### Power Infrastructure Overlay (`outputs/`)

| Asset | Total | Lower | Moderate | Higher | Perm. Water | Stable Higher (`>=80%`) | S1 Flooded (`2024-07-23`) | Untagged Name / Voltage |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Substations | 169 | 15 | 100 | 54 | 0 | 46 | 0 | 58 / 34 |
| Transmission Towers | 10,022 | 1,677 | 6,403 | 1,842 | 91 | 1,389 | 77 | 10,022 / 10,022 |

Full per-asset tables are exported to `outputs/surat_substations_flood_exposure.csv` and `outputs/surat_towers_flood_exposure.csv`.

## Limitations

This is a preliminary flood susceptibility screening assessment, not a flood forecasting system, hydraulic simulation, validated inundation model, or flood-depth prediction.

- `COPERNICUS/DEM/GLO30` is a surface model (not bare-earth DTM), and resampling from ~30 m to 100 m smooths levees, roads, and micro-topography.
- CHIRPS rainfall has a native ~5.57 km resolution and measures seasonal totals rather than sub-daily cloudburst intensity.
- Sentinel-1 has a 12-day revisit cycle over Surat, so a single acquisition can miss short-lived peaks while including standing water in *kharif* paddy fields; built-up areas and elevated substations remain bright in VV SAR due to double-bounce scattering.
- OpenStreetMap omits minor urban stormwater drains, culverts, and subsurface sewers, and upstream reservoir releases (such as Ukai Dam), soil infiltration, tides, and storm surge are not modeled.
- OSM power asset coverage is crowd-mapped and incomplete; all 10,022 towers and a subset of substations lack name/voltage tags (exported explicitly as `Untagged`).
- Baseline factor weights, distance bands, and the neutral built-up cover score (`3`) remain heuristic screening assumptions.

## How to Run

1. Install dependencies: `pip install -r requirements.txt`
2. Authenticate with Google Earth Engine once (`ee.Authenticate()` or `earthengine authenticate`) and set `EARTHENGINE_PROJECT` to your Google Cloud project ID.
3. Open `gujarat_flood_exposure_assessment.ipynb` and run all cells from top to bottom.

All analysis lives inside `gujarat_flood_exposure_assessment.ipynb`; downloaded rasters and raw Overpass GeoJSON files are cached only in your OS temp directory (`%TEMP%` on Windows) and excluded from Git.
