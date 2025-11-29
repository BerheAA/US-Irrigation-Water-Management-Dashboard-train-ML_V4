# U.S. Irrigation Dashboard (Large Map + ML Yield + User-Trained Model)

This is a Streamlit-based prototype dashboard for **ET-based irrigation scheduling** and water planning
across the **entire United States**, with:

- A **large U.S. map** at the top for clear visualization of the selected state / field location.
- A built-in **machine-learning (ML) yield prediction model** that can either:
  - Use a **default RandomForest model** trained on synthetic data (demo mode), or
  - Be **retrained on your own experimental / on-farm trial data** uploaded as a CSV.

It extends your Kansas and New Mexico dashboards to a **50-state (+ D.C.) national version**, using
state centroids and user-defined coordinates, and keeps all the same irrigation engine features.

## New: "Train ML model from your data" Tab

The last tab in the app, **"5. Train ML model from your data"**, allows you to:

1. Upload a **CSV file** with trial data (e.g., multi-year irrigation x climate experiments).
2. Map numeric columns to the ML model features:
   - Total ETc (mm)
   - Cumulative ET deficit (mm)
   - Total irrigation (mm)
   - TAW (mm)
   - Potential yield (kg/ha)
   - Observed yield (kg/ha)
3. Train a **RandomForestRegressor** on your data.
4. Automatically replace the default demo model with your **custom model** for all subsequent simulations
   during the current session.
5. Optionally **reset** back to the default demo model with a button.

This gives you a clean way to demonstrate how an ML layer can be calibrated to **real data** from Kansas,
New Mexico, or any other region, on top of the process-based water balance.

## Other Key Features (unchanged from previous version)

- **State selector** covering all 50 U.S. states + District of Columbia.
- For each state:
  - A default latitude/longitude (state centroid) is provided.
  - You can adjust the coordinates to any **field-specific GPS point**.
- **Large map layout**:
  - Top section uses a wide map column and a compact 2-column summary panel on the right.
  - Descriptive text is placed below the map to maximize map visibility.
- **Crops** (generic U.S. irrigated and rainfed set):
  - Corn (grain and silage)
  - Grain sorghum
  - Soybean
  - Winter wheat
  - Alfalfa
  - Cotton
  - Rice
  - Potato
  - Vegetables / Specialty crops
  - Pasture / Grass
- **Climate / ET₀ options:**
  - Open-Meteo ERA5 archive + forecast (automatic ET₀ and rainfall; `timezone=auto`).
  - Simple synthetic ET₀ pattern (demo mode for teaching, with sliders for ET₀ and rainfall).
  - Uploaded daily climate CSV (`date`, `precip_mm`, `et0_mm`, `tmax_c`, `tmin_c`).
- **Irrigation systems:** Center pivot, sprinkler (solid set/line), surface/furrow, drip
  (each with typical application efficiency, adjustable).
- **Irrigation strategies:** Full irrigation, moderate deficit, severe deficit.
- Soil types (Sandy loam, Loam, Silt loam, Clay loam) with total available water (TAW) estimates.
- Optional **SSURGO soil lookup (beta)** by GPS using NRCS Soil Data Access — valid anywhere SSURGO data exist (U.S. coverage).

## Installation

1. Create and activate a Python environment (optional but recommended).

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the dashboard:

```bash
streamlit run app.py
```

The app will open in your browser (typically at `http://localhost:8501`).

## Climate CSV Format for the Irrigation Engine

If you choose **"Upload daily climate CSV"** in the sidebar, your file must contain at least these columns:

- `date` – parsable by pandas (e.g., `YYYY-MM-DD`)
- `precip_mm` – daily rainfall (mm)
- `et0_mm` – daily reference ET₀ (mm)
- `tmax_c` – daily maximum temperature (°C)
- `tmin_c` – daily minimum temperature (°C)

The app will filter the CSV to match your selected planting date and crop season length.

## Trial Data CSV Format for the ML Training Tab

Your **trial data CSV** (for the ML training tab) should contain numeric columns that can be mapped to:

- Total ETc (mm) – seasonal crop ETc
- Cumulative ET deficit (mm)
- Total irrigation (mm)
- TAW (mm) – total available water in root zone
- Potential yield (kg/ha) – e.g., yield under no stress or modelled potential
- Observed yield (kg/ha) – measured yield for each trial

The app lets you choose which numeric columns correspond to each of these variables, so your actual
column names do **not** have to match exactly.

## SSURGO Soil Lookup (beta)

- Enable the checkbox **"Try SSURGO soil lookup from GPS (beta)"** in the sidebar.
- Click **"Lookup SSURGO soil at this point"**.
- If successful, the app reports the dominant soil component name and taxonomic order.
- Use this information to refine your manual soil texture selection.

> **Note:** SSURGO lookup requires internet access to the NRCS SDA service. If it fails, you can still use the manual soil types.

## Notes

- This is a **prototype for research and Extension demos**. For operational use, the irrigation engine
  parameters (Kc, rooting depth, TAW, yield response, etc.) and the ML model should be calibrated with
  local field data for each state/region.
- The simple ET₀ pattern mode is ideal for presentations when live web APIs are not reliable.
- For more state-specific work, you can still use the **Kansas** and **New Mexico** dashboards you
  already have, which include more localized context.
