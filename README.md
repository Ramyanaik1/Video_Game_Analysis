# 🎮 Video Game Sales Analysis

![Python](https://img.shields.io/badge/Python-3.8+-blue) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen) ![scikit-learn](https://img.shields.io/badge/scikit--learn-RandomForest-orange)

An exploratory data analysis and predictive modeling project on **16,598 video
game releases (1980–2020)**, examining genre, platform, publisher, and
regional sales trends, and building a classifier to predict whether a title
becomes a top-selling **"hit"** based on features known at release time.

## Key Highlights

- **16,291 cleaned records** analyzed after dropping incomplete rows
- **Sales peaked in 2008**, near the height of the PS2 / Wii / Xbox 360 generation
- **Action** is the best-selling genre; the **PS2** is the best-selling platform
- **Nintendo** holds all of the all-time top 10 best-selling titles
- **RandomForestClassifier**: finds 66% of "hit" games (top 25% by global sales) with 44% precision, an exploratory result. Its 70% accuracy is below the 75% from always predicting "not a hit"
- **Publisher** is the strongest predictor of hit status (45.6% feature importance), ahead of Platform, Genre, and Year

## Project Structure

```
Video_Game_Analysis/
├── Video Game Sales Analysis.ipynb   # main notebook: wrangling → EDA → modeling
├── Video Game Sales Analysis.pdf     # exported PDF of the notebook
├── data/
│   └── vgsales.csv                   # raw dataset (16,598 records)
├── img/                               # exported charts
│   ├── sales_by_year.png
│   ├── sales_by_genre.png
│   ├── sales_by_platform.png
│   ├── regional_sales_share.png
│   ├── top_publishers.png
│   ├── confusion_matrix.png
│   └── feature_importance.png
├── requirements.txt
└── README.md
```

## Dataset

[Video Game Sales](https://www.kaggle.com/datasets/gregorut/videogamesales)
(Kaggle, scraped from vgchartz.com) — every title with at least 100,000
global copies sold, with regional sales figures in millions of units.

| Column | Description |
|---|---|
| Rank | Overall sales ranking |
| Name | Game title |
| Platform | Console / platform |
| Year | Release year |
| Genre | Game genre |
| Publisher | Publishing company |
| NA_Sales / EU_Sales / JP_Sales / Other_Sales | Regional sales (millions) |
| Global_Sales | Total worldwide sales (millions) |

## Methodology

1. **Data Acquisition & Cleaning** — dropped rows with missing `Year` or `Publisher`; cast `Year` to int.
2. **Exploratory Data Analysis** — sales trends by year, genre, platform, publisher, and region.
3. **Feature Engineering** — labeled titles in the top 25% of `Global_Sales` as `Hit`.
4. **Modeling** — one-hot encoded `Platform`, `Genre`, `Publisher` and combined with `Year` in a `RandomForestClassifier` (`class_weight="balanced"`) inside a scikit-learn `Pipeline`.
5. **Interpretation** — evaluated with a classification report and confusion matrix; ranked feature importances.

## Results Snapshot

| Metric | Value |
|---|---|
| Cleaned records | 16,291 |
| Hit threshold (75th percentile) | 0.48M units |
| Model accuracy | 0.70 |
| Accuracy if always predicting "not a hit" | 0.75 |
| Hit precision | 0.44 |
| Hit recall | 0.66 |
| Top predictor | Publisher (45.6% importance) |

## How to Run

```bash
git clone https://github.com/Ramyanaik1/Video_Game_Analysis.git
cd Video_Game_Analysis
pip install -r requirements.txt
jupyter notebook "Video Game Sales Analysis.ipynb"
```

## Tech Stack

- **pandas** / **numpy** — data manipulation
- **matplotlib** / **seaborn** — visualization
- **scikit-learn** — one-hot encoding, `Pipeline`, `RandomForestClassifier`, evaluation metrics

## Limitations

- The dataset only includes titles with ≥100k copies sold and ends around 2020, so it under-represents the mobile/digital-distribution era.
- "Hit" is a relative, dataset-defined label (top 25% of this dataset), not an absolute commercial threshold.
