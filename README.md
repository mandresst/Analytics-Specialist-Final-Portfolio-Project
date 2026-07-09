# Final Portfolio Project
### 📌 Project Overview
This project analyzes NYPD arrest data to explore demographic and geographic patterns in arrests. Using Python and Jupyter Notebook, the dataset was cleaned, transformed, and examined through exploratory data analysis (EDA).

### 🛠️ Tools & Libraries
* Python 3 (ipykernel)
* Pandas for data manipulation
* Matplotlib for visualization
* SciPy for statistical testing

### 📂 Data Preparation
Renamed categorical values for clarity (e.g., `"BLACK"` → `"Black"`, `"WHITE HISPANIC"` → `"White Hispanic"`).

Selected relevant columns:
* `arrest_key`
* `arrest_date`
* `arrest_boro`
* `perp_race`

### 🔎 Exploratory Data Analysis
The following guiding questions were addressed:

* **Which borough has the highest number of arrests?** 
→ Brooklyn leads with over 21,000 arrests.
* **Which race has the highest number of arrests?** 
→ Black individuals account for the largest share (33,253 arrests).
* **How does the racial distribution of arrests vary across boroughs?**
→ Comparative bar charts highlight differences in racial representation across boroughs.
* **Is there a statistically significant relationship between race and arrest rates by borough?**
→ A chi-square test (scipy.stats.chi2_contingency) was applied to evaluate independence between race and borough.

### 📊 Key Visualizations
* Bar chart of arrests by borough
* Bar chart of arrests by race
* Cross-tabulation of race vs. borough distributions

### 📈 Statistical Analysis
**Chi-Square Test of Independence** was used to determine whether race and borough are statistically associated in arrest patterns.

### 🚀 How to Run
* Clone this repository.
* Launch Jupyter Notebook.
* Open Final Portfolio Project.ipynb.
* Run cells sequentially to reproduce the analysis.