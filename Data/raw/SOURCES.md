# Sources

This project combines OpenStreetMap-derived pipeline features with administrative boundary layers and Esri basemaps for visualization.

## Data sources

- **OpenStreetMap (OSM)**
  - Pipeline linework was derived from OpenStreetMap data (e.g., `texas.osm.pbf` / OSM extracts) and filtered to pipeline-related features (e.g., `man_made=pipeline` where applicable).
  - Attribution required: © OpenStreetMap contributors.

- **U.S. Census Bureau – Cartographic Boundary Files**
  - State and county boundaries (example filenames observed in the project workspace):
    - `cb_2018_us_state_5m.*`
    - `cb_2018_us_county_5m.*`

- **Esri basemaps**
  - Used for map context (e.g., World Topographic Map / World Hillshade) inside ArcGIS Pro.
  - When exporting maps, keep the built‑in Esri attribution text visible.

## Software / tools

- **ArcGIS Pro**
  - Core geoprocessing used in this workflow (examples):
    - Project (reprojection)
    - Clip (Pairwise Clip)
    - Add Field / Calculate Geometry (length field `len_km`)
    - Select By Attributes
    - Export Features / Copy Features
    - Add Spatial Index
    - Check Geometry (and optional Repair Geometry)

## Notes on licensing / redistribution

- You can include **derived outputs** (your QC shapefiles, your exported PNG/PDF maps, your summary tables) in GitHub.
- Avoid committing very large raw extracts (like `texas.osm.pbf`) unless you use Git LFS or provide a download link instead.
- If you include any third-party datasets directly, include their license/attribution requirements in your README (or keep only links to the original sources).
