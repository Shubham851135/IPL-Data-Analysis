# 🏏 IPL Data Analysis Dashboard (2008–2017)

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-yellow?style=for-the-badge&logo=powerbi)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📌 Project Overview

An end-to-end data analysis project on **16 seasons of IPL cricket data (2008–2017)**, covering **633 matches** across **30 cities** and **12 teams**. This project explores team performance, player statistics, toss impact, and seasonal trends using Python for data analysis and Power BI for interactive dashboards.

---

## 🎯 Problem Statement

> *"Can we uncover hidden patterns in IPL data that explain team success, player dominance, and match outcomes — and present them in an interactive business dashboard?"*

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python | Data cleaning, EDA, visualizations |
| Pandas & NumPy | Data manipulation and aggregation |
| Matplotlib & Seaborn | Charts and visual analysis |
| Power BI | Interactive 2-page dashboard |
| Jupyter Notebook | Analysis environment |
| Git & GitHub | Version control and portfolio |

---

## 📂 Project Structure

```
IPL-Data-Analysis/
│
├── data/
│   ├── matches.csv                  # Raw matches data
│   ├── deliveries.csv               # Raw ball-by-ball data
│   ├── matches_cleaned.csv          # Cleaned matches data
│   ├── deliveries_cleaned.csv       # Cleaned deliveries data
│   ├── team_wins.csv                # Summary: wins per team per season
│   ├── toss_analysis.csv            # Summary: toss vs match result
│   ├── top_batsmen.csv              # Summary: runs per batsman
│   ├── top_bowlers.csv              # Summary: wickets per bowler
│   ├── venues.csv                   # Summary: matches per venue
│   ├── season_summary.csv           # Summary: season-wise stats
│   └── player_of_match.csv          # Summary: POTM awards
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb       # Data cleaning & preprocessing
│   ├── 02_eda_analysis.ipynb        # EDA + 9 visualizations
│   └── 03_powerbi_prep.ipynb        # Summary tables for Power BI
│
├── dashboard/
│   └── IPL_Dashboard.pbix           # Power BI dashboard file
│
├── images/
│   ├── 01_team_wins.png
│   ├── 02_toss_impact.png
│   ├── 03_toss_decision.png
│   ├── 04_top_batsmen.png
│   ├── 05_top_bowlers.png
│   ├── 06_runs_per_season.png
│   ├── 07_top_venues.png
│   ├── 08_potm_awards.png
│   ├── 09_orange_cap.png
│   ├── dashboard_page1.png          # Power BI Page 1 screenshot
│   └── dashboard_page2.png          # Power BI Page 2 screenshot
│
└── README.md
```

---

## 📊 Dataset

| Detail | Info |
|--------|------|
| Source | [Kaggle — IPL Dataset by Manasgarg](https://www.kaggle.com/datasets/manasgarg/ipl) |
| Seasons | 2008 – 2017 |
| Total Matches | 633 |
| Files | matches.csv + deliveries.csv |

---

## 🔍 Key Insights Discovered

### 🏆 Team Performance
- **Mumbai Indians** are the most successful IPL team with the highest number of wins across all seasons
- **Chennai Super Kings** and **Kolkata Knight Riders** consistently finish in the top 3
- Season 2013 had the most matches (76) — peak of IPL popularity

### 🎲 Toss Analysis
- Winning the toss gives only a **51.34% chance** of winning the match
- This proves that **toss is NOT a significant advantage** — team skill matters more
- Teams that chose to **field after winning toss** had a slight edge

### 🏏 Batting Highlights
- **SK Raina** is the all-time leading run scorer (2008–2017) — true Mr. IPL!
- **V Kohli** and **RG Sharma** follow closely in the top 3
- Top 10 batsmen collectively scored over **35,000 runs**

### 🎳 Bowling Highlights
- **SL Malinga** is the highest wicket-taker with 150+ wickets
- **A Mishra** and **Harbhajan Singh** are the top spin bowlers
- Total wickets taken across all seasons: **6,683**

### 🌟 Player of the Match
- **CH Gayle** won the most Player of the Match awards (20)
- **YK Pathan** and **AB de Villiers** follow with 15–16 awards each

---

## 📈 Visualizations

### Python EDA Charts

| Chart | Insight |
|-------|---------|
| Team Wins Bar Chart | MI dominates across all seasons |
| Toss Impact Pie Chart | 51% toss winners win — barely matters |
| Toss Decision Analysis | Fielding first is slightly better |
| Top 10 Batsmen | SK Raina leads with 4500+ runs |
| Top 10 Bowlers | Malinga leads with 150+ wickets |
| Runs Per Season Trend | Peak in 2012–2013, then stabilized |
| Top Venues | Wankhede & Eden Gardens host the most |
| Player of the Match | Gayle dominates with 20 awards |
| Orange Cap Per Season | Different winners each season |

### Power BI Dashboard

**Page 1 — IPL Overview**
> 📸<img width="1015" height="574" alt="Screenshot 2026-05-31 001213" src="https://github.com/user-attachments/assets/f818ffe3-5f7c-4aee-9e25-3f784cb0f4c9" />

**Page 2 — Player Stats**
> 📸 <img width="1018" height="574" alt="Screenshot 2026-05-31 001232" src="https://github.com/user-attachments/assets/c669bc25-bda8-48c7-8b64-84f4a33737ef" />


---

## ▶️ How to Run This Project

### Prerequisites
```bash
pip install pandas matplotlib seaborn jupyter notebook openpyxl
```

### Steps
```bash
# 1. Clone the repository
git clone https://github.com/Shubham851135/IPL-Data-Analysis.git

# 2. Navigate to project folder
cd IPL-Data-Analysis

# 3. Open Jupyter Notebook
jupyter notebook

# 4. Run notebooks in order:
#    01_data_cleaning.ipynb  →  02_eda_analysis.ipynb  →  03_powerbi_prep.ipynb

# 5. Open dashboard/IPL_Dashboard.pbix in Power BI Desktop
```

---

## 💡 Skills Demonstrated

- ✅ Data Cleaning & Preprocessing (handling nulls, fixing inconsistencies)
- ✅ Exploratory Data Analysis (EDA)
- ✅ Data Aggregation & Grouping with Pandas
- ✅ Data Visualization with Matplotlib & Seaborn
- ✅ Business Intelligence Dashboard with Power BI
- ✅ Deriving actionable insights from raw data
- ✅ End-to-end project documentation

---

## 👨‍💻 Author

**Shubham Kumar**
- 📧 sks07y@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/shubham-kumar-br09)
- 🐙 [GitHub](https://github.com/Shubham851135
