# Netflix Movies & TV Shows Clustering & Power BI Dashboard

## Project Summary
I analyzed a Netflix catalog dataset of **7,787 movies and TV shows** (released between 1925 and 2021) to uncover content trends and group similar titles together using **Unsupervised Machine Learning**. By combining **Python data preprocessing**, **Exploratory Data Analysis (EDA)**, **K-Means clustering**, and an interactive **Power BI dashboard**, this project turns raw streaming metadata into clear, actionable catalog segments.

## Key Steps & Highlights
* **Data Cleaning & Feature Engineering:** Handled missing values across `director`, `cast`, and `country` columns using `fillna`, split `duration` into numeric values and units (minutes vs. seasons), and engineered scaled features including `is_tv_show`, `genre_count`, and `log_duration`.
* **Exploratory Data Analysis (EDA):** Built 15+ data visualizations—including histograms, count plots, a correlation heatmap, and pair plots—identifying key patterns such as the 69% Movie to 31% TV Show split (`5,377` vs. `2,410`), rapid post-2015 catalog growth, and the dominance of mature/teen ratings (`TV-MA`, `TV-14`).
* **Unsupervised Clustering Modeling:** Trained and evaluated **K-Means** and **MiniBatch K-Means** clustering algorithms to segment the 7,787 titles into **4 distinct clusters (`0`, `1`, `2`, `3`)**, separating episodic TV shows from distinct movie runtime and genre profiles.
* **Interactive Data Visualization:** Designed a dark-themed **Power BI dashboard** featuring a total titles KPI card, a live `Movie` / `TV Show` slicer, and visual breakdowns of cluster distribution, release-year growth, and maturity ratings.

## Technical Skills & Tools
* **Programming & Libraries:** Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
* **Machine Learning & Analytics:** Unsupervised Learning, K-Means Clustering, MiniBatch K-Means, Exploratory Data Analysis (EDA), Feature Engineering, Hypothesis Testing
* **Business Intelligence & Environment:** Microsoft Power BI, Google Colab, Jupyter Notebook

## Repository Contents
* `*.ipynb` – End-to-end Google Colab notebook with data cleaning, EDA visualizations, and clustering models
* `*.pbix` – Interactive Power BI dashboard file
* `netflix_clustered_app.csv` – Processed dataset with assigned cluster labels
* `*.ipynb` – Complete Google Colab notebook with data cleaning, EDA charts, and clustering models
* `*.pbix` – Interactive Power BI dashboard file
* `netflix_clustered_app.csv` – Processed dataset with assigned cluster labels
