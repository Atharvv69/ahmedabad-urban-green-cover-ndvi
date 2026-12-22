# Transmission Corridor Vegetation and Encroachment Monitoring

This notebook screens a 42.13 km, 400 kV double-circuit overhead transmission line in Andhra Pradesh, India (`OpenStreetMap way/1333151574`) for multi-year vegetation growth, tall canopy presence, and possible new built-up encroachment inside the standard Right-of-Way (RoW) buffer. It replaces the earlier Ahmedabad urban green-cover notebook in this repository (still available in Git history at commit `7ae96d6`).

**Scope note:** NDVI does not measure conductor height, wire sag, or physical electrical clearance. It only screens spectral greenness changes inside the buffered corridor centerline. Flagged segments are priorities for high-resolution imagery or field inspection, not confirmed violations.

![Ranked Transmission Corridor Screening Risk Map](assets/summary_map.png)

## Corridor & Segmentation

- Line: `OSM way/1333151574`, `power=line`, `400 kV`, `circuits=2`, `cables=6` (`name`, `ref`, and `operator` are not tagged in OSM).
- Coordinates: `(16.94930°N, 81.21152°E)` to `(17.15119°N, 81.52179°E)`, verified fully inside `Andhra Pradesh` (`FAO/GAUL/2025/level1`).
- Length: `42.133 km` (`42,133.5 m` in `EPSG:32644`, WGS 84 / UTM Zone 44N).
- RoW buffer: `52.0 m` total (`26.0 m` per side), following IS 5613 / CEA India guidance for 400 kV vertical / double-circuit lines.
- Segmentation: `169` flat-capped sequential segments (`168` at `250.0 m`, trailing `SEG_169` at `133.5 m`), total RoW area `2.191 km²`.

## Datasets

| Dataset | Source / Asset ID | Window | Resolution | Role |
| :--- | :--- | :--- | :--- | :--- |
| Transmission line | OpenStreetMap `way/1333151574` (Overpass mirrors + OSM v0.6 fallback) | Live query | Vector centerline | Corridor geometry, voltage, circuit tags |
| State boundary | `FAO/GAUL/2025/level1` | 2025 release | Vector polygon | State map & containment check |
| Surface reflectance | `COPERNICUS/S2_SR_HARMONIZED` | `2021-10-15..2021-12-31` (17 scenes) & `2025-10-15..2025-12-31` (30 scenes) | 10 m (`SCL` 20 m) | `SCL` masking, true-color check, `NDVI`, `dNDVI` |
| Built-up probability | `GOOGLE/DYNAMICWORLD/V1` (`built`) | Same 2021 (16 scenes) & 2025 (35 scenes) windows | 10 m | Possible new construction (`dBuilt`) |
| Canopy height | `users/nlang/ETH_GlobalCanopyHeight_2020_10m_v1` | Static 2020 snapshot | 10 m | Separating likely trees (`>= 5 m`, FAO rule) from low crops/shrubs |

All thresholds, weights, seasonal dates, RoW widths, and random seeds sit in a single `CONFIG` cell in Section 2 of `transmission_corridor_monitoring.ipynb`, each annotated with a citation or marked as an assumption.

## Executed Outputs (169 Segments, `scale=10 m`)

Zero missing values occurred across all 169 segments.

| Risk Tier | Score Cutoff | Segments | Share (%) | Total Length (km) |
| :--- | :---: | ---: | ---: | ---: |
| High | `>= 0.55` | 27 | 16.0 | 6.63 |
| Moderate | `0.30 to < 0.55` | 86 | 50.9 | 21.50 |
| Low | `< 0.30` | 56 | 33.1 | 14.00 |

Individual flag counts across the 169 segments:
- Vegetation growth (`>= 20%` pixels with `dNDVI > 0.10` or `dNDVI_p90 >= 0.15`): `50` segments.
- Tall canopy (`ETH 2020 >= 5 m` on `>= 25%` of pixels): `142` segments.
- Built-up probability increase (`dBuilt_p90 >= 0.05` or `dBuilt_max >= 0.10`): `25` segments.

Top 5 ranked segments:
- `#1 SEG_029` (`score 0.7774`, km `7.00`): high vegetation growth (`47.1%` pixels `> +0.10`), `100%` tall canopy (`mean 10.6 m`), `dBuilt_p90 +0.088`.
- `#2 SEG_115` (`score 0.7647`, km `28.50`): strong built-up signal (`dBuilt_p90 +0.215`, `max +0.316`) plus `60.6%` vegetation growth, lower canopy (`mean 2.2 m`).
- `#3 SEG_010` (`score 0.7550`, km `2.25`): `71.6%` vegetation growth (`p90 dNDVI +0.433`), `100%` tall canopy (`mean 11.0 m`), `dBuilt_max +0.081`.
- `#4 SEG_009` (`score 0.7132`, km `2.00`): `46.3%` vegetation growth (`p90 dNDVI +0.499`), `100%` tall canopy (`mean 11.1 m`).
- `#5 SEG_004` (`score 0.6979`, km `0.75`): `87.8%` vegetation growth (`p90 dNDVI +0.350`), `95.2%` tall canopy (`mean 6.6 m`).

## Validation Status (No Fabricated Metrics)

`outputs/validation_points_to_label.csv` and `.geojson` contain **120** stratified random points inside the RoW segments (`60` from High/Moderate: `12` High, `48` Moderate; `60` from Low; `97` unique segments, `seed=42`) with real point-level `dNDVI`, `canopy_height_m`, and `built_change` sampled from Earth Engine. The `human_label` (`encroachment_or_veg` / `clear`) and `notes` columns are intentionally blank. No precision, recall, or confusion matrix is reported until human labels are added; re-running the final evaluation cell in Section 8 computes those metrics automatically once populated.

## Key Limitations

- NDVI tracks spectral greenness, not conductor height, wire sag, or physical clearance.
- `ETH_GlobalCanopyHeight_2020_10m_v1` is a static 2020 snapshot and cannot capture post-2020 tree growth or felling directly.
- At 10 m resolution, a 52 m RoW spans ~5 pixels, so edge trees, roads, and bare soil mix inside single pixels.
- Dynamic World `built` probability increases can reflect bare soil or temporary staging rather than permanent structures.
- OpenStreetMap lines are community-mapped rather than survey-grade tower positions, and `name`/`ref`/`operator` tags are missing on this way.

## Repository Contents

- `transmission_corridor_monitoring.ipynb` — single self-contained workflow notebook (executed with static figures).
- `outputs/corridor_segments_ranked.csv` and `.geojson` — all 169 ranked segments with metrics, flags, and scores.
- `outputs/validation_points_to_label.csv` and `.geojson` — 120 blank stratified validation points.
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
