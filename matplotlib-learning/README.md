# Matplotlib learning path

A beginner-friendly course for learning to create and explain charts with Matplotlib. Work through the lessons in order; each notebook introduces the idea, explains the functions, shows code, and ends with practice.

## Lessons

1. [Customizing lines and axes](notebooks/01-customizing-lines.ipynb) — figures and axes, line charts, markers, labels, legends, and grids.
2. [Chart types and subplots](notebooks/02-chart-types-and-subplots.ipynb) — bars, scatter plots, histograms, pies, multiple axes, and an optional CSV example.

## Setup

Install Python packages in your environment:

```bash
python -m pip install matplotlib numpy pandas
```

Open the notebooks in Jupyter or VS Code. Run from the repository root for the optional CSV example. The main lessons use small built-in sample data, so the chart concepts remain available even without that file.

## Repository layout

- `notebooks/` — numbered, explained lessons.
- `docs/learning-guide.md` — quick reference and chart selection notes.
- `data/matcsv.csv` — small Pokémon data file used in lesson 2.
- `archive/original-notes/` — preserved copies of the original local notebooks and starter scripts. Use the numbered lessons as the guided course.

## Learning tips

Before running each cell, predict what the chart will show. After running it, change one parameter at a time and explain the effect. Every chart should have a clear purpose, labeled axes with units where possible, and readable text.
