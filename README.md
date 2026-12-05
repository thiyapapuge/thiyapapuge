<h1 align="center">Thiya Papuge</h1>

<p align="center">
  <b>Data Science & Machine Learning for Aerospace</b><br>
  Predictive maintenance · Earth observation · Robotics simulation
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/thiya-papuge-78598537a/"><img src="https://img.shields.io/badge/LinkedIn-Thiya%20Papuge-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:thiya.papuge@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-24292f?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I build data-driven projects that answer engineering and scientific questions, with a focus on aerospace and space applications. My work covers the full chain: auditing and preparing raw data, building and evaluating models, and turning the results into clear visualisations and interactive applications.

---

## Featured projects

### Planetary Analog Finder
**NASA Space Apps Challenge 2026 · Team Proteus 2 (4 members)** · [Repository](https://github.com/thiyapapuge/planetary-analog-finder)

Where on Earth looks most like Jezero crater, the landing site of NASA's Perseverance rover on Mars? We scanned the entire planet with satellite data to find the best terrestrial analogs for testing rovers, instruments and field procedures.

> **My contribution: I designed and built the entire web application.** A four-page Streamlit interface (about 4,000 lines of Python) that makes a planet-scale geospatial model understandable to a non-specialist audience:
> - **The model:** interactive world map with a before/after slider showing how each filter step narrows the search
> - **Top 100 sites:** ranked sites colour-coded by field status, with a detailed profile for each site
> - **Compare sites:** which site is best suited to which type of test
> - **Jezero vs. new sites:** side-by-side comparison with the Martian reference

<!-- Application screenshot: upload it as assets/mars-app.png, then delete this line and the "END" line below to show it
<p align="center">
  <img src="assets/mars-app.png" alt="Planetary Analog Finder application" width="100%">
</p>
END -->


<p align="center">
  <img src="assets/mars-sites-map.png" alt="4,553 candidate sites scanned worldwide" width="100%">
</p>

```mermaid
flowchart LR
    A["Every land pixel<br/>on Earth"] --> B["Climate filter<br/>temperature, aridity,<br/>vegetation, water"]
    B --> C["Terrain filter<br/>slope, local relief"]
    C --> D["Rock filter<br/>thermal emissivity"]
    D --> E["4,553 sites<br/>scored and ranked"]
    E --> F["Top 100<br/>clay & iron-oxide check"]
    F --> G["84 accessible<br/>field sites"]
```

**Data:** MODIS, TerraClimate, MERIT DEM, ASTER, Sentinel-2, JRC Surface Water, WDPA protected areas
**Stack:** Python · Streamlit · Folium · Plotly · Google Earth Engine (JavaScript)

---

### Turbofan Engine Remaining Useful Life Prediction
**NASA C-MAPSS FD002 · Team project (3 members)** · [Repository](https://github.com/thiyapapuge/machine-learning-engine-maintenance)

Predictive maintenance for aircraft engines: estimating how many flight cycles an engine has left before failure, from 21 sensor readings recorded across six different flight regimes.

> **My contribution: data analysis, data preparation and results visualisation.**
> - Audited data quality and the official train/test split (no leakage between engines, same population checked with statistical tests)
> - Identified that flight regimes were masking the degradation signal, and selected the informative sensors (dropped constant ones, assessed quantised ones)
> - Designed the target capping strategy and kept extreme values, which carry the failure signal
> - Produced the figures used to compare models and analyse prediction errors

<p align="center">
  <img src="assets/rul-condition-normalisation.png" alt="Raw sensor values jump between flight regimes; after per-regime normalisation the degradation trend appears" width="100%">
  <br><sub>Raw sensor readings jump between flight regimes (centre). After per-regime normalisation, the degradation trend becomes visible (right).</sub>
</p>

<p align="center">
  <img src="assets/rul-model-comparison.png" alt="Model comparison" width="80%">
</p>

| | Baseline (Ridge) | Best model (Gradient boosting) |
|---|:---:|:---:|
| Cross-validated RMSE | 23.1 cycles | **14.4 cycles (−38%)** |
| Test RMSE, official NASA test set | 20.9 cycles | **13.1 cycles** |

<details>
<summary><b>Prediction analysis on the test set</b></summary>
<br>
<p align="center">
  <img src="assets/rul-test-results.png" alt="Predicted vs true remaining useful life, and error by range" width="100%">
</p>
</details>

**Stack:** Python · scikit-learn · pandas · SciPy · Matplotlib · Seaborn · Jupyter

---

### Strix Digital Twin
**Autonomous drone simulation** · [Repository](https://github.com/thiyapapuge/strix_digital_twin)

Scripted autonomous mission of a quadcopter in a simulated forest, using the same PX4 autopilot software that runs on real drones.

```mermaid
flowchart LR
    L["Launcher script<br/>(Bash)"] --> S["PX4 autopilot (SITL)<br/>+ Gazebo forest world"]
    S <-->|"MAVLink · UDP 14540"| M["Mission script<br/>(Python, pymavlink)"]
    M --> T["Take-off<br/>to 15 m"] --> H["Hover"] --> D["Landing<br/>until touchdown confirmed"]
```

**Stack:** Python · PX4 · Gazebo · MAVLink · Bash · Linux

---

## Technical skills

| Area | Tools |
|---|---|
| Languages | Python, JavaScript, Bash |
| Data analysis & ML | pandas, NumPy, scikit-learn, SciPy, Jupyter |
| Data visualisation | Matplotlib, Seaborn, Plotly, Folium |
| Web applications | Streamlit, HTML/CSS |
| Geospatial | Google Earth Engine, satellite imagery (MODIS, Sentinel-2, ASTER) |
| Robotics & simulation | PX4, Gazebo, MAVLink |

## Areas of interest

Aerospace · Space exploration · Predictive maintenance · Remote sensing · Autonomous systems
