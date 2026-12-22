# GIS-Based Flood Exposure Assessment in Gujarat Using Terrain, Rainfall and Land-Cover Data

This repository contains a single self-contained Jupyter Notebook, `gujarat_flood_exposure_assessment.ipynb`, that runs a preliminary GIS-based relative flood exposure screening assessment across Surat District, Gujarat, India. It combines public satellite-derived terrain, monsoon rainfall, land-cover, and drainage-proximity datasets on a single aligned `100 m × 100 m` grid in UTM Zone 43N (`EPSG:32643`) using open-source Python libraries. All maps, tables, and charts are rendered as static `matplotlib` outputs embedded directly in the notebook.

## Data & Method

- **Administrative boundary:** `FAO/GAUL/2025/level2` (`GAUL1_NAME == 'Gujarat'`, `GAUL2_NAME == 'Surat'`), rasterized onto the aligned 100 m `EPSG:32643` grid (`433,410` pixels, `4,334.10 km²`).
- **Elevation and slope:** `COPERNICUS/DEM/GLO30` (~30 m native resolution, resampled via `bilinear` to 100 m; Earth Engine emits a deprecation notice noting it is superseded by `COPERNICUS/DEM/GLO30_2024_1`). Slope (degrees) is derived via `numpy.gradient` on the unclipped 100 m DEM.
- **Rainfall:** `UCSB-CHG/CHIRPS/DAILY` summed over June 1 – September 30 for 2020–2025 (122 daily images per season) to produce the 6-year mean monsoon total (`mm/monsoon`), resampled via `bilinear` to 100 m. Its native resolution remains ~5.57 km (`5,566 m`), so resampling aligns the grid without adding fine-scale rainfall detail.
- **Land cover:** `ESA/WorldCover/v200` (2021, ~10 m native resolution), aggregated to 100 m via true `mode` resampling in tiled Earth Engine `reduceResolution` downloads. Class `80` (Permanent water bodies) is masked out before scoring and reported separately.
- **Drainage network:** OpenStreetMap `river` and `canal` ways retrieved via the Overpass API (399 clipped features: 103 rivers / 652.7 km and 296 canals / 464.3 km; 1,117.0 km total) combined with WorldCover class `80` water bodies, then converted to Euclidean distance (`km`) with `scipy.ndimage.distance_transform_edt`.
- **Weighted overlay:** Each non-water land pixel is scored from `1` (lower exposure) to `5` (higher exposure) on all five factors and combined linearly: Elevation (`0.25`), Drainage Proximity (`0.25`), Slope (`0.20`), Mean Monsoon Rainfall (`0.15`), and Land Cover (`0.15`). Output classes are Lower (`< 2.75`), Moderate (`2.75 <= Index < 3.75`), Higher (`>= 3.75`), and Permanent Water (excluded mask).

## Key Results

| Category | Rule | Area (km²) | % of District | % of Non-Water Land |
|---|---|---:|---:|---:|
| Lower Relative Exposure | `Index < 2.75` | 519.15 | 11.98% | 12.53% |
| Moderate Relative Exposure | `2.75 <= Index < 3.75` | 1,621.67 | 37.42% | 39.13% |
| Higher Relative Exposure | `Index >= 3.75` | 2,003.68 | 46.23% | 48.35% |
| Permanent Water | WorldCover class `80` | 189.60 | 4.37% | — |
| **Total** | Exact mass balance | **4,334.10** | **100.00%** | **100.00%** |

Across non-water land, the composite Exposure Index ranges from `1.400` to `5.000` (mean `3.586`, median `3.650`, SD `0.644`).
Within the Higher Relative Exposure zone, `291.56 km²` of built-up land appears—`96.63%` of Surat's `301.72 km²` total built-up area—reflecting both physical co-location on the low-lying Tapi River floodplain and the score `5` assigned to impervious surfaces.

## Limitations

This is a preliminary flood exposure screening assessment, not a flood forecasting system, hydraulic simulation, validated inundation model, or flood-depth prediction.

- `COPERNICUS/DEM/GLO30` is a surface model (not a bare-earth DTM), and resampling from ~30 m to 100 m smooths embankments, roads, and micro-topography.
- CHIRPS rainfall has a native ~5.57 km resolution and captures seasonal monsoon totals rather than sub-daily cloudburst peaks.
- OpenStreetMap omits minor urban stormwater drains, culverts, and subsurface sewerage, and upstream reservoir releases (such as Ukai Dam) are excluded.
- Factor weights, score breakpoints, and class thresholds are heuristic rather than empirically calibrated; soil infiltration, tides, and storm surge are not modeled.
- Results are not validated against historical flood-extent records or river gauge observations.

## How to Run

1. Install the required open-source Python packages: `earthengine-api`, `geemap`, `geopandas`, `rasterio`, `scipy`, `numpy`, `pandas`, `matplotlib`, `shapely`, `requests`, and `jupyter`.
2. Authenticate with Google Earth Engine once by running `ee.Authenticate()` in Python (or `earthengine authenticate` in a shell), and set the `EARTHENGINE_PROJECT` environment variable to your Google Cloud project ID.
3. Open `gujarat_flood_exposure_assessment.ipynb` and run all cells from top to bottom.

Everything lives inside `gujarat_flood_exposure_assessment.ipynb`—there are no external `.py` scripts, apps, or dashboards. Downloaded rasters and OSM responses are cached temporarily in your OS temp directory (`%TEMP%` on Windows) and excluded from Git.
