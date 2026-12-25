# safEvac — Flood Research Website & Civilian Evacuation App (`v0.5.0`)

**Live Civilian App (Vercel Production):** https://safevac-ui.vercel.app/?mode=app  
**Live Research & Simulation Website:** https://safevac-ui.vercel.app/  
**Repository:** https://github.com/Sharadhi18/SafEvac_app

`SafEvac_app` hosts both the **Civilian Mobile & Desktop App** (`main` branch, Android APK `v0.5.0` / `versionCode = 5`) and the **Research & Simulation Website** (`website` branch, FastAPI + React/Vite + MapLibre GL JS + MongoDB).

---

## 1. Civilian Flood Evacuation App (`?mode=app`, `v0.5.0`)
- **Liquid Glass Mobile-First UI:** Translucent frosted glass header, circular quick-action buttons (GPS recenter, Flood Alert bell, Voice toggle), and an expandable Liquid Glass bottom sheet.
- **Dual Map Viewpoints (`Top` & `3D`):** Both **Top** (Esri World Imagery satellite + OpenFreeMap roads/labels) and tilted **3D** (extruded OpenStreetMap buildings) toggles built directly into the bottom sheet alongside **Optimised Route** and **Weather**.
- **Always-On Device GPS & Free Map Browsing:** Uses Android WebView geolocation (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`) and browser GPS without camera snap-back, supporting both live emergency evacuation and nationwide flood-zone inspection for property buyers.
- **Optimised Shelter Routing & Destination Picker:** Highlights the top **`★ Optimised`** OpenStreetMap shelter (hospitals, schools, colleges, universities, relief shelters, civic halls) and lets users switch among ranked `#1 / #2 / #3` dry destinations.
- **Talking Pixel Medic Guide Character:** Pastel-pink pixel medic sprite with no `"you are here"` text clutter; speaks evacuation directions in a companion voice with a floating Liquid Glass speech bubble and tap-to-speak repeat.
- **Live Weather Broadcast & Flood Alert Mode:** Connects live Open-Meteo rainfall telemetry to Flood Alert mode and a rainfall-based **Safer Vehicle Advisor**.
- **Android & Desktop Packaging:** Android WebView wrapper (`android/`, API 35) and Windows standalone desktop launcher (`safEvac.exe`).

---

## 2. Research & Simulation Website (`/`)
- **Interactive Spatial Map:** Dual Top/3D views plus **Assam**, **India**, and **World** camera presets and a 14-zone India flood corridor selector.
- **Georeferenced JRC CEMS-GloFAS RP100 Flood Layer:** Preprocessed from 10 India GeoTIFF tiles (`backend/data_pipeline/prepare_glofas_assam.py`, 33 mappable Assam gauge stations); Red = high depth (≥ 3 m), Amber = lower depth (< 3 m), Green = no flooding mapped in RP100.
- **Historical Assam ML Dashboard & Scenario Lab:** Four offline logistic-regression classifiers (`D+1` / `D+2`, warning / danger) trained on 91,623 historical station-day rows, frozen-test backtesting, Model Performance, Model Features, and Scenario Lab CSV upload/validation.
- **Route Movement Simulation:** Animates step-by-step travel along hazard-deflecting green evacuation routes with on-map and spoken turn-by-turn guidance.

---

## Local Development & Android Build

Start MongoDB (`127.0.0.1:27017`), then launch the FastAPI backend (`8010`) and Vite frontend (`5175`):

```powershell
# Backend API (port 8010)
cd backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8010

# Frontend Website (port 5175, proxies /api -> 8010)
cd frontend
npm install
npm run dev -- --port 5175 --strictPort
```

Build and test the Android debug APK from `android/`:

```powershell
cd android
$env:JAVA_HOME = 'C:\Program Files\Android\Android Studio\jbr'
.\gradlew.bat assembleDebug testDebugUnitTest --no-daemon
```

For local emulator testing against local dev servers instead of Vercel:

```powershell
adb reverse tcp:8010 tcp:8010
adb reverse tcp:5175 tcp:5175
```

---

## Important Limitations & Disclaimers
- **Demo Evacuation Guidance:** All evacuation routes are explicitly labeled **`demo, not official evacuation guidance`**.
- **No Live Gauge Feed:** The Assam river-stage models are retrospective research artifacts; no live river gauge feed or operational forecast is connected.
- **RP100 Interpretation:** Red = high modelled depth (≥ 3 m), Amber = lower modelled depth (< 3 m), Green = no flooding mapped in the 100-year modelled scenario *(never guaranteed safety)*.
- **Git-Ignored Local Files:** `.env`, `data/historical/raw/`, `work/`, and compiled `.apk` binaries are excluded from version control.

---

## Legacy Local Flood Simulation Engine (Python / NumPy / QGIS)

Local, backend-first flood simulation demonstrator. The simulation engine uses ordinary Python, NumPy and Pillow; it does not import or require QGIS. The one-command demo optionally creates and opens a QGIS desktop project after the backend run.

## Run the demo

From the repository root in PowerShell:

```powershell
.\run_flood_demo.ps1
```

This runs a 60-minute, 60 mm/hr rainfall scenario, writes outputs into a new immutable `outputs/flood_demo/run_<timestamp>/` folder, prepares its `flood_simulation.qgz`, and opens that exact project in installed QGIS. The launcher verifies the path and layer validity from inside QGIS and writes launch logs in the run folder. The current fixture is a **synthetic, non-geographic closed bowl** and does not represent Chalakudy or another real catchment.

The wrapper uses `backend/.venv-flood` when present. On a machine with local NumPy and Pillow already installed, create it with `python -m venv --system-site-packages backend/.venv-flood`. On a network-enabled machine, install the declared minimal simulation dependencies with `backend/.venv-flood/Scripts/python.exe -m pip install -e "backend[simulation]"`. This environment could not resolve PyPI, so it reused the available local NumPy/Pillow packages instead.

Adjust rain and duration:

```powershell
.\run_flood_demo.ps1 -RainMmHr 90 -RainMinutes 30 -DurationMinutes 45
```

Run the backend alone (QGIS need not be open or installed):

```powershell
python backend/run_flood_demo.py --rain-mm-hr 60 --rain-minutes 45 --duration-minutes 60
```

## Run a hypothetical weather scenario

The separate scenario command connects the existing dummy weather presets to the existing NumPy solver without changing the original demo workflow:

```powershell
python backend/run_hypothetical_scenario.py --scenario moderate
```

Available presets are `moderate`, `heavy`, and `extreme`. Custom inputs must be labeled explicitly:

```powershell
python backend/run_hypothetical_scenario.py --scenario custom `
  --rainfall-rate-mm-hr 30 --duration-hours 0.5 `
  --temperature-c 25 --relative-humidity-pct 60
```

Each run is written to a new `outputs/hypothetical_scenarios/run_<timestamp>_<id>/` folder. It contains the same terrain/depth/extent/risk GeoTIFF products and GIF as the demo, plus `scenario.json` with the synthetic provenance and model assumptions. The raster grid is a **synthetic, non-geographic bowl**; it does not represent Chalakudy. Temperature and humidity are retained as contextual fields but do not enter the current solver. The selected solver remains an unvalidated candidate. The command does not fetch observations or forecasts, call the API/database, or launch QGIS. The rasters can be opened in QGIS, or a project can be generated separately with the QGIS utility described below.

## Run the current hydraulic benchmark checks

```powershell
backend/.venv-flood/Scripts/python.exe backend/run_hydraulic_benchmarks.py --grid-sizes 16 32 64
```

The command writes a new, timestamped JSON report under `outputs/hydraulic_benchmarks/`; it refuses to overwrite an existing report. It checks analytical uniform rainfall on flat terrain, a manufactured still-water plane, and a qualitative downhill-routing diagnostic. It records environment/configuration metadata and explicitly marks open-outlet drainage and published flood-wave comparison as unsupported by the current NumPy solver. These manufactured checks are not a published benchmark, cross-engine comparison, Chalakudy simulation, or real-world validation.

To run a real single-band GeoTIFF DEM:

```powershell
python backend/run_flood_demo.py --dem C:\path\to\projected_dem.tif --output-dir outputs/my_run --cell-size-m 10
```

The current raster reader accepts square-cell, single-band GeoTIFFs with pixel-scale/tiepoint georeferencing and no NoData cells. Use a projected metre CRS; geographic-degree rasters and rotated grids are rejected/unsupported. Do not interpret the built-in synthetic raster as a location.

## QGIS project

The wrapper opens the latest `outputs/flood_demo/run_<timestamp>/flood_simulation.qgz` automatically. It loads terrain, maximum depth, extent, preliminary risk, and each saved time step. Maximum depth and terrain are visible initially; switch time layers in the Layers panel. The risk layer is scenario-dependent. The synthetic fixture uses local engineering coordinates and intentionally has no geographic CRS, so no GeoJSON is emitted for it.

To rebuild a project manually after changing an existing output folder, use the installed PyQGIS interpreter:

```powershell
$env:TEMP = (Resolve-Path outputs/flood_demo/run_<timestamp>).Path
$env:TMP = $env:TEMP
& 'C:\Program Files\QGIS 4.2.3\bin\python-qgis.bat' qgis_tools/refresh_project.py --output-dir outputs/flood_demo/run_<timestamp>
```

The utility writes `flood_simulation.qgz`, reopens it, and fails if any layer is invalid. For DEMs with a real CRS, it also polygonizes flood extent and risk classes into GeoJSON in EPSG:4326. The synthetic local grid is deliberately skipped for GeoJSON to avoid presenting local metre coordinates as longitude/latitude. See [the QGIS workflow](docs/qgis_workflow.md) for launch receipts and CRS details.

More details: [QGIS workflow](docs/qgis_workflow.md), [simulation methodology](docs/simulation_methodology.md), [implementation status](docs/implementation_status.md), [technical architecture](docs/technical_architecture.md), and [hydraulic engine evaluation](docs/hydraulic_engine_evaluation.md).

## Outputs

- `terrain.tif`
- `depth_t*min.tif`, including requested time snapshots
- `maximum_depth.tif`
- `flood_extent.tif` (default wet threshold 0.03 m)
- `preliminary_relative_risk.tif` (depth classes: dry, <0.10 m, 0.10–0.30 m, ≥0.30 m)
- `flood_progression.gif`
- `run_metadata.json` with assumptions and water-balance diagnostics
- `flood_simulation.qgz` and, for real georeferenced input, extent/risk GeoJSON

Risk classes describe modeled depth under the chosen scenario. They are not probabilities, trained ML output, validated impact estimates, or safety guidance.

## Verify

```powershell
Push-Location backend
.venv-flood/Scripts/python.exe -m unittest discover -s tests -v
Pop-Location
```

PyQGIS was verified in the installed QGIS 4.2.3 runtime. The host could not resolve `pypi.org`, so no new package downloads were performed; NumPy and Pillow were already present in the local Python installation.

## Historical dataset ingestion and separate Assam experiment

The archive ingestion pipeline and audit outputs are documented in [historical data integration](docs/historical_data_integration.md). It inventories outer and nested ZIP entries, hashes content to detect duplicates, stages only approved data/document files, and preserves provenance. Raw data are local and Git-ignored. The pipeline does not execute scripts found in an archive.

After reviewing a dry run, ingest an archive with:

```powershell
python backend/data_pipeline/ingest_archive.py `
  --archive "C:\path\to\New folder.zip" `
  --output data/historical/raw `
  --manifest data/historical/manifests/ingestion_manifest.json
```

The Assam station-stage audit and optional logistic-regression experiment live under `backend/ml/experiments/assam_river_stage/`. They use chronological partitions and exact future calendar-day observations; missing future observations are excluded. This research experiment is separate from Chalakudy and does not run the flood solver or feed the API. It does not establish an exact elapsed-hour operational forecast.
## Assam & India flood research application (`safEvac`)

The project includes the `safEvac` flood research web app (React + Vite + MapLibre GL JS, deployed on Vercel at `https://safevac-ui.vercel.app`) and Android WebView wrapper (`android/`). It exposes historical Assam gauge records, source-cross-checked station locations, four reusable offline logistic-regression artifacts, frozen-test backtesting, Scenario Lab CSV validation, and a framed spatial map with:

- Dual viewpoints: Top view (Esri World Imagery + OpenFreeMap road lines and labels) and tilted 3D view (same area with extruded OpenStreetMap buildings), plus India, Assam, and World views.
- JRC CEMS-GloFAS 100-year return period (`RP100`) georeferenced flood hazard layer across 10 India tiles (`backend/data_pipeline/prepare_glofas_assam.py`, 14 India danger zones, and 33 mappable Assam stations; Red = high depth >= 3 m, Amber = lower depth < 3 m, Green = no flooding mapped in this scenario).
- OpenStreetMap road and filtered shelter (hospitals, schools, colleges, universities, relief shelters, community centres) multi-route evacuation demo (`#1/#2/#3`) avoiding mapped hazard cells and automatically highlighting the active green route on flood alert (labeled `demo, not official evacuation guidance`).

Current operational gauge feeds and live forecasts remain unavailable. Full scope, API routes, reproducibility steps, and limitations are in [docs/assam_river_stage_twin.md](docs/assam_river_stage_twin.md) and [docs/android_app.md](docs/android_app.md).

Run the full backend pytest suite from `backend/`:

```powershell
python -m pytest -q
```
