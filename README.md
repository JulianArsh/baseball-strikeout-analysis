
# ⚾ Baseball Strikeout Analysis (1871–2020)

## Project Overview

This project explores historical trends in baseball strikeouts using team statistics from the Lahman dataset.

The analysis examines how strikeouts per game have changed throughout baseball history and investigates the performance of the San Francisco Giants compared with the overall league average.

The project uses Python for data cleaning, statistical calculations, exploratory data analysis, and visualization.

## Project Objectives

The main objectives are to:

- Examine historical trends in baseball strikeouts per game.
- Calculate strikeouts per game for individual teams.
- Calculate the overall league strikeout rate for each season.
- Analyze the historical strikeout performance of the San Francisco Giants.
- Compare Giants strikeout rates with the league average.
- Identify differences across historical baseball eras.
- Present findings through meaningful visualizations.

## Dataset

**Source:** Lahman Baseball Database

**Original file:** `teams.csv`

The dataset contains historical team statistics, including:

| Column | Description |
|---|---|
| yearID | Baseball season |
| franchID | Franchise identifier |
| name | Team name |
| G | Games played |
| SO | Strikeouts |

The original dataset contained 2,955 team-season records.

After removing 16 records with missing strikeout values, 2,939 records remained for analysis, covering 1871–2020.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook / DataCamp DataLab
- Git and GitHub

## Project Methodology

### Step 1: Data Loading

Imported the required Python libraries and loaded the baseball team dataset.

### Step 2: Data Cleaning and Preparation

Inspected the dataset for missing values, duplicate records, and invalid values.

Removed the 16 records with missing strikeout values, resulting in 2,939 cleaned records.

### Step 3: Strikeout Rate Calculation

Calculated team strikeouts per game:

Strikeouts per Game = Total Strikeouts / Games Played

Calculated the league strikeout rate using total league strikeouts divided by total team games for each season.

### Step 4: San Francisco Giants Analysis

Filtered the dataset to examine the San Francisco Giants franchise.

Analyzed its historical strikeout performance across 138 seasons, from 1883 to 2020.

### Step 5: Data Visualization

Created visualizations to examine:

- Historical league strikeout trends.
- Giants versus league strikeout rates.
- Annotated historical peak strikeout seasons.
- Distribution of team strikeout rates.
- Giants versus other teams.
- Strikeout rates across five historical eras.
- Differences between Giants and league strikeout rates.

### Step 6: Final Analysis and Reporting

Summarized the key findings, documented project limitations, identified opportunities for further analysis, and exported the final results.

## Key Findings

| Metric | Result |
|---|---:|
| Cleaned team-season records | 2,939 |
| Historical coverage | 1871–2020 |
| Giants seasons analyzed | 138 |
| Giants average strikeouts per game | 4.53 |
| Overall team-season average | 4.93 |
| Giants lowest strikeout rate | 1.58 (1894) |
| Giants highest strikeout rate | 9.06 (2018) |
| League highest strikeout season | 2019 |
| Giants seasons above league average | 53 (38.4%) |
| Giants seasons below league average | 85 (61.6%) |

## Main Findings and Interpretation

The analysis revealed a general upward trend in strikeouts per game throughout baseball history.

The San Francisco Giants generally followed this historical pattern, although their strikeout rates varied across seasons.

The Giants recorded an average of 4.53 strikeouts per game, compared with the overall team-season average of 4.93.

The Giants were below the league average in 85 of the 138 seasons analyzed (61.6%), indicating that they recorded below-average strikeout rates more frequently than above-average rates.

## Visualizations

The project includes visualizations examining historical league trends, Giants-versus-league comparisons, strikeout distributions, historical era differences, and seasonal performance differences.

An exported visualization is included as:

`viz-baseball-strikeouts.png`

## Project Files

```text
baseball-strikeout-analysis/
│
├── teams.csv
├── notebook.ipynb
├── baseball_strikeout_summary.csv
├── giants_league_comparison.csv
├── viz-baseball-strikeouts.png
└── README.md
```

### File Descriptions

- `teams.csv`: Original baseball team dataset.
- `notebook.ipynb`: Complete analysis notebook.
- `baseball_strikeout_summary.csv`: Summary of key analytical findings.
- `giants_league_comparison.csv`: Season-by-season Giants and league comparison.
- `viz-baseball-strikeouts.png`: Exported project visualization.
- `README.md`: Project documentation.

## Project Limitations

- Sixteen records with missing strikeout values were excluded.
- Historical changes in baseball rules, equipment, and playing strategies may affect comparisons across eras.
- The analysis is descriptive and does not establish the causes of changing strikeout rates.
- The detailed franchise analysis focuses on the San Francisco Giants.

## Recommendations for Further Analysis

Future research could:

1. Compare strikeout trends across multiple franchises.
2. Investigate relationships between strikeouts and home runs.
3. Incorporate pitching performance statistics.
4. Examine the influence of historical baseball rule changes.
5. Extend the analysis beyond 2020.
6. Apply regression and time-series forecasting techniques.

## Final Conclusion

This project demonstrated how Python-based data analysis can be used to investigate historical patterns in baseball performance.

Through data cleaning, statistical calculations, exploratory analysis, and visualization, the project identified long-term changes in strikeout rates and evaluated the San Francisco Giants' performance relative to the league average.

The findings provide a useful historical perspective on baseball strikeouts and establish a foundation for further sports data analysis.

---

**Project:** Baseball Strikeout Analysis  
**Period Covered:** 1871–2020  
**Primary Focus:** Historical strikeout trends and San Francisco Giants performance
