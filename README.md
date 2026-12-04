# Movie Critic Rating Prediction

## Project Purpose

This project explores movie data and builds linear regression models to predict critic ratings using information assumed to be available before release, including runtime, MPAA rating, genres, and release timing.

The analysis covers data cleaning, exploratory analysis, feature engineering, model evaluation, and data leakage. Movies released before 2010 form the training set, while movies released in 2010 or later form the test set.

## Repository Contents

| File or folder | Description |
|---|---|
| `notebooks/01_gather_data.ipynb` | Retrieves the five source tables from PostgreSQL and saves raw CSV files. |
| `notebooks/02_cleaning_eda.ipynb` | Cleans and combines the tables into one row per movie and explores the data. |
| `notebooks/03_feature_engineering.ipynb` | Creates the temporal split, engineers features, and saves the prepared training and test datasets. |
| `notebooks/04_modeling_insights.ipynb` | Fits and evaluates models, examines director track records and leakage, and presents the executive summary. |
| `data/raw/` | Source tables: movies, genres, directors, movie-director relationships, and ratings. |
| `data/processed/` | Cleaned movie data and prepared training and test datasets. |
| `requirements.txt` | Python dependencies and their versions. |
| `.env.example` | Template for database connection settings. |
| `.gitignore` | Excludes credentials, virtual environments, and temporary files. |

## Environment Setup

The project was developed using **Python 3.14**.

1. Clone or download this repository and open a terminal in its root folder.

2. Create and activate a virtual environment:

   ```bash
   python3.14 -m venv .venv
   source .venv/bin/activate
   ```

   On Windows, activate it with:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

3. Install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start Jupyter from the `notebooks/` folder:

   ```bash
   cd notebooks
   jupyter notebook
   ```

5. Select the Python kernel associated with `.venv`.

## Running the Project

Raw CSV files are included, so database access is unnecessary to reproduce the cleaning, analysis, and modeling.

Run all cells in each notebook from top to bottom, in this order:

1. `02_cleaning_eda.ipynb`
2. `03_feature_engineering.ipynb`
3. `04_modeling_insights.ipynb`

Keep the existing folder structure. The notebooks use paths such as `../data/raw/` and `../data/processed/`, so their working directory must be `notebooks/`.

### Optional: Retrieve the Source Data Again

To rerun `01_gather_data.ipynb`, you need authorized access to the course PostgreSQL database.

From the repository root, copy the environment template:

```bash
cp .env.example notebooks/.env
```

Fill in `notebooks/.env` with your database connection settings. Connect to the required campus network or VPN if necessary, then run notebook 01 before notebooks 02–04.

## Peer Review (Extra Credit #2)

Partner: [@yfchenmlds27](https://github.com/yfchenmlds27)

| Contribution | Issue | Pull Request |
|---|---|---|
| Received: repair garbled accented characters | [Issue #1](https://github.com/zhenglin0619/movie-critic-rating-prediction/issues/1) | [PR #2](https://github.com/zhenglin0619/movie-critic-rating-prediction/pull/2) |
| Given: normalize mixed audience-rating scales | [Issue #1](https://github.com/yfchenmlds27/mlds422-final-project/issues/1) | [PR #2](https://github.com/yfchenmlds27/mlds422-final-project/pull/2) |

