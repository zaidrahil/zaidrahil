# Pandas Learning Path

A beginner-friendly pandas course with five ordered notebooks. Each lesson explains the theory and purpose of the pandas methods before showing corrected, self-contained examples. The original raw notebooks are preserved in [archive/original-notebooks](archive/original-notebooks/).

## Lessons

1. [Load and inspect data](notebooks/01-loading-and-inspecting.ipynb) — `read_csv`, `head`, `info`, `shape`, and column types.
2. [Series and DataFrames](notebooks/02-series-and-dataframes.ipynb) — create tabular data, select columns, and use labels and indexes.
3. [Filter rows and columns](notebooks/03-filtering-data.ipynb) — Boolean masks, `loc`, `isin`, and combined conditions.
4. [Update data](notebooks/04-updating-data.ipynb) — rename labels, assign values, transform columns, and remove rows.
5. [Analyze and clean](notebooks/05-analysis-and-cleaning.ipynb) — summary statistics, `groupby`, missing values, and data types.

The explanations in [the learning guide](docs/learning-guide.md) describe what the key methods do, why to use them, and common mistakes.

## Setup

Install Python 3 and pandas:

```bash
python -m pip install pandas jupyter
```

Start Jupyter from this repository folder with `jupyter notebook` or open the notebooks in VS Code. Run cells from top to bottom because later examples reuse earlier variables.

## Optional survey data

Several examples use the Stack Overflow 2019 developer survey. Download the response CSV and its schema CSV from the official survey download page and place them in `data/` as `survey_results_public.csv` and `survey_results_schema.csv`. The response CSV is large and is excluded from version control. Small in-notebook examples do not need these files.

## Notebook habits

- Read a lesson's Markdown cells before running its code.
- Inspect `df.shape`, `df.dtypes`, and `df.head()` before transforming a dataset.
- Prefer `df.loc[condition, columns]` when selecting by labels or conditions.
- Keep a copy of raw data before making many changes.
- Check the result after each update so you know which rows or columns changed.

