# Netflix Content Data Analysis

An Exploratory Data Analysis (EDA) of Netflix's movie and TV show catalog using Python, Pandas, Matplotlib, and Seaborn. This project explores content distribution, popular genres, top producing countries, release trends, and how Netflix's library has evolved over time.

---

## Project Objectives
This analysis answers the following key questions:
1. What is the distribution of Movies vs. TV Shows?
2. Which genres are most popular on Netflix?
3. Which countries produce the most content?
4. Which year had the highest number of releases (and additions to Netflix)?
5. How has Netflix's content changed over the years?
6. **Bonus:** How have the top 5 genres grown over time, and how have average movie durations changed over the decades?

---

## Key Insights & Findings
* **Movies vs. TV Shows:** Movies make up roughly **~70%** of the catalog, while TV Shows account for **~30%**.
* **Top Genres:** **International Movies**, **Dramas**, and **Comedies** dominate the platform, highlighting Netflix's strong focus on global entertainment.
* **Top Content Producers:** The **United States** leads content production by a large margin, followed by **India** and the **United Kingdom**.
* **Peak Years:** **2018** saw the highest number of original title releases (`release_year`), while **2019** had the largest volume of content added to the platform (`year_added`).
* **Content Growth Over Time:** Netflix scaled rapidly between **2015 and 2019**, followed by a slowdown around **2020–2021** (coinciding with global production delays) alongside steady investment in TV series.
* **Bonus — Top 5 Genre Trends:** International Movies and Dramas drove the steepest growth during Netflix's 2016–2019 expansion.
* **Bonus — Movie Duration Trends:** Average movie runtimes have steadily shortened over the decades—from roughly **~120 minutes in the 1960s** down to **~93–98 minutes** in modern releases.

---

## Tech Stack
* **Language:** Python 3
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

---

## Repository Structure
```text
netflix-data-analysis/
│
├── data/
│   └── netflix_titles.csv        # Kaggle Netflix dataset
├── notebooks/
│   └── netflix_analysis.ipynb    # Full EDA code, visualizations, and insights
└── README.md                     # Project overview and summary
```

---

## Dataset
* **Source:** [Netflix Movies and TV Shows on Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

---

## How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/netflix-data-analysis.git
   cd netflix-data-analysis
   ```
2. Install the required dependencies:
   ```bash
   pip install notebook pandas numpy matplotlib seaborn
   ```
3. Launch Jupyter Notebook and open `notebooks/netflix_analysis.ipynb`:
   ```bash
   jupyter notebook
   ```