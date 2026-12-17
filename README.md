# BUS 3392: Steam Games Data Exploration and Transformation

**Author:** Emily Lopez
**Course:** BUS 3392, Group Project (completed individually)

## Data

- **Source:** `steam_games.csv` from Kaggle, [Steam Games Dataset (hubertsidorowicz)](https://www.kaggle.com/datasets/hubertsidorowicz/steam-games-dataset-daily-updates)
- **Downloaded:** December 2, 2026 (the dataset updates daily, so results are tied to this date)
- **Raw size:** 152,192 games, 42 columns
- **After cleaning:** 54,720 games
- The CSV is not stored in this repo because it is larger than GitHub's 100 MB file limit.

## How to run

1. Download `steam_games.csv` from the Kaggle link above.
2. Upload it to Google Drive at `MyDrive/BUS3392Project/steam_games.csv`.
3. Open `BUS3392Project_clean.ipynb` in Google Colab.
4. Choose **Runtime → Restart session and run all**.

## Files

| File | What it is |
|---|---|
| `BUS3392Project_clean.ipynb` | Full analysis notebook (cleaning + RQ1–RQ4) |
| `Steam_Popularity_OnePager.pdf` | One-page summary of findings |
| `README.md` | This file |

## Notebook structure

| Part | Contents |
|---|---|
| 1 | Load the data |
| 2 | Explore the raw data (missing values, duplicates, column formats) |
| 3 | Clean the data (Steps 3a–3f) |
| 4 | Create new variables (release year, positive %, price tier) |
| 5 | RQ1: Defining popularity, free vs. paid |
| 6 | RQ2: Genres, categories, and genre × play style combinations |
| 7 | RQ3: Older vs. newer games |
| 8 | RQ4: Do the metrics agree? (correlations) |

## Where each programming requirement appears

| Requirement | Where in the notebook |
|---|---|
| 1. Reading a `.csv` file | Part 1: `pd.read_csv(...)` |
| 2. Cleaning / filtering | Part 3: dropped missing names/dates and delisted games, filled missing recommendations, parsed two owner formats, applied a 10-review minimum, removed duplicate names and non-game software |
| 3. Lists, tuples, or dictionaries | Step 3d: `genres_list` and `categories_list` (Python lists); Step 3f: `software_genres` (set); Part 5: `results` dictionary for free vs. paid |
| 4. For / while loops | Step 3c (review cutoff comparison), Steps 3d and 3f (looping through genre lists), Part 5 (top-10 lists and free vs. paid stats), Part 8 (heatmap labels) |
| 5. `if…elif…else` | Part 4: `price_tier()`; Part 7: `era()`; Part 8: `rating_group()` |
| 6. One-page report | `Steam_Popularity_OnePager.pdf` |

## GitHub workflow

- **`emily-branch`**: analysis notebook (cleaning and RQ1–RQ4)
- **`emily-report`**: one-page report
- Both branches were reviewed (Files changed / diff) and merged into **`main`** through pull requests.

## Key findings

- **Popularity:** Free games reach 2.6x more owners on average; paid games are rated slightly higher (77.6% vs. 76.2% positive).
- **Genres:** Indie is 73% of games but among the least popular; adding co-op is linked to large popularity gains (Simulation 0.41 → 0.65).
- **Age:** Newer games are rated highest (82% for 2022–26); ratings dipped to 72% for 2013–17.
- **Metrics:** Reviews, recommendations, and owners agree; review quality has almost no link to reach.
