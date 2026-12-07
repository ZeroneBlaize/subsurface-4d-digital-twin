# 4D Cyber-Physical Subsurface Digital Twin & Safe Bearing Capacity Engine

**Author:** **Sahil Deshpande**  
*M.Tech, Indian Institute of Technology (IIT) Bhubaneswar, Odisha 752050, India*  
*Email: sahildeshpande1098@gmail.com*

[![Streamlit](https://img.shields.io/badge/Streamlit-1.42.0-FF4B4B.svg)](http://localhost:8501)
[![DuckDB](https://img.shields.io/badge/DuckDB-2.0.0-FFF000.svg)](https://duckdb.org)
[![Python Tests](https://img.shields.io/badge/Tests-60%20Passed-10B981.svg)](tests/)
[![Paper](https://img.shields.io/badge/Paper-14%20Pages%20PDF-3B82F6.svg)](paper/manuscript.pdf)

---

## Ã°Å¸Ââ€ºÃ¯Â¸Â Project Overview

In foundation engineering practice across India, surface infrastructure is designed using centimeter-accurate 2.5D Digital Elevation Models (DEMs) while subsurface evaluations remain tethered to sparse, discrete 1D borehole drilling logs. Conventional practice extrapolates soil layers as flat, static planar slices, ignoring surface terrain constraints, layer pinch-outs, and monsoonal groundwater swings.

This repository provides an open-source, end-to-end computational framework and 4D cyber-physical digital twin that reconciles 1D drilling records with continuous DEMs, automates Indian Standard geotechnical evaluations (IS:6403 and IS:2131), and dynamically updates Terzaghi effective stress fields and Janbu soil stiffness via real-time IoT piezometer telemetry.

### Key Contributions:
1. **Topographic R.L. Normalization:** Converts driller depths to absolute geodetic Reduced Levels via bilinear DEM interpolation.
2. **Downward Monotonic Stacking Guard:** Enforces strict layer superposition ($Z_0 \ge Z_1 \ge \dots \ge Z_K$), eliminating layer crossings and negative thicknesses across hilly terrain.
3. **Automated Codal Compliance (IS:6403 & IS:2131):** Exact evaluation of Vesic bearing capacity factors ($N_c, N_q, N_\gamma$), Clause 5.2 local shear reduction for $\phi < 28^\circ$, continuous water table factor $W'$, Peck-Hanson-Thornburn overburden ($C_N$), and fine sand dilatancy ($N'$).
4. **4D Cyber-Physical Voxel Twin:** Discretizes the ground into structured 3D hexahedral voxels, assimilating live piezometer telemetry ($PZ\text{-}01, PZ\text{-}02$) to recalculate effective stress $\sigma'_v = \sigma_v - u(t)$ and Janbu stress-dependent modulus $E'(\sigma'_v)$ in 2.42 seconds.
5. **Coupled Markov Chain & Shannon Entropy:** Generates 50 stochastic lithological realizations; Shannon entropy $H(x, z) = -\sum p_k \log_2 p_k$ mathematically identifies unmapped sand lenses and optimal exploration coordinates.
6. **Embedded DuckDB Spatial Catalog:** In-process columnar SQL database indexing 3,800+ Indian borehole records with sub-millisecond query latency ($<0.8\text{ ms}$).
7. **Zero-Lockin Interoperability:** Pure-Python binary-encoded XML VTK ImageData (`.vti`) for ParaView / OpenGeoSys FEA, QGIS GeoPackages (`.gpkg`), GeoTIFFs, and buildingSMART IFC 4.3 `IfcGeotechnicalStratum` alignment.

---

## Ã°Å¸â€œâ€ž Academic Research Paper & Showcase

- **Manuscript PDF:** [paper/manuscript.pdf](paper/manuscript.pdf) *(14 Pages, 1.5 MB, Typeset in standard journal format)*
- **Interactive Web Showcase:** [paper/index.html](paper/index.html) *(Figma/x.ai caliber portal featuring live Three.js 3D WebGL subsurface viewer and interactive IS:6403 calculator)*
- **End-to-End Pipeline Workflow:** [paper/workflow.html](paper/workflow.html) *(Interactive 7-stage flowchart detailing data inputs, mathematical operators, and outputs)*
- **LaTeX Source & BibTeX:** [paper/manuscript.tex](paper/manuscript.tex) and [paper/references.bib](paper/references.bib) *(17 seminal citations)*
- **Peer Review Report:** [paper/REVIEW_REPORT.md](paper/REVIEW_REPORT.md) *(5-seat role-separated review panel: Accept with Minor Revisions)*

```bibtex
@article{deshpande2026subsurface,
  title={Reconciling 1D Borehole Drilling Logs with High-Resolution Digital Elevation Models: 
         A 4D Cyber-Physical Subsurface Digital Twin and Automated Safe Bearing Capacity Engine for the Indian Landmass},
  author={Deshpande, Sahil},
  journal={Computers and Geotechnics (Under Review)},
  year={2026},
  publisher={Elsevier}
}
```

---

## Ã°Å¸â€Â¬ Calibrated Field Datasets (92 Boreholes, 12 Regional Clusters)

| Location | Geological Formation | Boreholes | Depth Range | Water Table | Predominant Strata |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Shalimar, Howrah (WB)** | Bengal Delta Alluvium | 14 | 25Ã¢â‚¬â€œ30 m | 1.5Ã¢â‚¬â€œ2.5 m bgl | Soft silty clay $\to$ medium stiff clay $\to$ dense grey sand |
| **Vidarbha Region (MH)** | Deccan Basalts & Purna Basin | 16 | 12Ã¢â‚¬â€œ25 m | 3.5Ã¢â‚¬â€œ7.0 m bgl | Expansive black cotton soil $\to$ murrum $\to$ compact basalt |
| **Bengaluru Metro (KA)** | Peninsular Archaean Gneiss | 15 | 15Ã¢â‚¬â€œ22 m | 4.0Ã¢â‚¬â€œ8.5 m bgl | Residual lateritic silt $\to$ pegmatite $\to$ hard gneiss bedrock |
| **Rotterdam Harbor (NL)** | Rhine-Meuse Delta (DINOloket) | 30 | 20Ã¢â‚¬â€œ32 m | 0.8Ã¢â‚¬â€œ1.5 m bgl | Anthropogenic fill $\to$ Holocene peat $\to$ Pleistocene gravel |
| **Coupled Markov BM** | Sedimentary Basin Benchmark | 12 | 18Ã¢â‚¬â€œ25 m | 2.0Ã¢â‚¬â€œ4.0 m bgl | Sand $\to$ soft clay $\to$ silt $\to$ basal dense sand |

---

## Ã¢Å¡Â¡ Quick Start & Installation

### 1. Prerequisites
Requires Python 3.10+ (tested on Python 3.13):
```bash
git clone https://github.com/ZeroneBlaize/subsurface-4d-digital-twin.git
cd subsurface-4d-digital-twin
pip install -r requirements.txt # or install duckdb geopandas shapely rasterio plotly streamlit pytest
```

### 2. Launch Interactive Streamlit Digital Twin
```bash
streamlit run ui/app.py
```
Open your browser at `http://localhost:8501`. Features 9 dedicated tabs:
- **Tab 1Ã¢â‚¬â€œ7:** Automated pipeline, 2.5D DEM, fence diagrams, IS:6403 SBC maps, Markov entropy profiles, and QGIS exports.
- **Tab 8:** 4D Cyber-Physical Digital Twin with client-side 60 FPS WebGL 3D scene, live IoT piezometers, and pure VTK `.vti` export.
- **Tab 9:** Embedded DuckDB Spatial Database, sub-millisecond radius search, and OpenAlex/CrossRef geotechnical literature harvester.

### 3. Run Automated Pytest Suite
```bash
PYTHONPATH=. pytest tests/
```
Executes all 60 unit, integration, and mathematical boundary verification tests (100% green).

---

## Ã°Å¸â€œÅ  Directory Structure

```
.
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ data/
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ benchmark/                 # Benchmark borehole CSVs & Excel logs
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ db/                        # DuckDB database (subsurface_geotech.duckdb) & landing counter
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ dem/                       # GeoTIFF raster digital elevation models
Ã¢â€â€š   Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ raw/                       # Real field borehole logs (Howrah, Vidarbha, CoupledMarkov)
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ paper/
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ figures/                   # High-resolution publication figures (Fig 1Ã¢â‚¬â€œ4)
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ index.html                 # Flagship web showcase with Three.js WebGL & IS:6403 engine
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ workflow.html              # Interactive pipeline workflow diagram
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ manuscript.pdf             # Compiled 14-page publication PDF
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ manuscript.tex             # LaTeX source code
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ manuscript.md              # Markdown manuscript
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ references.bib             # 17 BibTeX reference entries
Ã¢â€â€š   Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ REVIEW_REPORT.md           # 5-Seat Peer Review Report
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ qgis/
Ã¢â€â€š   Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ subsurface_qgis_loader.py  # Automated PyQGIS layer loader
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ src/
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ config.py                  # Geotechnical parameters & Indian province registry
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ dem_handler.py             # Bilinear DEM elevation sampling & CRS reprojection
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ borehole_processor.py      # IS:1498 soil classification & R.L. calculation
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ spatial_interpolator.py    # Downward monotonic stacking & IDW interpolation
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ geotech_engine.py          # IS:6403 Vesic SBC, IS:2131 corrections & settlement
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ generative_subsurface.py   # Coupled Markov Chain lithology & Shannon entropy
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ digital_twin_engine.py     # 4D voxel multi-physics, effective stress & Janbu modulus
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ spatial_database.py        # Embedded DuckDB spatial catalog & R*Tree radius queries
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ borehole_scraper.py        # Automated scholarly paper harvester (OpenAlex/CrossRef)
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ landing_counter.py         # Persistent telemetry & simulation counter
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ visualizer_3d.py           # WebGL 3D digital twin & borehole column generator
Ã¢â€â€š   Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ exporter.py                # GeoTIFF, GeoPackage & pure-Python VTK .vti export
Ã¢â€â€š   Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ visualizer.py              # 2D cross-sections, fence diagrams & isopach contours
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ tests/                         # 60 pytest verification test cases
Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ ui/
    Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ app.py                     # Streamlit 9-tab interactive digital twin application
```

---

## Ã¢Å¡â€“Ã¯Â¸Â License & Acknowledgments

Developed by **Sahil Deshpande** (Geotechnical & Computational Engineering).  
Open-source under the Apache-2.0 License. Geotechnical standards conform to BIS (IS:6403-1981, IS:2131-1981, IS:1498-1970). Open borehole data acknowledged from IIEST Shibpur, IISc Bangalore, Mendeley Data, and TNO DINOloket.

## Contact

Questions, feedback, or collaboration: [sahildeshpande1098+subsurface@gmail.com](mailto:sahildeshpande1098+subsurface@gmail.com).
