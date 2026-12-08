# Mayotte-Hydro_Socio-Data

Fetching, retreatment, consolidation, gap-filling, and spatial enrichment of hydrometeorological, hydrogeological, and hydrosedimentary time series for Mayotte to support socio-hydrological modeling.

---

## Repository Structure

```text
Mayotte-Hydro_Socio-Data/
├── data_raw/               # Raw exports from national & local portals (Météo-France, Hub'Eau, BRGM/LESELAM, GIS)
├── data_retreated/         # Cleaned single-network series, standardized dates/IDs, and GIS layers (EPSG:4471)
│   ├── GIS/                # Watershed boundaries (bassins_versants_mayotte.shp) & spatial layers
│   └── Series/             # Per-network daily series after initial format & unit cleaning
├── data_consolidated/      # Multi-network merged series on a unified daily calendar (observations only)
│   └── Series/             # *_consolidated_*.csv (values, daily source logs, metadata, statistical summaries)
└── data_gapfilled/         # Continuous 2000–2026 climate forcings & reconstructed streamflow series
    └── Series/             # *_gapfilled_*.csv (values, source logs, cross-validation metrics, summaries)