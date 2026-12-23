# Pandas learning guide

Pandas provides labeled data structures for tabular analysis. Import it by convention as `pd`. A `DataFrame` is a table with labeled rows and columns; a `Series` is one labeled column.

## 1. Load and inspect a table

```python
import pandas as pd

df = pd.read_csv("data/survey_results_public.csv")
print(df.head())
print(df.shape)
df.info()
```

- `pd.read_csv(path)` reads a delimited text file and returns a DataFrame. The path is relative to the current working directory.
- `head(n=5)` previews the first rows. Use `tail()` for the last rows.
- `shape` is a tuple `(row_count, column_count)`.
- `columns` lists column labels; `dtypes` reports each column's stored type.
- `info()` summarizes columns, non-missing counts, and data types. It prints a report and returns `None`.
- `describe()` calculates useful descriptive statistics for numeric columns by default.

Inspect first because CSV files can contain missing values, mixed types, or labels that differ from what you expect.

## 2. Series, DataFrames, and labels

```python
people = {
    "name": ["Zaid", "Rahil", "Ayaan"],
    "age": [18, 19, 20],
    "email": ["z@example.com", "r@example.com", "a@example.com"],
}
df = pd.DataFrame(people)
age = df["age"]
```

`pd.DataFrame(mapping)` uses mapping keys as column labels and values as column data. `df["age"]` returns a Series. Select multiple columns with a list of labels: `df[["name", "email"]]` (the outer list asks for a DataFrame containing those columns).

Rows have an index. By default, pandas assigns labels starting at 0. `set_index("email")` uses a column's values as row labels; `reset_index()` restores the default integer index. Index labels are useful for alignment and lookup, but can be duplicated, so inspect them when they matter.

## 3. Select data with `loc` and `iloc`

- `loc[row_labels, column_labels]` selects by labels and supports Boolean conditions.
- `iloc[row_positions, column_positions]` selects by zero-based integer positions.

```python
df.loc[0:2, ["name", "age"]]  # label-based; label slice end is included
df.iloc[0:2, 0:2]              # position-based; slice end is excluded
```

The different slice rules are a frequent source of confusion. Prefer explicit column labels when code should remain understandable after column order changes.

## 4. Filter rows with conditions

A comparison such as `df["age"] >= 18` produces a Boolean Series, one True/False value per row. Pass it to `loc` to choose matching rows:

```python
adults = df.loc[df["age"] >= 18, ["name", "age"]]
```

Combine conditions with `&` (and), `|` (or), and `~` (not). Put each comparison in parentheses because Python operator precedence can otherwise change the meaning:

```python
selected = df.loc[(df["age"] >= 18) & (df["name"] != "Zaid")]
```

`Series.isin(values)` tests membership and is clearer than a long chain of equality comparisons:

```python
countries = df.loc[df["Country"].isin(["India", "Canada"])]
```

Use `value_counts()` to count distinct values. `value_counts(normalize=True)` returns proportions instead of raw counts. Missing values are excluded by default; pass `dropna=False` to include them.

## 5. Update rows and columns

Assigning to a column creates or replaces that column:

```python
df["age_next_year"] = df["age"] + 1
df = df.rename(columns={"name": "first_name"})
```

`rename(columns=...)` changes selected column labels. `columns.str.lower()` or `columns.str.replace(...)` can standardize many labels at once. Use `loc` for deliberate row and cell updates:

```python
df.loc[df["age"] < 18, "age_group"] = "minor"
```

Avoid chained expressions like `df[condition]["column"] = value`; they may update a temporary object rather than the original table. `df.loc[condition, "column"] = value` makes the target clear.

`apply(function)` calls a function along a Series or DataFrame axis. For ordinary arithmetic, prefer vectorized expressions such as `df["age"] + 1`, which are easier to read and usually faster. For element-wise DataFrame functions, newer pandas versions use `DataFrame.map`; older notes may show `applymap`, which has been deprecated in recent pandas releases.

## 6. Summarize and group

`groupby(keys)` splits rows into groups, applies a calculation, and combines results. This is often described as split–apply–combine:

```python
by_country = df.groupby("Country")["ConvertedComp"]
summary = by_country.agg(["count", "median", "mean"])
```

`agg` calculates one or more summary functions. `count` excludes missing values; `size` counts rows including missing values. A group key such as a country becomes the index of the result. Use `.reset_index()` if you want the group key back as a regular column.

For text questions, use string methods such as `series.str.contains("Python", na=False)`. `na=False` treats missing text as not matching, avoiding an unknown result in the mask.

## 7. Handle missing and inconsistent values

Missing data may be represented by `NaN`, `None`, or a domain-specific placeholder such as `"Missing"`. Normalize placeholders before calculating:

```python
import numpy as np

df = df.replace(["NA", "Missing"], np.nan)
missing_by_column = df.isna().sum()
```

- `isna()` returns a Boolean mask; `.sum()` counts missing cells in each column.
- `dropna()` removes rows or columns with missing values. Choose `axis`, `how`, or `subset` deliberately; dropping rows can discard useful data.
- `fillna(value)` replaces missing values. A single fill value is not always appropriate for every column.
- `replace(old, new)` replaces values that are present but inconsistent or encoded as text.
- `astype(type)` converts a column when its values can be represented by that type. Clean strings such as `"Less than 1 year"` before converting a numeric column.

Before cleaning, decide what a missing value means for the question. Do not fill missing values with zero unless zero is a meaningful value in that context.

## 8. Reliable workflow and common mistakes

1. Load data and inspect `head`, `shape`, `info`, and `isna().sum()`.
2. Select a small subset and check that its labels and row count are expected.
3. Clean values and types explicitly.
4. Add derived columns or group summaries.
5. Compare the output to the original data and explain the result in plain language.

Common errors:

- A `KeyError` often means a label is misspelled or contains extra spaces. Print `df.columns`.
- A `TypeError` in a calculation may mean a numeric column was loaded as text. Check `dtypes` and clean before conversion.
- A filter with `and`/`or` raises an ambiguous truth-value error. Use `&`/`|` with parentheses for Series.
- A slice with `loc` includes its ending label; `iloc` excludes its ending position.
- A hard-coded absolute file path only works on one machine. Prefer a project-relative path and document any optional data files.

## Practice

1. Build a three-row DataFrame and report its shape, dtypes, and missing-value counts.
2. Select adults from two countries using `loc`, `&`, and `isin`.
3. Add a new column based on an existing numeric column, then verify its values.
4. Group by a category and calculate the count and median of a numeric measure.
5. Replace a placeholder with `np.nan`, inspect the missing count, and compare `dropna` with `fillna`.

