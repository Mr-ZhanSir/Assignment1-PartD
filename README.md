# Assignment1-PartD

PM2.5 Forecasting with SARIMA, Random Forest, and LSTM  

This repository contains the implementation of three predictive models—Seasonal AutoRegressive Integrated Moving Average (SARIMA), Random Forest (RF), and Long Short-Term Memory (LSTM)—for forecasting hourly PM2.5 concentrations.  
The project compares classical statistical, machine learning, and deep learning approaches, with the aim of identifying the most effective model for PM2.5 prediction.

---

## 1. Project Overview  

The main objectives of this project are:  
- To preprocess and prepare air quality and meteorological data for predictive modelling.  
- To train and evaluate SARIMA, RF, and LSTM models under consistent metrics.  
- To generate reproducible figures and results for model comparison.  
- To identify the most effective model for real-world PM2.5 forecasting applications.  

---

## 2. Repository Structure  

```bash
.
├── LSTM-checkpoint.ipynb        # LSTM model implementation
├── RF&SARIMA-checkpoint.ipynb   # Random Forest and SARIMA models implementation
├── A1D-checkpoint.ipynb         # Main driver notebook (data preprocessing, feature engineering, training)
├── data/                        # Data folder (not included; see instructions below)
├── outputs/                     # Saved model outputs, metrics, predictions
├── figures/                     # Generated plots for evaluation and comparison
├── requirements.txt             # Python dependencies
└── README.md                    # Project documentation
```

## 3. Data Sources

This repository does **not** include raw data. The experiments use publicly available air quality and meteorological datasets (e.g., PM2.5, temperature, humidity, wind speed).

**Download from:**
- [NSW Air Quality Data Services](https://www.airquality.nsw.gov.au/)
- Other open-source air quality monitoring platforms.

After downloading, place the files in the `data/` directory, keeping filenames consistent with those referenced in the notebooks.

---

## 4. Environment Setup

You can set up the environment using either **Conda** or **pip**.

### Option A — Conda
```bash
conda create -n pm25-forecast python=3.9
conda activate pm25-forecast
pip install -r requirements.txt
```
## 4. Environment Setup — Option B (pip + virtualenv)

```bash
python -m venv .venv
# On macOS/Linux:
source .venv/bin/activate
# On Windows:
# .venv\Scripts\activate
pip install -r requirements.txt
```
# 5. Running the Notebooks

### Launch Jupyter Lab or Notebook
```bash
jupyter lab
```
## Open and Run the Notebooks in Order

- **A1D-checkpoint.ipynb** — data preprocessing & feature engineering  
- **RF&SARIMA-checkpoint.ipynb** — Random Forest & SARIMA training and evaluation  
- **LSTM-checkpoint.ipynb** — LSTM training and evaluation  

---

# 6. Workflow

- **Configuration** — set file paths, parameters, and random seed.  
- **Preprocessing** — handle missing values, remove outliers, normalize/scale features.  
- **Feature Engineering** — generate temporal and meteorological features.  
- **Model Training** — train SARIMA, RF, and LSTM models.  
- **Evaluation** — compute R², RMSE, MAE; generate residual plots and model comparisons.  
- **Export** — save metrics to `outputs/` and plots to `figures/`.  

---

# 7. Reproducibility Notes

- **Train/Test Split**: fixed temporal split to prevent data leakage.  
- **Random Seeds**: fixed across models for deterministic results.  
- **Hyperparameters**:  
  - SARIMA tuned via AIC and PACF/ACF analysis.  
  - Random Forest tuned via grid search.  
  - LSTM tuned via Keras/TensorFlow (e.g., EarlyStopping) with validation monitoring.  

---

# 8. Results

- **LSTM** achieved the highest overall accuracy and stability for PM2.5 forecasting.  
- **Random Forest** performed reasonably well but struggled with long-range temporal dependencies and extreme peaks.  
- **SARIMA** served as a statistical baseline but underperformed compared with ML/DL methods.  

_All figures are saved under `figures/`, and key metrics/predictions are saved under `outputs/`._
