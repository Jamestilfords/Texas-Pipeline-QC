# Texas Pipeline QC (ArcGIS Pro)

ArcGIS Pro project that QA/QC’s a Texas pipeline layer and produces final website‑ready maps.

## Outputs
- **PNG (website embeds):** `exports/png/`
- **Vector PDF (download/print):** `exports/pdf/`

## QC layers and counts
All QC layers are derived from `pipelines_tx_clipped` (pipelines clipped to the Texas state boundary) and length (`len_km`) computed in an equal‑area projection.

| QC layer | Definition | Count |
|---|---|---:|
| `QC_missing_name` | `name` is NULL or empty | 12,292 |
| `QC_missing_substance` | `substance` is NULL or empty | 2,981 |
| `QC_length_outliers` | top 500 by `len_km` | 500 |
| Geometry check | invalid geometries | 0 |

### Length stats (km)
- **Missing name:** sum 53,653.3827 | mean 4.3649 | max 335.1467
- **Missing substance:** sum 25,772.6980 | mean 8.6457 | max 335.1467
- **Length outliers:** sum 34,609.3189 | mean 69.2186 | max 370.0875

## Data notes
- Raw OSM PBF extracts are intentionally **not included** (too large). If you need the raw extract, download it separately and regenerate the GeoPackage.
- Basemap imagery/labels are for visualization only and are subject to the basemap provider’s terms.

## How to reproduce (high level)
1. Load pipeline data and Texas boundary.
2. Project pipelines to an equal‑area/equidistant coordinate system.
3. Clip pipelines to Texas.
4. Add `len_km` (Double) and calculate length in kilometers.
5. QC selections:
   - Missing `name`
   - Missing `substance`
   - Top 500 longest segments
6. Export each QC selection as its own layer.
7. Run **Check Geometry** (and Repair if needed).
8. Export final maps to PNG (embed) + PDF (vector download).

## Suggested citation / attribution
Include appropriate attribution for your basemap and data sources in exported maps.
