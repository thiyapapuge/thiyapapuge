Thiya Papuge

Data Science · Machine Learning · Earth Observation · Robotics Simulation

I build data-driven projects that answer engineering and scientific questions, with a focus on aerospace and space applications: predictive maintenance for aircraft engines, satellite-based site selection for planetary science, and autonomous drone simulation.

Featured projects
Planetary Analog Finder

NASA Space Apps Challenge 2026 · Team project

Where on Earth looks most like Jezero crater on Mars?

Planet-wide model in Google Earth Engine: climate, terrain and rock filters applied to every pixel, aggregated into 0.25° cells, with 4,553 candidate sites scored and ranked
Multi-source satellite data: MODIS, TerraClimate, MERIT DEM, ASTER and Sentinel-2 (surface temperature, aridity, vegetation, slope, clay and iron-oxide signatures)
Field feasibility assessment for the top 100 sites: travel time to the nearest city, disputed territories, protected areas
Interactive Streamlit application with a world map, step-by-step model visualisation and detailed site profiles

Stack: Python, Streamlit, Folium, Plotly, Google Earth Engine (JavaScript)

Turbofan Engine Remaining Useful Life Prediction

NASA C-MAPSS FD002 · Team project

Predictive maintenance: estimating how many flight cycles an engine has left before failure.

Sensor normalisation per operating regime (KMeans on six flight conditions), built into a scikit-learn pipeline to prevent data leakage
Engine-grouped cross-validation (GroupKFold) and a single final evaluation on the official NASA test set (259 engines)
Rolling-window history features benchmarked across linear and non-linear models
Cross-validated RMSE reduced from 23.1 to 14.4 cycles (−38%) with gradient boosting; test RMSE of 13.1 cycles

Stack: Python, scikit-learn, pandas, SciPy, Jupyter

Strix Digital Twin

Autonomous drone simulation

Scripted autonomous mission of a quadcopter in a simulated forest environment.

PX4 autopilot in software-in-the-loop (SITL) mode with an x500 airframe in Gazebo
Mission control in Python over MAVLink: take-off to 15 m, hover, and landing until touchdown is confirmed by PX4
Single-command launcher that starts the simulation, runs the mission and shuts down cleanly

Stack: Python, PX4, Gazebo, MAVLink, Bash, Linux

Technical skills
Area	Tools
Languages	Python, JavaScript, Bash
Data science & ML	pandas, NumPy, scikit-learn, SciPy, Matplotlib, Seaborn, Jupyter
Geospatial	Google Earth Engine, Folium, satellite imagery (MODIS, Sentinel-2, ASTER)
Applications & visualisation	Streamlit, Plotly
Robotics & simulation	PX4, Gazebo, MAVLink
Areas of interest

Aerospace · Space exploration · Predictive maintenance · Remote sensing · Autonomous systems

Contact
LinkedIn: https://www.linkedin.com/in/thiya-papuge-78598537a/
Email: thiya.papuge@gmail.com
