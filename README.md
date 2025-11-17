# 🌍 ClimateAI — Emissions Forecasting, Anomalies, Geo-Clusters & Public Sentiment

This project builds a **Climate Intelligence pipeline** that combines:

- 📉 Emissions forecasting (CO₂, SO₂, NO₂)
- 🚨 Anomaly detection on extreme emission events
- 🗺️ Geospatial clustering of high-pollution regions
- 💬 Public sentiment analysis from NASA Climate Facebook comments
- 🧠 Explainable ML with SHAP + **What-if policy simulations**

All wrapped into a clear, reproducible **Jupyter Notebook workflow**.

---

## 🎯 Objective

To move from *raw climate and social data* to **actionable climate policy insights** by:

- Forecasting future emissions for 2019–2030  
- Detecting unusual spikes/drops in emissions  
- Identifying geographic “hotspots” of pollution  
- Understanding how public sentiment aligns (or conflicts) with emission trends  
- Testing **policy scenarios** (e.g., −10% / −20% CO₂ reduction) with model-driven projections  

---

## 🧱 End-to-End Pipeline

### 1️⃣ Data Ingestion & Cleaning
- Load multi-year emissions data for:
  - CO₂, SO₂, NO₂ (2019–2030 horizon)
- Standardize:
  - Country / region names
  - Time formats (year / date)
  - Units and scales
- Merge with:
  - Geolocation metadata (lat/long, regions)
  - NASA Climate Facebook comments dataset (for sentiment)

---

### 2️⃣ Exploratory Data Analysis (EDA)
- Trend plots of CO₂, SO₂, NO₂ over time
- Region-wise comparison of average and peak emissions
- Identification of high-risk regions:
  - Continents
  - Countries / clusters
- Relationship between:
  - Emissions vs time
  - Emissions vs public sentiment

Visuals include:
- Line charts (time trends)
- Bar charts (top emitting regions)
- Heatmaps / correlation matrices

---

### 3️⃣ Forecasting Models (Baseline)
- Train **Random Forest–based forecasting baselines** for emissions
- Split into train/test periods (e.g., pre-2024 vs post-2024)
- Evaluate using:
  - RMSE
  - MAE
  - R²

> The notebook focuses on **scenario-style forecasting** rather than pure classical time-series (ARIMA/Prophet can be added as an extension).

---

### 4️⃣ Anomaly Detection
- Compute residuals or z-scores vs expected emission trends
- Flag:
  - Sudden spikes
  - Unexpected drops
  - Structural breaks
- Highlight **years/regions** where emissions deviate strongly from baseline.

---

### 5️⃣ Geospatial Clustering (DBSCAN + Haversine)
- Use **DBSCAN** with **Haversine distance** to cluster:
  - High-emission geolocated points
  - Regions behaving similarly over time
- Identify:
  - Pollution “hot zones”
  - Emerging risk clusters

---

### 6️⃣ Public Sentiment Analysis (NASA Climate Comments)
- Preprocess comments:
  - Lowercasing, stop-word removal, tokenization
- Apply a sentiment model (e.g., VADER/TextBlob/transformer-based)
- Derive:
  - Sentiment score per comment
  - Aggregate sentiment per year / topic
- Compare:
  - Emission trends vs public concern level

---

### 7️⃣ Explainability & What-If Policy Simulation
- Use **SHAP** values on the Random Forest model to:
  - Identify top drivers of predicted emissions
  - Explain model behavior per region/year
- Simulate policy scenarios:
  - −10% CO₂ reduction
  - −20% CO₂ reduction
- Compare:
  - Baseline forecast vs policy-adjusted scenario
  - Long-term impact on emissions curves

---

## 📂 Repository Structure

```text
ClimateAI-Emissions-Intelligence/
├─ notebooks/
│  └─ ClimateAI_Emissions_Forecasting.ipynb   # your main notebook (ps_1 renamed)
├─ data/
│  ├─ emissions_data.csv                      # CO₂ / SO₂ / NO₂ dataset
│  ├─ geo_metadata.csv                        # country/region/lat/long (if used)
│  └─ nasa_climate_comments.csv               # Facebook comments dataset
├─ README.md
├─ requirements.txt
└─ .gitignore
```

> You can adapt filenames to your actual data, but the structure above is a good standard.

---

## 🛠 Tech Stack

- **Language:** Python 3.x  
- **Core Libraries:**
  - `pandas`, `numpy` — data wrangling
  - `matplotlib`, `seaborn`, `plotly` — visualizations
  - `scikit-learn` — Random Forest, DBSCAN, preprocessing
  - `shap` — explainability
  - `nltk` / `textblob` / `vaderSentiment` — sentiment analysis (depending on your implementation)
  - `haversine` / `geopy` — geospatial distance (for DBSCAN clustering)
  - `jupyter` — notebook interface  

---

## 🚀 How to Run

### 1️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 2️⃣ Add your datasets

Place your files in the `data/` folder, for example:

```text
data/emissions_data.csv
data/geo_metadata.csv
data/nasa_climate_comments.csv
```

Update the notebook paths if necessary, e.g.:

```python
emissions_df = pd.read_csv("data/emissions_data.csv")
comments_df  = pd.read_csv("data/nasa_climate_comments.csv")
```

### 3️⃣ Launch the notebook

```bash
jupyter notebook
```

Then open:

```text
notebooks/ClimateAI_Emissions_Forecasting.ipynb
```

Run the cells in order to reproduce:

- Data cleaning & integration  
- Trend & anomaly analysis  
- Forecasting  
- Geo-clustering  
- Sentiment correlations  
- SHAP explainability & policy simulations  

---

## 💼 Use Cases

- Climate data science portfolio project  
- Policy labs / think tanks exploring emission futures  
- NGOs visualizing climate sentiment vs emission reality  
- Teaching material for:
  - Time-aware ML  
  - Geospatial analytics  
  - Explainable AI  

---

## 🌱 Future Enhancements

- Integrate ARIMA/Prophet for classical time-series baselines  
- Add region-level dashboards in Streamlit  
- Pull live climate/sentiment data from APIs  
- Build a “Climate Risk Score” per region combining emissions + sentiment + anomaly density  

---

## 👩‍💻 Author

**Akansha**  
Climate Intelligence · Machine Learning · Data Storytelling 🌍📈

