# Molecular — Autocorrelation (ACF) Analysis

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/revanth-kumar-02/molecular-autocorrelation-analysis/blob/main/molecular_autocorrelation_analysis.ipynb)

A reproducible notebook for examining temporal dependence in yearly publication counts retrieved from the [OpenAlex API](https://docs.openalex.org/). This analysis is part of the **Molecular** project and focuses on the selected author set below.

> **Important:** Autocorrelation (ACF) is an exploratory time-series measure. It does not, by itself, establish that an author record is anomalous or incorrect, and it does not replace the project's separate 10× publication-burst detection rule.

## Research objective

The notebook examines whether an author's yearly publication counts show temporal dependence across consecutive calendar years. It calculates autocorrelation for lags 1 through 5, where the available time series is long enough.

The analysis is intended to support inspection of publication patterns—not to make claims about research integrity, authorship validity, or metadata quality from ACF values alone.

## Authors included

The notebook uses these 10 specified OpenAlex Author IDs. It does not search for or randomly select additional authors.

| No. | OpenAlex Author ID | Author |
|---:|---|---|
| 1 | `A5028125522` | T. Kobayashi |
| 2 | `A5033899914` | Meng Liang Zhao |
| 3 | `A5009867951` | Yonghao Hou |
| 4 | `A5100659985` | Hao Liu |
| 5 | `A5041671375` | Weijun Kong |
| 6 | `A5104042776` | Weifeng Wu |
| 7 | `A5100398464` | Wenbo Zhang |
| 8 | `A5037630891` | Zhenhang Tang |
| 9 | `A5078969916` | Wenhua Cheng |
| 10 | `A5101128897` | Yu Tengfei |

## Run the notebook

1. Select the **Open in Colab** badge at the top of this page.
2. In Google Colab, run the notebook cells from top to bottom.
3. When prompted, enter your OpenAlex API key. The key is requested interactively and is not written into the notebook.
4. Allow the API requests and analysis to finish.
5. Review the displayed summary table, generated ACF plots, and exported CSV files.

The first code cell installs the Python packages used by the notebook. A separate dependency file is not required.

### Requirements

- A Google account to use Google Colab.
- Internet access for OpenAlex API requests and package installation.
- A valid OpenAlex API key.
- No local Python installation or GPU is required.

## Methodology

### 1. Retrieve yearly publication counts

For each author ID, the notebook requests the author record from the OpenAlex API and reads the `counts_by_year` data. The yearly `works_count` values are used as the time-series observations.

### 2. Define the analysis period

- The analysis ends at **2025**.
- **2026 is excluded** because it is an incomplete calendar year at the time this analysis was prepared.
- The series runs from the first to the last year returned for each author.
- Calendar years missing between those endpoints are represented as zero in the constructed series.

The zero-filling step is a data-preparation assumption: it treats a year absent from the returned yearly-count list as having zero recorded works. It should not be interpreted as independent confirmation that no publication exists for that year.

### 3. Calculate autocorrelation

The notebook uses the `acf` function from `statsmodels.tsa.stattools`.

For a time series (x_t), the autocorrelation at lag (k) describes the relationship between observations separated by (k) calendar years.

The notebook calculates:

- **Lag 1:** relationship between counts one year apart.
- **Lag 2:** relationship between counts two years apart.
- **Lag 3:** relationship between counts three years apart.
- **Lag 4:** relationship between counts four years apart.
- **Lag 5:** relationship between counts five years apart.

ACF is calculated only when at least **10 calendar-year observations** are available. Authors with shorter series are retained in the summary and marked as having insufficient history for this analysis.

## Understanding the results

ACF values range from -1 to +1:

- **Positive value:** observations separated by that lag tend to move in the same direction relative to the series mean.
- **Negative value:** observations separated by that lag tend to move in opposite directions.
- **Value near zero:** little linear autocorrelation is indicated at that lag.

Interpret values in the context of the full yearly series. ACF values are not anomaly probabilities, and a high or low value alone is not evidence of suspicious publication activity. Short, sparse, or zero-heavy series can also make interpretation difficult.

## Generated outputs

After a successful run, the notebook creates an `acf_results/` directory.

| Output | Description |
|---|---|
| `acf_summary.csv` | One summary row per author, including available history, analysis status, and ACF values for lags 1–5 when calculated. |
| `yearly_publication_counts.csv` | Author-level yearly publication-count series used for the analysis. |
| `<author_id>_acf.png` | ACF plot for each author with sufficient calendar-year history. |

The CSV files and plots are generated in the Colab runtime. Download them from the Colab file panel if you need local copies.

## Limitations and interpretation safeguards

- **ACF is not a direct anomaly detector.** It describes temporal dependence, not whether a publication count is valid.
- **No future-year leakage:** 2026 is excluded from this run.
- **Insufficient history:** series shorter than 10 calendar years are not assigned ACF values.
- **Zero-filled years:** missing years between the first and last returned years are filled with zero, which can affect the ACF pattern.
- **Sparse publication histories:** many zero counts or a small number of active years can make ACF difficult to interpret.
- **No causal conclusion:** autocorrelation does not explain why a publication pattern occurred.
- **Verify potential anomalies separately:** inspect the underlying works, publication dates, author attribution, duplicate records, and source metadata before drawing conclusions.

## Relationship to the publication-burst analysis

This notebook is the **ACF component** of the Molecular project. The project's publication-burst screening uses a separate rule:

[
\text{CurrentYearCount} \geq 10 \times \text{Baseline}
]

ACF is used to explore temporal structure in yearly publication counts. It should be considered alongside—not substituted for—the burst rule and other project checks, such as Modified Z-Score, bucket-based comparison, and consistency checks.

## Tools and libraries

- Python
- OpenAlex API
- pandas
- requests
- matplotlib
- statsmodels
- Google Colab

## Repository contents

- `molecular_autocorrelation_analysis.ipynb` — executable analysis notebook.
- `README.md` — project overview, methodology, execution instructions, and interpretation notes.

## Reproducibility and responsible use

The notebook uses a fixed list of author IDs and records the analysis logic in code. OpenAlex records can change over time as the database is updated, so rerunning the notebook later may produce different yearly counts and ACF results.

For reproducible reporting, retain the generated CSV outputs, record the run date, and document any changes to the author list or analysis settings. Do not publish API keys or treat automated signals as proof of misconduct or incorrect attribution.
