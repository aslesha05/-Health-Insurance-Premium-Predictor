<div align="center">

# 🏥 Health Insurance Premium Predictor

### Predict annual health insurance premiums instantly using Machine Learning 🤖

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.6.1-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-3.0.0-189AB4)
![Streamlit](https://img.shields.io/badge/Streamlit-1.43.2-FF4B4B?logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.2.3-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

🚀 **[Live Demo](#)** &nbsp;|&nbsp; 📓 **[Notebooks](notebooks/)** &nbsp;|&nbsp; 👩‍💻 **[Author](#-author)**

![App screenshot](app.png)

</div>

---

## 📌 Overview

Health insurance premiums vary widely with age, lifestyle and medical history. This machine learning project analyzes **50,000+ customer records** to accurately predict annual premiums and uncover the factors that drive insurance costs. It combines data analysis, predictive modeling and an interactive **Streamlit** web app. 💡

## ✨ Key Highlights

- 🧹 Cleaned 50,000 raw records (negative dependants, impossible ages, income outliers, inconsistent labels)
- 🧬 Engineered a **normalized medical risk score** from medical history
- 🔍 Used **residual analysis** to spot large errors for young customers, then built **two age-based models** (age ≤ 25 and age > 25)
- 📈 Added a **genetic risk** feature, lifting young-segment R² from **0.60 → 0.99**
- ⚙️ Tuned XGBoost with `RandomizedSearchCV`, reaching **R² ≈ 0.997** for the 25+ segment
- 📦 Packaged models and scalers with **Joblib** and shipped a **Streamlit** app

## 📊 Results

| 🧪 Stage | 🤖 Model | 🎯 R² | 📝 Notes |
|---|---|---|---|
| Single model (all ages) | Linear Regression | 0.928 | Baseline |
| Single model (all ages) | XGBoost (tuned) | 0.981 (CV) | ~30% of predictions had error above 10%, mostly ages ≤ 25 |
| Age ≤ 25, no genetic risk | Linear / XGBoost | ~0.60 | Missing key information |
| Age ≤ 25, with genetic risk | **Linear Regression** ✅ | **0.989** | RMSE ≈ 293, final model |
| Age > 25 | Linear Regression | 0.954 | Baseline |
| Age > 25 | **XGBoost (tuned)** ✅ | **0.997 (CV)** | Only 0.3% of predictions off by more than 10%, final model |

🏆 Best XGBoost parameters (25+ segment): `n_estimators=50`, `max_depth=5`, `learning_rate=0.1`

## 🛠️ How It Works

1. 🧼 **Data cleaning:** drop nulls, fix negative dependants, remove ages above 100, remove income above the 99.9th percentile, standardize smoking labels
2. 🧩 **Feature engineering:**
   - 🩺 Medical history → risk score (diabetes 6, high blood pressure 6, heart disease 8, thyroid 5), scaled to 0–1
   - 🥉🥈🥇 Insurance plan → ordinal (Bronze 1, Silver 2, Gold 3)
   - 🏷️ One-hot encoding for gender, region, marital status, BMI, smoking and employment
   - 📏 Min-Max scaling for numeric columns
3. 🔗 **Multicollinearity check:** VIF analysis showed `income_level` overlapped with `income_lakhs`, so it was dropped
4. ✂️ **Segmentation:** data split at age 25, with a separate model and scaler for each group
5. 🔮 **Inference:** the app takes 12 inputs, rebuilds the same pipeline, picks the right scaler and model by age, and returns the premium

## 🧰 Tech Stack

| Category | Tools |
|---|---|
| 💻 Language | Python |
| 📊 Data | Pandas, NumPy |
| 🤖 ML | Scikit-learn, XGBoost, Statsmodels |
| 📉 Visualization | Matplotlib, Seaborn |
| 🌐 App | Streamlit |
| 📦 Model Storage | Joblib |

## 📁 Project Structure

```
health-insurance-premium-predictor/
├── main.py                  # Streamlit app (UI)
├── prediction_helper.py     # Preprocessing, scaling and prediction logic
├── requirements.txt         # App dependencies
├── artifacts/               # Trained models and scalers
│   ├── model_young.joblib
│   ├── model_rest.joblib
│   ├── scaler_young.joblib
│   └── scaler_rest.joblib
├── notebooks/
│   ├── data_segmentation.ipynb
│   ├── ml_premium_prediction.ipynb
│   ├── ml_premium_prediction_young_with_gr.ipynb
│   └── ml_premium_prediction_rest_with_gr.ipynb
├── data/                    # Excel datasets
└── screenshots/
    └── app.png
```

## ▶️ Run Locally

```bash
# 1️⃣ Clone the repository
git clone https://github.com/aslesha05/health-insurance-premium-predictor.git
cd health-insurance-premium-predictor

# 2️⃣ (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3️⃣ Install dependencies
pip install -r requirements.txt

# 4️⃣ Start the app
streamlit run main.py
```

📓 To re-run the notebooks, also install: `pip install seaborn matplotlib statsmodels openpyxl jupyter`

## 🧾 App Inputs

🎂 Age • 👨‍👩‍👧 Number of dependants • 💰 Income (lakhs) • 🧬 Genetic risk (0–5) • 🥇 Insurance plan • 💼 Employment status • 🚻 Gender • 💍 Marital status • ⚖️ BMI category • 🚬 Smoking status • 🗺️ Region • 🩺 Medical history

## 💡 Learnings

- 🔎 Overall accuracy can hide problems in a sub-group; residual analysis exposed the weak young segment
- 🎯 The right feature (genetic risk) improved results far more than model tuning
- 🔁 Training and inference must share identical preprocessing, so scalers are saved with the models


[![Email](https://img.shields.io/badge/Email-asleshagupta05%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:asleshagupta05@gmail.com)

⭐ If you found this project useful, consider giving it a star!
