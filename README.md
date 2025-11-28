# Global Football Goalscorers Dataset

## About EDA&Modeling.ipynb

# ⚽ International Football Match Outcome Prediction

This project uses a historical dataset of international football matches, dating back to the first official game in 1872, to conduct a detailed **Exploratory Data Analysis (EDA)** and build a **Predictive Model** for the match outcome (Home Win, Draw, or Away Win).

## 🎯 Project Goals

1.  **Exploratory Data Analysis (EDA):** Analyze historical trends, including the effect of **Home Advantage**, the evolution of average goals per game, and the historical dominance of certain national teams.
2.  **Feature Engineering:** Transform raw data (team names and tournament types) into numerical features using **Label Encoding**.
3.  **Predictive Modeling:** Build and evaluate **Multiclass Classification** models (**Random Forest** and **XGBoost**) to predict the match outcome.
4.  **Evaluation:** Compare the models' performance and analyze feature importance and errors using the **Confusion Matrix**.

---

## 📂 Data

The main dataset used is `results.csv`, containing 48,673 match records.

| Column | Description |
| :--- | :--- |
| `date` | Date of the match |
| `home_team`, `away_team` | Participating national teams |
| `home_score`, `away_score` | Goals scored |
| `tournament` | Type of competition (e.g., Friendly, World Cup) |
| `city`, `country` | Location of the match |
| `neutral` | Boolean (True if the venue is neutral) |
| `outcome` (Created) | Target Variable: Home Win, Away Win, or Draw |

---

## 📊 Key EDA Insights

The exploratory analysis revealed important trends:

* **Home Advantage:** **Home Win** is the most frequent result in international football history, confirming the significant effect of playing at home.
* **Evolution of Goals:** The average goals per match settled around **2.5 to 3.0** in the modern era (post-1970s).
* **Match Type:** **Friendly** matches dominate the dataset.
* **Dominance:** Traditional powerhouses like **Brazil, England, Germany, and Argentina** top the historical wins chart.

---

## 🤖 Predictive Modeling

The problem was treated as a **Multiclass Classification** task.

### Features Used:

* `home_team_enc` (Label Encoded)
* `away_team_enc` (Label Encoded)
* `tournament_enc` (Label Encoded)
* `neutral` (Converted to Int)

### Model Comparison

| Model | Accuracy | Precision (Home Win) | Recall (Home Win) |
| :--- | :--- | :--- | :--- |
| **Random Forest (Baseline)** | **0.5092** | 0.51 | 0.96 |
| **XGBoost (Advanced)** | **0.5331** | 0.54 | 0.92 |

The **XGBoost** model achieved a higher accuracy and showed that **Team Identities** (`Home Team` and `Away Team`) are, by far, the most important features for prediction. The analysis confirmed that **Draws** are the hardest outcome to predict.

---

## 📝 Conclusions & Next Steps

The model achieved a reasonable accuracy (~53%), which is expected due to the inherent unpredictability of football.

### Future Improvement Suggestions:

* **Advanced Feature Engineering:** Create dynamic performance features, such as **Team Form** (results from recent matches) and **Head-to-Head** history.
* **Incorporate External Data:** Utilize external data, such as historical **FIFA/Elo Ranking**, to provide a more robust and dynamic measure of team strength.

---




## About global-football-goalscorers.ipynb

# ⚽ Global Football Data Integration and Cleaning

This project leverages four different datasets related to international football history to create a single, comprehensive dataset. The primary goal of this Jupyter Notebook is to **integrate, clean, and preprocess** this data to make it ready for downstream tasks, such as advanced Exploratory Data Analysis (EDA) and Machine Learning (ML) model building.

## 🎯 Project Goals

1.  **Data Integration:** Combine the four distinct CSV files (`results`, `goalscorers`, `shootouts`, and `former_names`) into one unified DataFrame.
2.  **Data Cleaning:** Perform comprehensive checks for missing values, duplicates, and correct data types.
3.  **Missing Value Imputation:** Implement a robust strategy to fill missing values based on column type (mode, median, or specific date).

---

## 📂 Data Sources

The project utilizes four datasets covering international football history dating back to 1872.

| File Name | Description | Size (Rows) |
| :--- | :--- | :--- |
| `results.csv` | Main Match Data: Date, teams, scores, tournament, and venue information. | 48,673 |
| `goalscorers.csv` | Detailed records of individual goals scored. | 44,447 |
| `shootouts.csv` | Records of all matches decided by penalty shootouts. | 653 |
| `former_names.csv` | Historical name changes for various national teams. | 34 |

### Data Integration

The DataFrames were combined **vertically** using `pd.concat()`, resulting in a master DataFrame (`df`) with **93,807 rows** and **20 columns**.

---

## 🧹 Data Cleaning & Preprocessing

The vertical concatenation created a sparse DataFrame with a high number of missing values (`NaN`), as columns from one source did not align with rows from another (e.g., goalscorer details are absent for all `results.csv` rows).

### 1. Data Type Conversion

All relevant date columns were converted to the `datetime` format to ensure proper handling and time-series analysis:

* `start_date`, `end_date`, and `date` columns were converted using `pd.to_datetime()`.

### 2. Missing Value Imputation

A type-specific imputation strategy was used to handle all 1,131,720 missing values across the 20 columns, eliminating all `NaN` values from the dataset.

| Column Type | Example Columns | Imputation Method | Fill Value Used |
| :--- | :--- | :--- | :--- |
| **Object/Categorical** | `home_team`, `scorer`, `tournament` | **Mode** (Most Frequent Value) | Varies (e.g., 'Brazil', 'Friendly', 'False') |
| **Numerical/Float** | `home_score`, `minute`, `away_score` | **Median** | Median of existing data (e.g., 1.0, 51.0) |
| **Datetime** | `start_date`, `end_date`, `date` | **Specific Timestamp** | `pd.Timestamp('2000-01-01')` |

### **Note on Code Safety (Pandas FutureWarning)**

*A key step during the imputation process was adjusting the code to safely handle column assignments, resolving the **SettingWithCopyWarning** (`FutureWarning`) triggered by the use of `inplace=True` in chained assignments (e.g., `df[col].fillna(..., inplace=True)`). This was corrected by using explicit assignment: `df[col] = df[col].fillna(fill_value)`.*

---

## 📝 Final Data Status

* **Total Entries:** 93,807
* **Total Columns:** 20
* **Missing Values:** 0
* The data is now clean, integrated, and ready for advanced analysis.