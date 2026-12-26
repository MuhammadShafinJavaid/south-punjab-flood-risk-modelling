# Research Methodology

**Project:** Geospatial and Hydrological Modelling of Flash Flood Risk in Data-Scarce Catchments of South Punjab, Pakistan  
**Study Area:** Vidor (Vidore) Hill Torrent, Dera Ghazi Khan District  
**Status:** Methodology design complete — pre-analysis (no datasets processed, no model outputs generated, and no validation claimed yet)  
**Last Updated:** December 2026

---

## 1. Workflow Overview

This project follows a five-stage, reproducible workflow built around open global geospatial datasets, Python/QGIS processing, and preliminary hydrological modelling:

1. **Data Acquisition & Preprocessing** — Gather raw satellite, terrain, land-cover, and soil inputs; standardize coordinate reference system (CRS) and clip to the study domain.
2. **Catchment Delineation & Terrain Morphometry** — Extract the Vidor watershed boundary, stream network, slope, elevation bands, and drainage parameters from a 30 m Digital Elevation Model (DEM).
3. **Precipitation Analysis & Rainfall–Runoff Modelling** — Characterize historical extreme storm events using satellite rainfall products and build an uncalibrated event-based rainfall–runoff setup (SCS-CN framework / HEC-HMS).
4. **Geospatial Flood Susceptibility Mapping** — Combine normalized terrain, hydrological, surface, and rainfall indicators across the catchment and piedmont fan into a transparent susceptibility index.
5. **Sensitivity, Uncertainty & Honest Evaluation** — Test how outputs shift under alternative inputs/assumptions and cross-check spatial patterns against documented historical evidence.

---

## 2. Planned Datasets

*All exact release versions, access URLs, spatial extents, and download dates will be logged in `data/raw/` metadata notes at the time of download.*

| Category | Candidate Dataset | Approximate Resolution | Intended Role | Key Limitation / Note |
| :--- | :--- | :--- | :--- | :--- |
| **Elevation (DEM)** | Copernicus GLO-30 *(primary)*; SRTM *(sensitivity check)* | 30 m | Watershed delineation, slope, stream network, morphometry, TWI | Vertical artifacts and gorge-channel errors can alter outlet snapping and fan routing. |
| **Sub-daily Precipitation** | **GPM IMERG V07/V07B** *(Final Run preferred for historical events)* | ~0.1° (~10 km), half-hourly | Event storm hyetographs, intensity–duration inspection, rainfall–runoff forcing | Coarse grid smooths localized orographic cloudbursts; verify early-record IR differences prior to June 2000 (R04). |
| **Daily Rainfall Context** | **CHIRPS v3** *(operational Jan 2025; note CHIRPS v2 retires after Dec 2026)* | ~0.05° (~5 km), daily | Multi-year rainfall climatology, extreme-day screening, spatial rainfall gradient | Daily aggregation cannot resolve sub-daily flash-flood peak timing; verify gauge-station bias in high relief (R05, R07). |
| **Land Use / Land Cover** | ESA WorldCover *(confirm latest release at download)* | 10 m | Curve Number (CN) assignment and surface-resistance context | Static snapshot; check alignment with target storm year. |
| **Soil Properties** | SoilGrids *(confirm version at download)* | 250 m | Derive Hydrologic Soil Group (HSG A–D) proxies from texture fractions | Global predictions lack site-specific bedrock/crust infiltration measurements in arid hills. |
| **Flood-Extent Cross-Check** | Sentinel-1 SAR / optical satellite imagery *(event-dependent)* | ~10–30 m | Qualitative spatial check of downstream inundation corridors | Depends on satellite overpass timing, short flash-flood duration, and cloud cover. |
| **Contextual Benchmarks** | JICA Vidore Archive (R09), Munir et al. (R01, R02), Saleem et al. (R03), Shafiq (R10) | Basin / report level | Independent comparison of area, morphology, and order-of-magnitude peak estimates | Historical/literature context only — **not** continuous gauge calibration data. |

---

## 3. Coordinate System & Catchment Boundary Protocol

- **Working projected CRS:** **WGS 84 / UTM Zone 42N (`EPSG:32642`)** — confirm during preprocessing that the full upper Sulaiman Range catchment lies within 66°E–72°E so area, length, and slope calculations remain metrically accurate.
- **DEM conditioning:** Apply depression filling or breaching consistently and record the exact algorithm, software version, and parameters.
- **Pour-point (outlet) transparency:** Document the exact geographic coordinates used to snap the outlet at the *Darrah* mountain gorge.
- **Boundary reconciliation (770 km² vs. 877 km²):** Following JICA archive notes (R09), explicitly verify whether the delineated boundary represents the **main Vidore catchment (~770 km²)** or the **combined catchment (~877 km²) including Zai and Dalana Nallahs**. Log both the delineated area and percentage difference relative to R09 before locking the final boundary.

---

## 4. Core Technical Methods & Governing Equations

### 4.1 Terrain & Morphometric Indicators
Compute core basin descriptors from the conditioned DEM in Python/QGIS:
- Basin area ($A$), perimeter ($P$), maximum/minimum/mean elevation, basin relief ($H$), drainage density ($D_d$), stream order, and slope distribution.
- **Topographic Wetness Index (TWI)** to characterize relative runoff-accumulation propensity:

$$\text{TWI} = \ln\left(\frac{a}{\tan\beta}\right)$$

where $a$ is the specific catchment area (upslope contributing area per unit contour width) and $\beta$ is the local slope angle in radians. *(Zero-slope cells must be handled with a documented minimum floor to avoid division-by-zero errors.)*

### 4.2 Preliminary Rainfall–Runoff Modelling (SCS-CN / HEC-HMS)
Because continuous stream-gauge hydrographs are unavailable, event-based runoff depth will be estimated using the **SCS Curve Number (SCS-CN)** method:

$$S = \frac{25400}{\text{CN}} - 254 \quad (\text{mm})$$

$$Q = \frac{(P - I_a)^2}{(P - I_a) + S} \quad \text{for } P > I_a, \quad \text{else } Q = 0$$

where $P$ is cumulative storm rainfall (mm), $S$ is potential maximum retention (mm), $\text{CN}$ is the composite area-weighted Curve Number (derived from LULC and HSG), and $I_a = \lambda S$ is initial abstraction.

- **Parameter transparency:** Standard initial abstraction ($\lambda = 0.20$) and antecedent runoff condition (ARC II) will serve as the baseline, paired with sensitivity checks varying $\lambda$ (e.g., $\lambda = 0.05$) and ARC (I / II / III) to reflect uncertainty in dry, rocky piedmont soils.
- **Timing & routing:** Hydrograph timing parameters (e.g., time of concentration $t_c$ and lag time $t_L$) will be estimated using documented empirical formulas appropriate for steep upland catchments, tested for sensitivity rather than assumed exact.
- **Optional hydraulic extension:** A 2D downstream routing step (e.g., HEC-RAS 2D across the *Pachad* fan) will only be attempted *after* hydrology, terrain quality, roughness (*Manning's n*), and boundary assumptions are verified.

### 4.3 Flood Susceptibility Index
Normalized terrain, hydrological, land-surface, and rainfall indicators (e.g., elevation, slope, TWI, drainage density, distance to active channels, LULC, HSG, and extreme rainfall metric) will be rescaled onto a common $[0, 1]$ range and combined via a transparent weighted linear combination:

$$\text{FSI} = \sum_{i=1}^{n} w_i \, x_i^{*}, \qquad \sum_{i=1}^{n} w_i = 1$$

where $x_i^{*}$ is the normalized $i$-th indicator and $w_i$ is its assigned weight. Weight selection (e.g., literature-informed equal-weight baseline vs. structured pairwise comparison / AHP) will be documented explicitly alongside a **weight-perturbation sensitivity test** to evaluate whether high-susceptibility zones remain stable.

---

## 5. Uncertainty, Sensitivity & Validation Boundaries

Standard continuous-hydrograph calibration statistics (such as NSE, KGE, or RMSE against observed discharge time series) **cannot be validly claimed** without gauged streamflow records. Instead, this study applies four transparent checks:

1. **DEM comparison:** Quantify differences in delineated catchment area, slope, and drainage network between Copernicus GLO-30 and SRTM.
2. **Rainfall product intercomparison:** Compare event totals and spatial patterns between GPM IMERG V07/V07B and CHIRPS v3 over the delineated basin.
3. **Parameter sensitivity:** Test how estimated runoff depth and peak magnitude respond to realistic variations in CN, ARC, and initial abstraction ($\lambda$).
4. **Qualitative / order-of-magnitude checks:** Compare mapped flood-prone corridors with documented flood reports or available Sentinel-1 SAR / optical imagery, and compare modelled peak estimates strictly as order-of-magnitude checks against historical/literature figures (R01–R03, R09, R10) — clearly distinguishing *plausibility checks* from *true gauge validation*.

---

## 6. Software & Reproducibility Plan

- **Primary stack:** Python (Jupyter Notebooks; standard geospatial/scientific libraries such as NumPy, Pandas, GeoPandas, Rasterio, Matplotlib), QGIS, and Google Earth Engine (where useful for large satellite-data clipping and export).
- **Hydrological modelling:** HEC-HMS (and optional HEC-RAS if downstream fan geometry/data warrant it).
- **Version control rules:** Commit scripts, notebooks, methodology updates, lightweight summary CSVs, and final figures. Keep raw multi-gigabyte rasters out of Git (document download scripts/links and `.gitignore` rules instead).

| Repository Path | Role in This Methodology |
| :--- | :--- |
| `data/raw/` | Metadata logs / download manifests for raw DEM, rainfall, LULC, and soil files (large binaries excluded from Git) |
| `data/processed/` | Clipped, reprojected study-area vectors/tables (e.g., final catchment boundary, summary CSVs) |
| `src/` | Reusable Python helper modules (terrain metrics, SCS-CN functions, plotting helpers) |
| `notebooks/01_data_processing.ipynb` | Stage 1 & Stage 2: DEM conditioning, catchment delineation, 770 vs. 877 km² check, morphometry |
| `notebooks/02_model_development.ipynb` | Stage 3: GPM IMERG / CHIRPS extraction, event screening, SCS-CN runoff sensitivity analysis |
| `notebooks/03_results_analysis.ipynb` | Stage 4 & Stage 5: Flood susceptibility index, weight-perturbation checks, final figures |
| `figures/` | Publication-style, high-resolution maps and charts (with north arrows, scale bars, CRS, data credits) |
| `results/` | Reproducible numeric output tables (CSV/JSON) generated directly from notebooks |
| `reports/` | Technical synthesis report documenting methodology, findings, limitations, and future work |
