# 🏀 NBA Player Points Predictor

A machine learning project that predicts NBA player points for upcoming games using historical game logs and opponent defensive data.

## Overview

This project pulls real-time NBA data via the `nba_api` library, engineers features from player game logs, and trains regression models to predict how many points a player will score in their next game.

Built as a learning-oriented side project — the goal is to develop ML intuition step by step, not just get a black box that spits out numbers.

## Results

Tested on the 2025-26 NBA season. Best model achieves **~4.87 MAE** (mean absolute error), meaning predictions are off by ~5 points on average. Real-world testing on 3 games showed an average error of ~2 points.

| Player | Predicted | Actual | Diff |
|---|---|---|---|
| Scottie Barnes | 17.9 | 17 | -0.9 |
| Jalen Brunson | 25.7 | 23 | -2.7 |
| Jamal Murray | 24.5 | 22 | -2.5 |

## Project Structure

```
├── README.md
├── requirements.txt
├── data/                        # Raw and processed data (not tracked in git)
└── notebooks/
    ├── 01_data_collection.ipynb # Data pulling, EDA, and feature engineering
    └── 03_modeling.ipynb        # Model training and evaluation
```

## Features Used

| Feature | Description |
|---|---|
| `rolling_avg_5` | Average points over last 5 games |
| `rolling_avg_10` | Average points over last 10 games |
| `season_avg` | Season average up to that game |
| `rest_days` | Days since last game |
| `is_home` | Home (1) or away (0) |
| `OPP_DEF_RATING` | Opponent's defensive rating |
| `OPP_PACE` | Opponent's pace |

All rolling features use `shift(1)` to prevent data leakage.

## Models

- **Linear Regression** — simple baseline, MAE ~4.86
- **XGBoost** — MAE ~4.87
- **Ensemble** — average of both models, used for real predictions

## Setup

```bash
pip install nba_api pandas scikit-learn xgboost matplotlib
```

Then run the notebooks in order:
1. `01_data_collection.ipynb` — pulls data and engineers features
2. `03_modeling.ipynb` — trains models and makes predictions

## Known Limitations

- No injury data — a player being out affects teammates' scoring significantly
- Blowout games skew actual points down (players get pulled early)
- Team-level opponent features don't capture individual matchup dynamics

## V2 Plans

- [ ] NLP sentiment scoring from NBA news headlines
- [ ] Tanking team flags for teams not playing to win
- [ ] Player-vs-opponent historical matchup features
- [ ] Predict rebounds and assists in addition to points
- [ ] Web interface for easy predictions
