# Ahmedabad Urban Green Cover Assessment (2019 vs. 2025)

This notebook compares post-monsoon vegetation cover and NDVI change across a 15 km circular urban core buffer centered on Ahmedabad (`23.0225°N, 72.5714°E`) between 2019 and 2025 using Google Earth Engine and Sentinel-2 imagery. Using a fixed urban buffer instead of the full district polygon keeps rural farmland cycles out of the city-scale numbers. All maps are saved as static `matplotlib` outputs inside the notebook so they render directly on GitHub.

No external `.py` scripts, web apps, or dashboards are included; everything lives inside `ahmedabad_urban_green_cover_ndvi.ipynb`.

## Data & Method

- Imagery: `COPERNICUS/S2_SR_HARMONIZED` (Sentinel-2 Level-2A surface reflectance, optical bands `B2`, `B3`, `B4`, `B8` scaled by `0.0001`).
- Time windows: `2019-10-15` to `2019-12-31` (26 scenes after filtering) and `2025-10-15` to `2025-12-31` (30 scenes after filtering).
- Scene filter: `CLOUDY_PIXEL_PERCENTAGE < 20` across MGRS tiles `42QZL` and `43QBF`.
- Pixel masking: Scene Classification Layer (`SCL`) values `0` (NoData), `1` (saturated/defective), `3` (cloud shadow), `8` (medium cloud), `9` (high cloud), and `10` (cirrus) removed before building `median()` composites.
- Index & thresholds: `NDVI = (B8 - B4) / (B8 + B4)`, grouped into four heuristic dry-season classes (`< 0.15`, `0.15–0.30`, `0.30–0.50`, `>= 0.50`) and differenced as `dNDVI = NDVI_2025 - NDVI_2019`.
- Area calculation: Geodesic pixel area (`ee.Image.pixelArea()`) computed at `scale=10` m (`tileScale=4`).
- Context boundary: `FAO/GAUL/2025/level2` filtered to Gujarat (`GAUL2_NAME == 'Ahmadabad'`, `7,261.09 km²`).

## Key Findings

Rasterized study area at 10 m is **696.72 km²** (`698.41 km²` geodesic buffer polygon), with 100.0% valid pixel coverage in both composites. Mean NDVI moved from `0.3218` in 2019 to `0.3293` in 2025 (mean `dNDVI`: **`+0.0075`**, std `0.1457`). Across the buffer, `447.87 km²` (`64.28%`) remained within `±0.10`, `136.16 km²` (`19.54%`) increased by more than `+0.10`, and `112.69 km²` (`16.17%`) decreased by more than `-0.10`.

| Class | NDVI Range | 2019 (km²) | 2019 (%) | 2025 (km²) | 2025 (%) | Change (km²) | Change (pp) |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0: Water / Built-up / Bare | `< 0.15` | 173.48 | 24.90 | 176.83 | 25.38 | +3.35 | +0.48 |
| 1: Sparse / Low Vegetation | `0.15 to < 0.30` | 162.82 | 23.37 | 166.29 | 23.87 | +3.47 | +0.50 |
| 2: Moderate Vegetation | `0.30 to < 0.50` | 208.64 | 29.95 | 187.96 | 26.98 | -20.68 | -2.97 |
| 3: Dense Vegetation | `>= 0.50` | 151.77 | 21.78 | 165.63 | 23.77 | +13.86 | +1.99 |

The slightly positive mean `dNDVI` masks a split out of the middle tier: Moderate Vegetation (`-20.68 km²`) polarized in both directions, with `56.41 km²` shifting upward into Dense Vegetation while `39.55 km²` dropped to Sparse Vegetation and `13.18 km²` moved into Water / Built-up / Bare. Taken together, Moderate plus Dense cover (`NDVI >= 0.30`) edged down from `360.42 km²` (`51.73%`) to `353.59 km²` (`50.75%`), a net change of `-6.82 km²` (`-0.98` percentage points).

## Limitations

- Rainfall timing and post-monsoon soil moisture differ between 2019 and 2025 even within the same calendar window, which affects grass and shrub greenness without permanent tree loss or planting.
- Thin haze, urban shadows, bright rooftops, and misclassified edges can escape Sentinel-2's 20 m `SCL` mask or be masked unevenly.
- At 10 m pixel size, dense neighborhoods blend rooftops, asphalt, shadows, and street trees into mixed pixels, diluting narrow canopies.
- NDVI measures chlorophyll vigor and surface greenness rather than tree species, canopy height, or woody biomass, so an NDVI increase cannot automatically be read as new tree planting.

## How to Run

1. Install the open-source Python packages:
   ```bash
   pip install earthengine-api geemap geopandas numpy pandas matplotlib rasterio requests jupyter
   ```
2. Authenticate with Google Earth Engine once:
   ```bash
   earthengine authenticate
   ```
   (or run `ee.Authenticate()` inside a Python cell).
3. Set your Google Cloud Project ID via the `GEE_PROJECT_ID` environment variable, or replace `'YOUR_GEE_PROJECT_ID'` in Section 5 of `ahmedabad_urban_green_cover_ndvi.ipynb`.
4. Open the notebook in JupyterLab/VS Code/Colab and run all cells from top to bottom.
