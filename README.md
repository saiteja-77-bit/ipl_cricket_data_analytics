# IPL Cricket Data Analytics Project

## Project Overview
This project analyzes ball-by-ball Indian Premier League (IPL) cricket data using Python. It explores batting and bowling performance, identifies leading players, and presents key findings through data visualizations.

## Objectives
- Analyze individual batting performances.
- Identify the top run scorers.
- Identify leading wicket-takers.
- Analyze players' four-hitting and six-hitting performances.
- Compare batting strike rates.
- Understand the distribution of runs scored through boundaries and other scoring shots.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
The project uses IPL men's ball-by-ball cricket data from Cricsheet.

Dataset source: https://cricsheet.org/downloads/ipl_male_csv2.zip

## Project Structure

```text
ipl_cricket_data_analytics/
│
├── dataset/
│   └── IPL dataset files
│
├── notebook/
│   └── IPL_Data_Analysis.ipynb
│
├── visualizations/
│   ├── top_10_batsmen.png
│   ├── top_10_bowlers.png
│   ├── top_10_six_hitters.png
│   ├── top_10_four_hitters.png
│   ├── top_10_strike_rate.png
│   └── ipl_run_distribution.png
│
├── README.md
└── requirements.txt
```

## Key Analysis
1. Top 10 batsmen by total runs.
2. Top 10 bowlers by credited wickets.
3. Top 10 six hitters.
4. Top 10 four hitters.
5. Top 10 players by batting strike rate, with a minimum qualification of 500 balls faced.
6. IPL run distribution through fours, sixes, and other runs off the bat.

## Visualizations
The project includes bar charts and a pie chart to communicate player performance and run distribution.

## Tools and Skills Demonstrated
- Data cleaning and exploration
- Data manipulation using Pandas
- Grouping and aggregation
- Sorting and filtering
- Statistical calculations
- Data visualization
- Exploratory Data Analysis (EDA)

## Conclusion
This project demonstrates how Python-based data analysis can be used to explore cricket performance data and communicate meaningful insights through visualizations.