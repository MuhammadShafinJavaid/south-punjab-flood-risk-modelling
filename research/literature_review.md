# Literature Review Framework

**Project:** Geospatial and Hydrological Modelling of Flash Flood Risk in Data-Scarce Catchments of South Punjab, Pakistan  
**Study Area:** Vidor (Vidore) Hill Torrent, Dera Ghazi Khan District  
**Status:** Framework established — peer-reviewed citations, institutional reports, and baseline figures to be verified and logged below before analysis begins.  
**Last Updated:** December 2026

---

## 1. Review Scope & Search Strategy

This review establishes the hydrological context, satellite dataset trade-offs, modelling assumptions, and validation limitations required to build a reproducible preliminary flood-assessment framework for the Vidor Hill Torrent.

**Target sources:** Google Scholar, ScienceDirect, SpringerLink, MDPI, USGS/NASA/UCSB documentation, Pakistan Irrigation Department / PMD / NDMA / PDMA Punjab records, and institutional feasibility reports (e.g., JICA).

**Core search strings:**
- `"Vidor" OR "Vidore" "hill torrent" "Dera Ghazi Khan" flood`
- `"Sulaiman Range" "Rod-Kohi" hydrological modelling HEC-HMS`
- `"GPM IMERG" "CHIRPS" arid OR mountainous flash flood Pakistan`
- `data-scarce OR ungauged catchment flash flood susceptibility AHP OR GIS`

---

## 2. Theme 1: Sulaiman Range *Rod-Kohi* Hydrology & Vidor Baseline

- **Arid-piedmont paradox:** Upper Sulaiman Range catchments experience low annual rainfall delivered in short, high-intensity monsoon cloudbursts over steep, sparsely vegetated terrain, producing rapid flash floods across the *Pachad* plain followed by prolonged dry periods and acute freshwater scarcity.
- **System characteristics to verify from primary sources:**
  - Exact catchment area (preliminary baseline cited as ~770–877 km² / ~298 sq. mi — verify against official reports and independent DEM delineation).
  - Historical flood events, peak discharges, and design discharge baseline (preliminary figure ~83,000 cusecs — verify source, return period, and measurement method).
  - Outlet (*Darrah*) geometry, alluvial fan behavior, and downstream exposure (e.g., D.G. Khan Canal and settlements).
- **Pending citations:** `[VERIFY & CITE: JICA D.G. Khan hill torrent feasibility report]`, `[VERIFY & CITE: Published Vidor flood/hydraulic modelling studies]`, `[VERIFY & CITE: Regional Rod-Kohi / spate-irrigation literature]`.

---

## 3. Theme 2: Satellite Precipitation in Data-Scarce Arid Catchments

Because ground rain-gauge density is sparse across the Sulaiman Range, precipitation forcing is typically the largest single source of hydrological uncertainty. Sub-daily intensity matters critically for small-to-medium flash-flood catchments whose time of concentration is typically on the order of hours.

| Dataset Family | Typical Spatial / Temporal Resolution* | Primary Strength for Vidor | Key Limitation / Bias to Watch |
| :--- | :--- | :--- | :--- |
| **GPM IMERG** (NASA) | ~0.1° (~10 km), half-hourly | Captures short-duration storm intensity and sub-daily flood peaks. | Coarser grid can smooth localized orographic cloudbursts over steep gorges; check product run (Early / Late / Final). |
| **CHIRPS** (UCSB) | ~0.05° (~5 km), typically daily | Finer spatial detail and multi-decade record for climatology and extreme-event context. | Daily aggregation masks sub-daily peak intensity needed for flash-flood hydrograph timing. |

*\*Verify exact current product version, latency, and temporal coverage directly on NASA/UCSB portals before locking dataset inputs.*

- **Pending citations:** `[VERIFY & CITE: Satellite rainfall evaluation studies in Pakistan / arid mountainous basins]`, `[VERIFY & CITE: Official GPM IMERG & CHIRPS technical documentation]`.

---

## 4. Theme 3: Hydrological & Hydraulic Modelling in Ungauged Catchments

- **Terrain & DEM inputs:** Open 30 m DEMs (e.g., Copernicus GLO-30 vs. SRTM) govern watershed boundary delineation, slope, flow accumulation, and drainage density. Preprocessing choices (depression filling/breaching, outlet snapping at *Darrah*) directly affect derived area and morphometry and must be logged.
- **Rainfall–runoff modelling (HEC-HMS / SCS-CN family):** Widely applied in data-scarce catchments because parameters can be approximated from global land-cover (e.g., ESA WorldCover) and soil datasets (e.g., SoilGrids) when local rating curves are absent. Major risk: **equifinality and uncalibrated Curve Number (CN) assumptions**, especially regarding antecedent moisture conditions in arid rocky soils.
- **Hydraulic routing (optional extension):** HEC-RAS 2D studies reported for hill torrents illustrate downstream fan propagation, though results are highly sensitive to DEM vertical errors, roughness assumptions (*Manning's n*), and breaching/diversion behavior—so any hydraulic step should follow verified boundary and geometry checks.
- **Pending citations:** `[VERIFY & CITE: HEC-HMS / SCS-CN applications in Sulaiman Range or comparable arid catchments]`, `[VERIFY & CITE: DEM resolution impact on flash-flood delineation studies]`, `[VERIFY & CITE: Peer-reviewed Vidor 2D hydraulic modelling benchmark]`.

---

## 5. Theme 4: Flood Susceptibility Mapping & Honest Validation

- **Geospatial susceptibility indicators:** Commonly combined terrain and surface indicators include elevation, slope, Topographic Wetness Index (TWI), drainage density, distance to drainage channels, land use/land cover (LULC), soil hydrological group, and rainfall extremes.
- **Transparent validation under data scarcity:** In ungauged catchments, standard continuous-flow metrics (e.g., NSE/KGE against gauged hydrographs) cannot be claimed without observed discharge series. Defensible alternatives include:
  - Cross-checking mapped flood-prone corridors against historical event reports and satellite-derived inundation footprints (e.g., Sentinel-1 SAR / optical imagery where event dates and cloud cover permit).
  - Parameter and input sensitivity analysis (e.g., comparing DEMs, precipitation products, and CN assumptions).
  - Comparing modelled peak magnitudes order-of-magnitude against documented historical/design estimates while explicitly stating calibration limits.
- **Pending citations:** `[VERIFY & CITE: Flood susceptibility indicator weighting methods (e.g., AHP / GIS-MCDA) and critique]`, `[VERIFY & CITE: Remote-sensing flood extent verification studies in South Punjab]`.

---

## 6. Research Gaps Guiding This Project

1. **Reproducibility gap:** Many regional assessments report final hazard maps or peak values without publishing open scripts, DEM preprocessing choices, outlet coordinates, or parameter tables.
2. **Temporal-vs-spatial rainfall mismatch:** Studies frequently rely on a single precipitation product without explicitly documenting how spatial smoothing vs. daily aggregation alters flash-flood interpretation.
3. **Over-stated validation:** Ungauged-catchment workflows require honest separation between *preliminary modelled outputs*, *sensitivity checks*, and *true gauge-calibrated validation*.

---

## 7. Reference Verification Log

*Only sources checked against search/publisher metadata are logged below. Open each DOI/URL to confirm full text details before citing specific numbers in analysis or reports.*

| ID | Author(s) / Organization | Year | Title | Venue / Source | DOI / URL | Key Relevance to Vidor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R01 | Munir, B. A., & Iqbal, J. | 2016 | Flash flood water management practices in Dera Ghazi Khan City (Pakistan): a remote sensing and GIS prospective | *Natural Hazards*, 81(2), 1303–1321 | https://doi.org/10.1007/s11069-015-2136-5 | Directly studies Wador (Vidor) hill torrent (30 m ASTER DEM, 5th-order stream, SWMM + Runoff Curve Number + dam suitability + channelization to D.G. Khan Canal). |
| R02 | Munir, B. A., Ahmad, S. R., & Hafeez, S. | 2020 (online Dec 2019) | Integrated Hazard Modeling for Simulating Torrential Stream Response to Flash Flood Events | *ISPRS Int. J. Geo-Inf.*, 9(1), 1 | https://doi.org/10.3390/ijgi9010001 | Directly models Vidor/Wadore hill torrent using hydrological + 2D hydraulic modelling — key methodological benchmark. |
| R03 | Saleem, M., Arfan, M., Ansari, K., & Hassan, D. | 2023 | Analyzing the Impact of Ungauged Hill Torrents on the Riverine Floods of the River Indus: A Case Study of Koh E Suleiman Mountains in the DG Khan and Rajanpur Districts of Pakistan | *Resources*, 12(2), 26 | https://doi.org/10.3390/resources12020026 | Covers 13 ungauged D.G. Khan/Rajanpur hill torrents (including Vidor) using HEC-HMS + SCS-CN loss method in post-2022 context. |
| R04 | NASA Global Precipitation Measurement (GPM) Mission | 2023–2026 | IMERG V07 Technical Documentation, Release Notes & ATBD (ATBD updated Aug 2026) | NASA GPM Official Portal | https://gpm.nasa.gov/taxonomy/term/1357 | Authoritative specs for **GPM IMERG V07/V07B** (0.1° half-hourly; supersedes V06 & TMPA; extended back to Jan 1998 — note IR differences pre-Jun 2000). |
| R05 | Funk, C., et al.; UCSB Climate Hazards Center | 2015 / 2025–2026 | *The climate hazards infrared precipitation with stations—a new environmental record for monitoring extremes* + CHIRPS v3 Operational Notice | *Scientific Data*, 2, 150066; UCSB CHC | https://doi.org/10.1038/sdata.2015.66 and https://www.chc.ucsb.edu/data/chirps | Core CHIRPS paper (0.05°). **2026 update:** CHIRPS v2 ends after Dec 2026; use **CHIRPS v3** (operational Jan 2025, 60°S–60°N). |
| R06 | Arshad, M., et al. | 2021 | Evaluation of GPM-IMERG and TRMM-3B42 precipitation products over Pakistan | *Atmospheric Research*, 249, 105341 | https://doi.org/10.1016/j.atmosres.2020.105341 | Evaluates GPM-IMERG rainfall performance across Pakistan — basis for discussing satellite rainfall uncertainty. |
| R07 | Nawaz, M., Iqbal, M. F., & Mahmood, I. | 2021 | Validation of CHIRPS satellite-based precipitation dataset over Pakistan | *Atmospheric Research*, 248, 105289 | https://doi.org/10.1016/j.atmosres.2020.105289 | Validates CHIRPS over Pakistan; notes v2.0 excluded Pakistani ground gauges and highlights stronger reliability in low-to-medium elevation data-scarce areas than high relief. |
| R08 | Munir, B. A., Ahmad, S. R., & Rehan, R. | 2021 | Torrential Flood Water Management: Rainwater Harvesting through Relation Based Dam Suitability Analysis and Quantification of Erosion Potential | *ISPRS Int. J. Geo-Inf.*, 10(1), 27 | https://doi.org/10.3390/ijgi10010027 | GIS indicator-weighting study on nearby Sanghar hill torrent (lists Vidor among 13 major torrents); useful reference for terrain-indicator selection. |
| R09 | Japan International Cooperation Agency (JICA) | Early 1990s *(confirm exact year on cover)* | D.G. Khan Hill Torrents Feasibility Study — Regional & Vidore Hill Torrent Chapters (`11015153` archive series) | Official JICA Report Archive | https://openjicareport.jica.go.jp/pdf/11015153_03.pdf (and `11015153_02.pdf`) | Primary baseline for Vidore: distinguishes **770 km²** main catchment vs. **877 km²** including Zai & Dalana Nallahs; notes 19,345 ha piedmont plain, 1975-era gauges, and est. Aug 1975 peak of 1,560 cms at *darrah*. |
| R10 | Shafiq, C. M. | *[Confirm session year on PDF]* | Hill Torrent Management Initiatives in Southern Part of Punjab: An Overview, Impact Analysis & Way Forward | Pakistan Engineering Congress, 72nd Annual Session | https://pecongress.org.pk/images/upload/books/15-Ch.%20Muhammad%20Shafiq.pdf | Regional *Rod-Kohi* overview citing `Q = 83,000 Cs` alongside Vidore/Pishi proposed dam context (open PDF to verify exact table/return period before citing quantitatively). |
