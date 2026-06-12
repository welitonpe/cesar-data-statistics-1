# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A Probability & Statistics course workspace (Probabilidade e Estatística, 2026.1-A semester). It contains Jupyter notebooks for hands-on exercises and examples, alongside course slides and PDF exercises.

## Environment

Python 3.11.15 virtual environment at `.venv/`. Activate it before running anything:

```bash
source .venv/bin/activate
```

Key packages already installed: `pandas`, `numpy`, `matplotlib`, `scipy`, `kagglehub` (1.0.2), `jupyterlab`.

## Running notebooks

```bash
source .venv/bin/activate && jupyter lab
```

To run a notebook non-interactively:

```bash
source .venv/bin/activate && jupyter nbconvert --to notebook --execute <notebook.ipynb>
```

## Project layout

- `notebook.ipynb` — personal practice (currently: global mental health dataset from Kaggle via `kagglehub`)
- `arquivo de desenvolvimento de exeplos do professor/` — professor's example notebooks (Titanic dataset, probability concepts)
- `exercicios/` — PDF problem sets (Bayes, conditional probability, sample spaces, random variables)
- `slides/` — course slide decks (PDFs)

## Course topics covered

The notebooks follow this progression: combinatorics → sample spaces & simple probability → union/intersection/complement → conditional probability → Bayes' theorem → discrete random variables (PMF, CDF) → continuous random variables (normal distribution via `scipy.stats.norm`).

The professor's notebook (`arquivo de desenvolvimento de exeplos do professor/Dados_2026_1A.ipynb`) uses Google Colab (`google.colab.drive`); to run it locally, replace the drive mount and CSV path with the local `titanic.csv` in that same folder.
