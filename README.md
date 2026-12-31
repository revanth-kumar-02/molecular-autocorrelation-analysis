# Molecular — Autocorrelation (ACF) Analysis

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/revanth-kumar-02/molecular-autocorrelation-analysis/blob/main/molecular_autocorrelation_analysis.ipynb)

## Purpose
Analyze temporal dependence in yearly OpenAlex publication counts for 10 specified author IDs.

## Run
1. Open the notebook using the **Open in Colab** badge above.
2. Run all cells.
3. Enter your OpenAlex API key when prompted. Never commit the key.
4. Review the ACF summary and generated plots.

## Outputs
- `acf_results/acf_summary.csv`
- `acf_results/yearly_publication_counts.csv`
- One ACF plot per author with at least 10 calendar years of data.

## Method
- Excludes 2026 as an incomplete year.
- Fills missing calendar years between the first and last returned year with zero.
- Calculates ACF at lags 1–5 when at least 10 calendar years are available.
- Authors with shorter histories are marked as insufficient for this ACF analysis.

ACF measures temporal dependence. It is exploratory and is not a direct anomaly score or replacement for the project's 10× publication-burst rule.

## Dependencies
The notebook installs its required Python packages in the first code cell.