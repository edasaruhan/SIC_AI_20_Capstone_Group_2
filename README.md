# HelioCast TR

1- to 3-day-ahead probabilistic forecasting of hourly licensed solar generation in Türkiye.

**AI Capstone Project, Group 2 (SIC_AI_20_Capstone_Group_2)**
Team: Hilal Yiğit, Büşra Gündoğdu, Barış Uyğun, Resul Argın
Instructor: Eda Nur Saruhan

## Research question

How accurately, and with how reliable an uncertainty range, can the total hourly generation of Türkiye's licensed solar plants be forecast 1, 2 and 3 days ahead, using only information available at forecast time?

## Approach

- **Target:** hourly generation of licensed solar plants within YEKDEM (EPİAŞ Transparency Platform), divided by installed capacity (capacity factor).
- **Inputs:** archived weather forecasts issued 1, 2 and 3 days earlier (Open-Meteo Previous Runs, ECMWF IFS), sun position (pvlib), calendar features. No observed weather is used, so there is no leakage.
- **Model:** one quantile LightGBM model per horizon (D+1, D+2, D+3) with calibrated 80% intervals (conformal calibration).
- **Evaluation:** month-by-month expanding-window test, Nov 2025 – Oct 2026, reported as skill against persistence, climatology and CLIPER.
- **Extras:** feature-group ablation and SHAP, approximate imbalance cost in TL, Streamlit demo on Hugging Face Spaces.

## Repository structure

```
docs/        Course submissions (proposal, presentation, literature/data/technology review)
notebooks/   Colab notebooks, numbered in pipeline order
app/         Streamlit demo (to be added)
```

| Notebook | Step | Output |
|---|---|---|
| `01_target.ipynb` | EPİAŞ solar generation (target) | `target_generation.parquet` |
| `02_capacity.ipynb` | Installed capacity, capacity factor | `target_cf.parquet` |
| `02b_prices.ipynb` | PTF and SMF prices | `prices.parquet` |
| `03_weather.ipynb` | Open-Meteo forecasts and dust | `weather_forecasts.parquet` |
| `04_features.ipynb` | Merge, pvlib, night filter | `master_dataset.parquet` |
| `05_baseline_cliper.ipynb` | Persistence, climatology, CLIPER | baseline results |
| `06_model_cqr.ipynb` | Quantile LightGBM + calibration | `predictions_d1_d2_d3.parquet` |
| `07_shap.ipynb` | SHAP explanations | figures |
| `08_cost_impact.ipynb` | TL cost and impact | summary tables |

## Data

Data files are **not** stored in this repository. All datasets are saved in the team's shared Google Drive folder (`MyDrive/HelioCast/data/`) and read from there by the notebooks. To use them, open the shared folder and choose "Add shortcut to Drive" so the path is the same for everyone.

Conventions:
- All time stamps are stored in UTC; Türkiye time (UTC+3) is used only for reporting.
- EPİAŞ labels each hour by its start (06:00 = generation from 06:00 to 07:00).
- A forecast is assumed to be issued at 10:00 Türkiye time on day D.

## Running the notebooks

1. Open the notebook in Google Colab.
2. Register at the EPİAŞ Transparency Platform and add `EPIAS_USERNAME` and `EPIAS_PASSWORD` under Colab **Secrets** (key icon), with notebook access enabled. Credentials are never written in code or committed.
3. Run all cells. Raw downloads are cached in Drive, so re-running does not call the API again.

## Data sources

- EPİAŞ Transparency Platform 2.0: https://seffaflik.epias.com.tr
- Open-Meteo Previous Runs and Air Quality APIs (CC BY 4.0): https://open-meteo.com
