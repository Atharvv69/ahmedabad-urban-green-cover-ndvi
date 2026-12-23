# Transmission Corridor Vegetation and Encroachment Monitoring

This notebook screens a 42.13 km, 400 kV double-circuit overhead transmission line in Andhra Pradesh, India (`OpenStreetMap way/1333151574`) for multi-year vegetation growth, tall canopy presence, and possible new built-up encroachment inside a **`46 m` Right-of-Way (RoW) buffer** (`23 m` per side). It replaces the earlier Ahmedabad urban green-cover notebook in this repository (preserved in Git history at commit `7ae96d6`).

**Scope note:** NDVI does not measure conductor height, wire sag, or physical electrical clearance. It only screens spectral greenness changes inside the buffered corridor centerline. Flagged segments are priorities for high-resolution imagery or field inspection, not confirmed violations.

![Ranked Transmission Corridor Screening Risk Map](assets/summary_map.png)

## Corridor, RoW Standard & Tower Assumption

- Line: `OSM way/1333151574`, `power=line`, `400 kV`, `circuits=2`, `cables=6` (`name`, `ref`, and `operator` are not tagged in OSM).
- Coordinates: `(16.94930°N, 81.21152°E)` to `(17.15119°N, 81.52179°E)`, verified fully inside `Andhra Pradesh` (`FAO/GAUL/2025/level1`).
- Length: `42.133 km` (`42,133.5 m` in `EPSG:32644`, WGS 84 / UTM Zone 44N).
- RoW buffer: **`46.0 m` total (`23.0 m` per side)**, referencing the **Central Electricity Authority (Technical Standards for Construction of Electrical Plants and Electric Lines) Amendment Regulations, 2025 — Schedule-VII** (Gazette of India, October 9, 2025; substituting Schedule-VII under sub-regulation (4) of Regulation 84 of the 2022 principal regulations). Note that this is distinct from CEA's *Measures relating to Safety and Electric Supply* Regulations, which separately govern minimum electrical clearances.
- Tower & conductor assumption: OSM confirms `400 kV`, `circuits=2`, `cables=6`, but does not specify tower structure type (standard lattice vs. narrow-base/monopole), conductor type (ACSR Moose vs. Twin/Quad/HTLS), insulator string type (`I`-string vs. `V`-string/tension), terrain class (normal vs. forest/urban/substation approach), or exact span sag. This run therefore applies the **standard normal-route 400 kV lattice-tower benchmark (`46 m`)**.
- Segmentation: `169` flat-capped sequential segments (`168` at `250.0 m`, `11,500.0 m²` each; trailing `SEG_169` at `133.5 m`, `6,139.8 m²`), total RoW area **`1.938 km²`**.

## Datasets

| Dataset | Source / Asset ID | Window | Resolution | Role |
| :--- | :--- | :--- | :--- | :--- |
| Transmission line | OpenStreetMap `way/1333151574` (Overpass mirrors + OSM v0.6 fallback) | Live query | Vector centerline | Corridor geometry, voltage, circuit tags |
| State boundary | `FAO/GAUL/2025/level1` | 2025 release | Vector polygon | State map & containment check |
| Surface reflectance | `COPERNICUS/S2_SR_HARMONIZED` | `2021-10-15..2021-12-31` (17 scenes) & `2025-10-15..2025-12-31` (30 scenes) | 10 m (`SCL` 20 m) | `SCL` masking, true-color check, `NDVI`, `dNDVI` |
| Built-up probability | `GOOGLE/DYNAMICWORLD/V1` (`built`) | Same 2021 (16 scenes) & 2025 (35 scenes) windows | 10 m | Possible new construction (`dBuilt`) |
| Canopy height | `users/nlang/ETH_GlobalCanopyHeight_2020_10m_v1` | Static 2020 snapshot | 10 m | Separating likely trees (`>= 5 m`, FAO rule) from low crops/shrubs |
| Land cover cross-check | `ESA/WorldCover/v200` | 2021 annual composite | 10 m | Auditing tall-canopy sample segments |

All thresholds, weights, seasonal dates, RoW widths, chip-check settings, and random seeds live in the single `CONFIG` cell in Section 2 of `transmission_corridor_monitoring.ipynb`, each annotated with a source/citation or marked as an assumption.

## Executed Outputs (`46 m` RoW, 169 Segments, `scale=10 m`)

Zero missing values occurred across all 169 segments.

| Risk Tier | Score Cutoff | Segments | Share (%) | Total Length (km) |
| :--- | :---: | ---: | ---: | ---: |
| High | `>= 0.55` | 27 | 16.0 | 6.63 |
| Moderate | `0.30 to < 0.55` | 85 | 50.3 | 21.25 |
| Low | `< 0.30` | 57 | 33.7 | 14.25 |

Individual flag counts across the 169 segments:
- Vegetation growth (`>= 20%` pixels with `dNDVI > 0.10` or `dNDVI_p90 >= 0.15`): `49` segments.
- Tall canopy (`ETH 2020 >= 5 m` on `>= 25%` of pixels): `142` segments.
- Built-up probability increase (`dBuilt_p90 >= 0.05` or `dBuilt_max >= 0.10`): `25` segments.

Top 5 ranked segments (`46 m` RoW):
- `#1 SEG_029` (`score 0.7834`, km `7.00`): `47.89%` pixels `dNDVI > +0.10`, `100.0%` tall canopy (`mean 10.5 m`), `dBuilt_p90 +0.091`.
- `#2 SEG_115` (`score 0.7668`, km `28.50`): strongest built-up signal (`dBuilt_p90 +0.215`, `max +0.316`) plus `60.93%` vegetation growth, lower canopy (`mean 2.3 m`).
- `#3 SEG_010` (`score 0.7570`, km `2.25`): `72.73%` vegetation growth (`p90 dNDVI +0.428`), `100.0%` tall canopy (`mean 10.9 m`), `dBuilt_max +0.081`.
- `#4 SEG_009` (`score 0.7128`, km `2.00`): `46.19%` vegetation growth (`p90 dNDVI +0.495`), `100.0%` tall canopy (`mean 11.1 m`).
- `#5 SEG_020` (`score 0.6720`, km `4.75`): `39.75%` vegetation growth (`p90 dNDVI +0.279`), `98.35%` tall canopy (`mean 8.5 m`).

### Tall-Canopy Spot-Check (`Figure 7`, 8 Sampled Segments)

Cross-checking 8 `ETH 2020 >= 5 m` segments (4 top-risk + 4 mid/lower-risk) against **2025 Sentinel-2 true-color RGB** chips and **`ESA/WorldCover/v200` (2021)** exposed both solid agreement and clear static-baseline mismatches:
- **Consistent tree cover (4/8):** `SEG_029` (`81.2%` Tree cover), `SEG_020` (`87.7%`), `SEG_085` (`72.8%`, narrow dark-green belt across open fields), and `SEG_081` (`56.1%`, patchy corner woodlots).
- **Mixed tree/cropland edge (2/8):** `SEG_010` (`66.8%` Cropland / `33.2%` Tree cover) and `SEG_009` (`50.2%` Cropland / `49.8%` Tree cover) — ambiguous at 10 m whether canopy is overhanging trees/orchard or adjacent field edge.
- **Mismatch with ETH 2020 (2/8):** `SEG_158` (`39.25 km`, ETH `100% >= 5 m`, `h_p90=16 m` vs. WorldCover `75.4%` Cropland and rectangular field texture in 2025 RGB) and `SEG_152` (`37.75 km`, ETH `95.8% >= 5 m`, `h_p90=16 m` vs. **`NDVI_2025 = 0.089`**, WorldCover `2.9%` Tree cover, and a flat uniform olive-green pond/aquaculture tank in 2025 RGB). These reflect post-2020 land-cover change or ETH 2020 false positives.

## Validation Status (No Fabricated Metrics)

`outputs/validation_points_to_label.csv` and `.geojson` were freshly regenerated inside the **`46 m`** RoW segments: **120** stratified random points (`60` High/Moderate: `13` High, `47` Moderate; `60` Low; `96` unique segments, `seed=42`) with real point-level `dNDVI`, `canopy_height_m`, and `built_change`. The `human_label` (`encroachment_or_veg` / `clear`) and `notes` columns are completely **blank**. No precision, recall, or confusion matrix is reported until manual labels are filled in and Section 8's evaluation cell is re-run.

## Key Limitations

- NDVI tracks spectral greenness, not conductor height, wire sag, or physical clearance.
- OSM does not specify tower structure, conductor type, insulator string, terrain class, or sag; the `46 m` width assumes a standard normal-route 400 kV lattice tower per CEA 2025 Schedule-VII.
- `ETH_GlobalCanopyHeight_2020_10m_v1` (2020) and `ESA/WorldCover/v200` (2021) are static snapshots and cannot capture post-2020 clearing or pond/field conversion directly (as seen in `SEG_152` and `SEG_158`).
- At 10 m resolution, a 46 m RoW spans ~4.6 pixels, so edge trees, roads, and bare soil mix inside single pixels.
- Dynamic World `built` probability increases can reflect bare soil or temporary staging rather than permanent structures.

## Repository Contents

- `transmission_corridor_monitoring.ipynb` — single self-contained workflow notebook (executed with 7 static figures).
- `outputs/corridor_segments_ranked.csv` and `.geojson` — all 169 ranked `46 m` RoW segments.
- `outputs/validation_points_to_label.csv` and `.geojson` — 120 blank stratified validation points inside the `46 m` RoW.
- `assets/summary_map.png` and `outputs/summary_map.png` — final ranked corridor risk map.
- `requirements.txt` — open-source Python dependencies.

## How to Run

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Authenticate with Google Earth Engine once:
   ```bash
   earthengine authenticate
   ```
3. Set `GEE_PROJECT_ID` in your environment (or replace `'YOUR_GEE_PROJECT_ID'` in Section 3 of the notebook).
4. Run `transmission_corridor_monitoring.ipynb` top to bottom.
