# Football Player Rating Prediction (Python, scikit-learn, Power BI)

Final project of the Daneshkar Data Analytics Bootcamp. The project covers cleaning, exploratory analysis and a regression model that predicts a player's match rating from match statistics.

## Data

- 173,587 player-match records and 63 columns from 2025 matches across many leagues
- **The raw data is not included in this repository.** The notebook keeps its analysis outputs (aggregated tables and charts), so the results can be read on GitHub without running it.

## Data cleaning

Each column's missing values were handled according to what they actually meant:

| Case | Decision |
|---|---|
| Attempt columns with no zeros (crosses, dribbles, long balls, duels) | NaN means no attempt was made, so counts were filled with 0. The success-rate columns (0 ÷ 0) were dropped. |
| Stats missing only for goalkeepers (goals, assists, shots, etc.) | These stats are not recorded for goalkeepers, so they were filled with 0. |
| 253 missing match results | Recalculated from home and away scores instead of being dropped. |
| Missing minutes played (1.1%) | Truly missing, so they were filled with the median, separately for goalkeepers and outfield players. |

There were no duplicates. Outliers were detected with IQR and z-scores but kept, because they reflect real performances such as a hat-trick. Logical checks, for example accurate passes greater than total passes, found no impossible values.

## Key findings

- Players on winning teams average a rating of **7.18**, against 6.80 for a draw and 6.38 for a loss. The team result affects individual ratings.
- Goal difference, goals, touches and duels won have the strongest positive correlation with rating.
- Players with very few minutes stay close to the average rating, because they have little chance to influence the game.

## Model

80/20 train-test split:

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Baseline (predict mean) | 0.601 | 0.751 | 0.000 |
| Linear Regression | 0.242 | 0.355 | 0.777 |
| **Gradient Boosting** | **0.158** | **0.257** | **0.883** |

Gradient Boosting captures non-linear effects, for example the different impact of a first and a third goal. Its residuals are centred on zero. Permutation importance was used to rank the features the model relies on most.

## Power BI

The cleaned dataset was exported to CSV and used to build a Power BI dashboard. The `.pbix` file is not shared because it contains the raw data.

![Power BI dashboard – overview](images/dashboard.png)

![Power BI dashboard – top players](images/players.png)

## How to run

Install `pandas numpy matplotlib seaborn scikit-learn`, place `football_player_rating_dataset.csv` next to the notebook, and run all cells.
