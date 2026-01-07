# Next-day Fire Hotspot Risk Classification (VIIRS + ERA5)

A complete end-to-end machine learning pipeline for predicting next-day fire hotspot risk in Sumatra and Kalimantan using public satellite and weather data.

## 🎯 Project Overview

This project builds a grid-cell level (0.25°) next-day hotspot risk classifier for **SDG 13: Climate Action** using:
- **NASA FIRMS VIIRS** active fire hotspots
- **ERA5** daily weather data from Copernicus CDS

**Model:** Logistic Regression with larger temporal context windows (7/14/30 days)

## 🚀 Quick Start

### 1. Set Up Conda Environment

```bash
# Create and activate the conda environment
conda env create -f environment.yml
conda activate artifical-intelligence-aol

# Or create manually:
conda create -n artifical-intelligence-aol python=3.11
conda activate artifical-intelligence-aol
conda install -c conda-forge pandas geopandas xarray cdsapi scikit-learn matplotlib jupyter python-dotenv
```

### 2. Configure API Keys

Copy the template and add your API keys:

```bash
cp .env.template .env
# Edit .env with your actual API keys
```

**Required API Keys:**

#### NASA FIRMS API Key (Free)
1. Visit: https://firms.modaps.eosdis.nasa.gov/api/
2. Click "Get a MAP_KEY"
3. Register with your email
4. Copy the key to `.env`:
   ```
   FIRMS_API_KEY=your_firms_api_key_here
   ```

#### Copernicus CDS API Key (Free)
1. Register at: https://cds.climate.copernicus.eu/
2. Go to your profile: https://cds.climate.copernicus.eu/user
3. Find your UID and API key
4. Add to `.env`:
   ```
   CDS_API_KEY=12345:your-api-key-here
   ```

### 3. Run the Notebook

```bash
# Launch Jupyter
jupyter notebook fire_risk_mvp.ipynb

# Or use JupyterLab
jupyter lab
```

**Quick Demo Mode:** The notebook defaults to `QUICK_DEMO=True` (July-October 2024) for fast verification. Set to `False` for the full 2019-2024 dataset.

## 📁 Project Structure

```
artifical-intelligence-aol/
├── fire_risk_mvp.ipynb          # Main notebook (run this!)
├── .env                         # Your API keys (never commit!)
├── .env.template                # Template with instructions
├── .gitignore                   # Protects .env from commits
├── README.md                    # This file
└── data/                        # Created automatically
    ├── raw/                     # Downloaded data (cached)
    └── processed/               # Processed outputs
```

## 🔑 API Key Configuration

The notebook uses a `.env` file for secure credential management:

```env
# NASA FIRMS API Key
FIRMS_API_KEY=your_firms_api_key_here

# Copernicus CDS API
CDS_API_URL=https://cds.climate.copernicus.eu/api
CDS_API_KEY=your_uid:your_cds_api_key_here

# Optional: Local data path
# FIRMS_LOCAL_PATH=data/raw/firms_viirs.csv
```

**Note:** The notebook works without API keys by generating synthetic demo data for testing purposes.

## 📊 What the Notebook Does

1. **Section 0-2:** Setup and configuration
2. **Section 3:** Create 0.25° grid over Sumatra & Kalimantan
3. **Section 4-6:** Load VIIRS hotspots and create labels
4. **Section 7-8:** Download ERA5 weather and extract features
5. **Section 9:** Feature engineering (7/14/30-day windows, no data leakage)
6. **Section 10-12:** Train/val/test split, model training, evaluation
7. **Section 13-14:** Error analysis, coefficient interpretation, risk maps
8. **Section 15:** Final verification checks

## 🎯 Key Features

- ✅ **Larger context windows:** 7, 14, 30-day rolling features
- ✅ **No data leakage:** Features use only data ≤ day t for predicting t+1
- ✅ **Time-based splits:** Train (2019-22), Val (2023), Test (2024)
- ✅ **Caching:** Reuses downloaded data to save time
- ✅ **Synthetic fallback:** Works without API keys for testing
- ✅ **Complete pipeline:** From raw data to trained model & visualizations

## 📈 Model Performance

The pipeline outputs:
- Classification metrics (accuracy, precision, recall, F1, ROC-AUC)
- Monthly performance breakdown
- Top feature coefficients with interpretations
- Interactive risk map (saved as HTML)
- Verification checklist (all asserts must pass)

## 🛠️ Environment

**Conda environment:** `artifical-intelligence-aol`
**Python:** 3.11
**Key packages:** pandas, geopandas, xarray, scikit-learn, cdsapi, folium

## 🔒 Security Notes

- ✅ `.env` is in `.gitignore` (never committed to version control)
- ✅ Use `.env.template` to share configuration structure
- ✅ Never hardcode API keys in notebooks or code

## 📝 License & Attribution

This project uses:
- NASA FIRMS VIIRS data (public)
- ERA5 reanalysis from Copernicus CDS (open access)

## 🆘 Troubleshooting

**Issue:** `FIRMS download failed`
- **Solution:** Check your `FIRMS_API_KEY` in `.env` or use synthetic data

**Issue:** `ERA5 download failed`
- **Solution:** Verify `CDS_API_KEY` format is `UID:key` in `.env`

**Issue:** Notebook runs slowly
- **Solution:** Keep `QUICK_DEMO=True` for testing (4 months instead of 6 years)

**Issue:** Missing packages
- **Solution:** Run `conda install -c conda-forge <package-name>`

## 📧 Contact

For issues or questions about the project setup, check the notebook comments or refer to the API documentation links above.

---

**SDG 13: Climate Action** - Building tools to predict and prevent wildfires. 🔥🌍
