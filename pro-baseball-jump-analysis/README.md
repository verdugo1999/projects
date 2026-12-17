# Jump analysis for professional baseball players

Python code by Alex Verdugo, M.S., for turning force plate jump tests into something a coach can use.

### [Read the report (PDF)](performance-science-report.pdf)

The report turns the notebook results into findings and recommendations for a coaching staff.

| Notebook | What it does |
|---|---|
| [Weekly jump monitoring](weekly-jump-monitoring.ipynb) | Compares each player's weekly jump height, peak power and RSI-modified with his own average. Makes team heatmaps, a weekly team trend and a panel for each player. |
| [Jump vs fastball velocity](jump-vs-velocity.ipynb) | Flags bad weigh-ins, matches each outing with the pitcher's latest jump test, and checks whether jump height and velocity move together. |

**All data here is simulated.** No real player's numbers are included, and the results are not findings about real players.

![Team heatmap of weekly jump height, simulated data](images/team-board.png)

![Pitcher timeline of velocity, jump height and body weight, simulated data](images/pitcher-timeline.png)

**Tools:** Python, pandas, NumPy, SciPy, matplotlib

[Back to all projects](../README.md)
