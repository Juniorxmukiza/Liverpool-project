# Life After Klopp: Liverpool FC Performance Analysis (2023/24 vs 2024/25)

## Overview
A comparison of Liverpool's final Premier League season under Jürgen Klopp and first season under Arne Slot. The objective is to understand how points, goals and home and away results differed.

## Data and method
Match results from [Football-Data.co.uk](https://www.football-data.co.uk/). The two season CSV files are in the repository root. Using Python and pandas, filter Liverpool matches, derive goals for and against, result, venue, points and cumulative points, then compare seasons using Matplotlib and Seaborn.

## Findings
- Away win rate increased from approximately 47% to 58%.
- Goals scored and conceded per game were similar across the two seasons.
- Cumulative points illustrate how the seasons developed differently.

![Cumulative points](points_trajectory.png)
![Home and away performance](home_away.png)

## Reproduce the analysis
Clone the repository, open a terminal in its root and run:

```bash
python -m pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Run the notebook cells in order. The repository includes the CSV inputs and exported charts.

## Limitations
Two seasons alone cannot establish causality. Match results do not capture chance quality or individual player performance.

## Author
Junior Mukiza | [Portfolio](https://juniorxmukiza.github.io/Portfolio/)
