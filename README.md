## Streaming Content Strategy: IMDb Ratings vs. Viewership 🎬

### 📌 Project Overview
This project analyzes streaming movie catalogs to understand what drives content success across two key dimensions: **Perceived Quality** (IMDb Ratings) and **Commercial Scale** (Watch Hours). Using an end-to-end Data Science pipeline, it checks how much of each can be explained by what we know about a movie, such as its budget, genre, platform, country and awards.

### 📊 Data Source
The dataset used in this project is sourced from **Kaggle**: [Streaming Content Catalog (Netflix, Prime, Disney)](https://www.kaggle.com/datasets/meruvakodandasuraj/streaming-content-catalog-netflix-prime-disney) created by **Meruva Kodanda Suraj**.

**Note:** The insights are based on this dataset only and may not reflect the actual streaming market.

### 🛠️ Data Pipeline & Workflow

* **ETL & Data Cleaning:** Focused the analysis on Feature Films (removing incomplete TV show records), binned 18 languages into 4 key geographical regions, applied One-Hot Encoding for categorical variables, and handled missing values using median imputation.
* **Exploratory Data Analysis (EDA):** Identified key distribution patterns: IMDb ratings follow a normal distribution, while watch hours exhibit a heavy right-skew (a few big hits get most of the viewing). Correlation analysis revealed almost no relationship between budget and user ratings (-0.004).
* **Predictive Modeling:** Built a standardized ML pipeline (60/20/20 split) using **Multiple Linear Regression** to extract interpretable rating factors, and **Random Forest Regressors** to look for non-linear patterns in both ratings and watch hours. For watch hours, I also tested the models without the top 5% biggest hits and with a log transformation.

### 💡 Key Takeaways & Strategic Insights

* **The "Streaming Paradox" (Quality vs. Viewership):** Comparing interpretable Linear Models against Random Forest Regressors showed that the features that help explain IMDb ratings don't help explain Watch Hours. A high rating does not guarantee viral scale.
* **Budget & Geography as Statistical Noise:** A bigger budget, a longer runtime or a different country didn't lead to better ratings in this data. Movies on Apple TV+ and HBO Max had slightly higher average IMDb ratings (7.1 and 7.0 out of 10) than those on the other platforms (about 6.8).
* **Awards and Ratings:** Award-winning movies had higher ratings (7.9 compared to 6.6), but about the same watch hours. The data doesn't show whether awards lead to higher ratings or the other way around.
* **Market Gaps:** Action movies make up 12% of the catalog and cost about 2.5 times more than other movies (median budget of $34M compared to $13M), but they don't get more watch hours. Turkish movies are only 2% of the catalog, yet they become hits about as often as the rest (5.4% compared to 4.8%). For an acquisition team, this suggests shifting part of the budget from expensive Action movies to Turkish productions, a potential Blue Ocean, and growing the investment if the results hold. The models couldn't predict which specific movie would become a hit (R² of about 0).
* **The Economic Angle:** Watch hours have economic value, because engaged viewers are more likely to keep paying for their subscription. A bigger budget didn't come with more watch hours here, so spending more on a production isn't a safe way to grow viewership.

### 💻 Tools & Technologies

* **Language:** Python
* **Data Processing & EDA:** Pandas, NumPy, Matplotlib, Seaborn, Statsmodels
* **Machine Learning:** Scikit-Learn (Linear Regression, Random Forest, Feature Engineering, Metrics)
* **Environment:** Jupyter Notebooks, Git & GitHub

### 🚀 How to Run

1. Clone the repository.
2. The dataset files are already in the `data/` directory, so there's nothing to download.
3. Run the Jupyter Notebooks sequentially:
   * `Final Project-ET&EDA.ipynb`
   * `Final Project-ML.ipynb`
