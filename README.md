# football-analytics
# Does xG predict goals?

Analysing finishing quality across Europe's top 5 leagues 2025/26

## Question
How well does expected goals (xG) predict actual goals scored, 
and which players most outperform or underperform their xG?

## Key Findings
- xG and goals have a correlation of 0.921
- xG explains 85.7% of the variation in goals scored (R²=0.857)
- Harry Kane is the most clinical finisher in Europe, scoring 
  6.5 goals above his xG
- Moise Kean is the most wasteful, underperforming by 7.5 goals

## Data
PERFECT_scouting_data_2026 from Kaggle
1756 outfield players, 500+ minutes played
Europe's top 5 leagues, 2025/26 season

## Tools Used
Python, pandas, matplotlib, seaborn, scipy, scikit-learn

## How to Run
1. Clone the repository
2. Install requirements: pip install pandas numpy matplotlib seaborn scipy scikit-learn
3. Open analysis.ipynb in Jupyter Notebook
4. Run all cells from top to bottom
