# 🏝️ Survivor Contestant Analysis (Seasons 31–50)

An exploratory data analysis of *Survivor* (US) contestants from seasons 31–50, examining how factors like age, profession, and hometown relate to contestant performance.

---

## 📁 Repository Contents

```
├── survivor_analysis.py        # Main analysis script (data collection, cleaning, charts)
├── survivor_contestants.csv    # Cleaned contestant dataset (scraped from Wikipedia)
└── README.md
```

---

## 📊 Project Overview

This project scrapes contestant data from Wikipedia's [List of Survivor (American TV series) contestants](https://en.wikipedia.org/wiki/List_of_Survivor_(American_TV_series)_contestants) and analyzes patterns across 20 seasons of the show.

### Questions Explored

- Does age affect how far a contestant goes?
- Which professions are most represented — and which perform best?
- Where do contestants come from, and does it matter?
- Do students perform differently than working professionals?

### Key Findings

- **Age is not a strong predictor of success.** Finish percentiles are broadly similar across all age groups.
- **Business/consulting professionals are the most represented**, likely due to their comfort with relationship-building and dealmaking.
- **Average contestant age has risen over recent seasons**, possibly reflecting a shift toward returning players.
- **Los Angeles, New York, and Brooklyn** are the most common hometowns, consistent with proximity to entertainment casting pipelines.

---

## 🗃️ Data

- **Source:** [Wikipedia — List of Survivor contestants](https://en.wikipedia.org/wiki/List_of_Survivor_(American_TV_series)_contestants)
- **Method:** Scraped using `requests` and `pandas.read_html()`
- **Seasons covered:** 31–50 (2016–2026)
- **Fields:** Name, Age, Hometown, Profession, Season, Finish placement

The dataset (`survivor_contestants.csv`) is included in this repo. Data was sourced from Wikipedia and is publicly available.

---

## 🛠️ Technologies Used

- **Python 3**
- `pandas` — data cleaning and aggregation
- `numpy` — derived calculations
- `plotly` — interactive visualizations
- `requests` / `BeautifulSoup` — web scraping
- `re` — regex-based text cleaning

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/survivor-analysis.git
   cd survivor-analysis
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy plotly requests beautifulsoup4 lxml
   ```

3. Run the analysis:
   ```bash
   python survivor_analysis.py
   ```

   Charts will open interactively in your browser. The cleaned dataset will be saved as `survivor_contestants.csv`.

---

## 📝 Notes

- No private API keys are used. All data is scraped from publicly available Wikipedia pages.
- Wikipedia table structure may change over time, which could affect scraping. The included CSV reflects the data at time of collection.
