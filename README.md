# Visualizing Reality

Charts and trends I find interesting, built from open-source data downloaded
from the internet. Expect a strong lean towards **history**, **politics** and
**India**.

## Repository layout

```
Visualizing_reality/
├── notebooks/   # Jupyter notebooks, one per topic or question
├── data/        # Raw datasets as downloaded (see data/README.md)
└── README.md
```

## Notebooks

| Notebook | Topic | Data source(s) |
|----------|-------|----------------|
| Historical_GDP.ipynb | GDP per capita, total GDP and population of G7 and BRICS countries over time | Maddison Project Database 2023 |

## Data sources

Every dataset in `data/` is open data. Each one is listed in
[`data/README.md`](data/README.md) with where it came from, when it was
downloaded and its licence.

## Conventions

- Notebooks read from `data/` with relative paths (`../data/...`), so they run
  from a fresh clone.
- Raw files in `data/` are never edited by hand; any cleaning happens in the
  notebook.
