# Netflix Content Strategy: Exploratory Data Analysis & Visualization

## Project Overview
With over 8,800 titles and a global subscriber base exceeding 222 million, Netflix faces constant decisions around what content to produce next and how to tailor its catalog for international markets. This project explores Netflix's movie and TV show listings to uncover patterns in content types, regional preferences, release timing, genres, and talent partnerships.

## Business Problem
Analyze Netflix's catalog data to generate data-backed recommendations on:
1. Which types of shows and movies Netflix should prioritize for production.
2. How Netflix can strategically expand its business across different countries.

## Dataset
The dataset (`netflix.csv`) contains 8,807 records across 12 attributes detailing the catalog up to mid-2021:
* **Identifiers & Titles:** `show_id`, `type` (Movie or TV Show), `title`, `description`
* **People & Origin:** `director`, `cast`, `country`
* **Dates & Classification:** `date_added`, `release_year`, `rating`, `duration`, `listed_in` (genres)

## Methodology & Workflow
1. **Data Cleaning & Preprocessing:** Handled missing values across `director` (~30%), `cast` (~9.4%), and `country` (~9.4%) by labeling them appropriately without losing core records, while dropping negligible nulls in `date_added`, `rating`, and `duration` (leaving 8,790 clean records). Standardized date formats and extracted year, month, day of month, and weekday features.
2. **Data Unnesting:** Split and exploded comma-separated strings in `country`, `listed_in`, `director`, and `cast` to perform accurate frequency and bivariate analyses.
3. **Outlier & Distribution Analysis:** Used IQR filtering on `release_year` (identifying 717 older classic titles) alongside histograms, KDE plots, count plots, box plots, and word clouds to evaluate duration, ratings, and regional trends.

## Key Insights from the Data
* **Movies Dominate the Catalog:** Movies make up 69.69% (6,126 titles) of the library, while TV Shows account for 30.31% (2,664 titles).
* **Growth Peaked in 2019:** Content additions grew rapidly starting in 2014 and peaked in 2019, followed by a 6.8% drop in 2020 and a 20.3% drop in 2021, aligning with COVID-19 production delays and increased competition from platforms like Disney+.
* **Regional Content Preferences:**
  * **United States:** Accounts for 37% of all content listings, heavily led by movies.
  * **India:** Second largest contributor (10%), where movies outnumber TV shows by roughly 11 to 1.
  * **Japan & South Korea:** Unlike Western markets and India, TV shows outnumber movies in both countries due to strong demand for anime and K-dramas.
* **Runtime & Season Norms:** 64.23% of movies run between 80 and 120 minutes (median: 98 minutes). For TV shows, 67.23% have only 1 season (median: 1 season), pointing to high early cancellation rates or limited-series formats.
* **Audience & Genre Focus:** Mature and teen ratings lead the catalog (`TV-MA` at 36.5% and `TV-14` at 24.5%). International Movies/TV Shows, Dramas, and Comedies are the top-performing genres, whereas Stand-Up Comedy, TV Thrillers, and Classic & Cult TV have low representation.
* **Release & Acquisition Cadence:** Most titles are added to Netflix within 0.6 years of their original release. Content drops spike on the 1st and 15th of each month, with **Friday** being the primary weekly launch day.

## Strategic Recommendations
1. **Tailor Production by Region:**
   * **India:** Double down on Bollywood and regional feature films, partnering with frequent high-output Indian actors (e.g., Anupam Kher, Shah Rukh Khan, Akshay Kumar).
   * **Japan & South Korea:** Prioritize serialized TV investments in anime and K-dramas rather than standalone films.
   * **United States:** Differentiate from family-focused competitors like Disney+ by leaning into adult-rated (`TV-MA`, `R`) series.
2. **Rebalance Movie-to-Series Ratio:** Gradually shift the catalog from a 70:30 split toward a 60:40 Movie-to-TV Show ratio over three years, committing to multi-season renewals (2 to 3 seasons) for top-performing shows to improve long-term subscriber retention.
3. **Standardize Content Durations:** Keep mainstream movies within the 80 to 120-minute window and cap children's films under 90 minutes, where viewer expectations are tightly clustered.
4. **Optimize the Release Calendar:** Maintain a target of acquiring new releases within 6 to 7 months of launch, scheduling major catalog drops on the 1st and 15th of the month and flagship premieres on Fridays.
5. **Expand Underutilized Genres:** Increase investments in high-engagement niche categories like TV Thrillers and Stand-Up Comedy to capture underserved audiences.

## Tech Stack
* **Language:** Python 3
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, WordCloud

## Repository Structure
```text
├── Netflix_Content_Analysis.ipynb   # Complete Jupyter Notebook with code, plots, and observations
├── Netflix_Case_Study_Report.pdf    # Exported PDF report of the full analysis
├── netflix.csv                      # Raw dataset
└── README.md                        # Project documentation and executive summary
