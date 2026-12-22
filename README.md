# LAPD Crime Patterns — Exploratory Data Analysis

![Los Angeles skyline](la_skyline.jpg)

Exploratory data analysis of **185,715** Los Angeles Police Department (LAPD) crime records (`2020-01-01` to `2023-07-03`) using `pandas`, `numpy`, `matplotlib`, and `seaborn`.

## Key Findings
- **Peak crime hour:** `12` (12:00 PM)
- **Peak night-crime area (22:00–03:59):** `Central`
- **Most affected victim age group:** `26-34` (`47,470` records), followed by `35-44` (`42,157`) and `45-54` (`28,353`)

## Dataset Note
`crimes.csv` is excluded from this repository because it exceeds GitHub's 25 MB browser upload limit. It is based on publicly available LAPD crime data from **Los Angeles Open Data** (12 columns: `DR_NO`, `Date Rptd`, `DATE OCC`, `TIME OCC`, `AREA NAME`, `Crm Cd Desc`, `Vict Age`, `Vict Sex`, `Vict Descent`, `Weapon Desc`, `Status Desc`, and `LOCATION`).

Executed cell outputs and charts are preserved inside the notebook so you can review the results directly on GitHub.

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/Arun-1405/lapd-crime-patterns-eda.git](https://github.com/Arun-1405/lapd-crime-patterns-eda.git)
   cd lapd-crime-patterns-eda
