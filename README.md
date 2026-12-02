# European Used-Car Asking Prices

A data science portfolio project exploring used-car asking prices in the Netherlands, Germany and Belgium for young and first-time buyers. Volkswagen Golf is the fixed reference for comparable-car examples.

The project compares a training-median baseline, Ridge, Decision Tree and Random Forest. Predictions provide an asking-price benchmark, not a vehicle's true value, condition or actual sale price.

## Setup

Use Python 3.13, the version used for the existing notebook outputs. From the project folder:

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jupyterlab
```

On macOS/Linux, replace `.venv\Scripts\python.exe` with `.venv/bin/python`.

Select the environment's Python kernel and open notebooks from the project root. Installing dependencies requires internet access.

## Data

Download the original Parquet from the [pinned Hugging Face revision](https://huggingface.co/datasets/KTHESAT/european-used-car-market-2m-listings/tree/3d369f6f52bc5898f786d0210162e94bc4badc65). Save it as `data/european_used_cars.parquet`. See [data/README.md](data/README.md) for its expected hash and [SOURCES.md](SOURCES.md) for attribution and recorded licence details.

Both datasets are excluded from Git. Preparation creates the cleaned dataset locally; the other two notebooks then load it independently. Do not upload the Parquet files to GitHub.

## Workflow

Run these notebooks from the project folder, in this order:

1. `data_prep.ipynb`: inspect and prepare the original data; save `data/european_used_cars_cleaned.parquet`.
2. `visualizations.ipynb`: load the cleaned data and show descriptive charts, make comparisons and signed numeric Spearman correlations.
3. `modeling.ipynb`: load eligible cleaned rows, create grouped partitions, encode features, train the four allowed benchmarks, evaluate and explore supported Golf scenarios.

Only preparation exports a dataset. All other tables, charts, encoded features, splits and models remain in notebook memory or displayed notebook outputs. Rerun modelling to recreate models. No metadata JSON, audit CSVs, saved encoders, prediction files or plot files are required.

The original Parquet is preserved. Review flags and the complete-case eligibility flag are columns in the cleaned dataset. No upper price or mileage limits apply to modelling; plotting caps are separate. Volkswagen Golf is the fixed reference, with differently labelled derivatives kept separate.

Select models using validation. The existing test partition was evaluated previously: scores on it are a reused benchmark, never a fresh holdout. Asking prices do not establish completed sales, vehicle condition or fair value.


Numeric correlations cover asking price, registration year, mileage and power. Categorical features use median/IQR charts; validation permutation importance in modelling assesses predictive usefulness. Mixed association matrices are omitted.

Date preparation checks parsing, registration-year consistency and registration after observation. Approximate age is fixed at 2026 minus registration year. Month-only dates use day 1 for parsing; no exact-age bounds or timezone indicator columns are produced. Original date strings are preserved.

Body and fuel labels use explicit reviewed dictionaries. The code trims spaces, ignores capitalisation and looks up each label. Missing values become Unknown; new unreviewed labels remain Other / unmapped until checked. Hybrid subtypes and original source labels are preserved. No keyword inference or automatic accent repair is used.

Power checks show missing/nonpositive power and review values below 30 or above 800 hp without converting units. Possible duplicates use complete recorded specifications and stay in one split group; listings are retained. Modelling eligibility uses one complete-case mask for the selected fields, with positive price/power, nonnegative mileage and a positive whole registration year. Country/source retention and strict Golf coverage remain visible. No upper modelling caps or imputation are added.

## Golf reference selections

- Descriptive cross-country comparison: exact Volkswagen/Golf labels, 2024 registration, Petrol, Automatic, 25,000–49,999 km. The active visualisation notebook now shows the count-based search: require 30 listings per country, maximise the minimum country count, then total count, with explicit tie-breaks. Power and body type remain variable.
- Golf model evaluation: all eligible exact Volkswagen/Golf listings in the reused benchmark, across years/specifications. This is not limited to the descriptive cohort; the model is trained on all eligible makes/models.
- Prediction scenarios: the active modelling notebook derives the separate NL/DE/BE configurations from training features only. It displays the 20 most frequent exact configurations per country, scores their supported year/mileage grids, ranks configurations and shows the fixed-mileage/fixed-year slice choices before predicting curves. It first maximises the smaller supported-curve length, then supported grid size, then exact training count; existing support rules remain unchanged.

These selections do not establish an exact engine, trim or generation. Differently labelled derivatives are excluded, but trims recorded under the plain Golf model label can remain. No generation or engine is inferred from registration year.

The modelling notebook has a separate **Golf-only benchmark evaluation** section: overall Golf results and country-specific rows. General make/fuel/body summaries remain labelled as all-vehicle results.

## Repository contents

| File | Purpose |
| --- | --- |
| `data_prep.ipynb` | Data understanding, cleaning, quality checks and cleaned export |
| `visualizations.ipynb` | Descriptive analysis and comparable Golf listings |
| `modeling.ipynb` | Grouped split, encoding, model comparison, evaluation and Golf scenarios |
| `Used_Car_Dataset_Report.docx` | Report, figures, results and data dictionary |
| `SOURCES.md` | Dataset attribution and method references |
| `requirements.txt` | Pinned direct dependencies |

Notebook outputs are retained for review on GitHub without running the code. These are saved results, not evidence of a fresh run in a new environment. Use Restart Kernel and Run All in the order above to reproduce them. Full-data preparation and modelling can require substantial memory and time; Random Forest uses up to eight workers.

## Evaluation and limitations

The split is approximately 70% training, 15% validation and 15% reused benchmark, using potential-duplicate groups. Encoding and scaling are fitted on training rows only. Model selection uses validation MAE; evaluation also reports RMSE, R-squared and median absolute error, with country and Golf summaries.

The benchmark has been inspected previously and is not an untouched final test. The snapshot does not test future-market performance. Missing selected inputs and uneven country retention limit coverage; extreme recorded prices can strongly affect RMSE and R-squared. Golf scenarios show model responses within supported recorded configurations, not causal depreciation.

This repository is a notebook analysis, not a deployed prediction service. Recreating the notebook models does not create an API or buyer application.

## Data attribution and reuse

KTHESAT (2026), *European Used Car Market Dataset (2,000,000+ Listings)*, Hugging Face. The project source notes record CC-BY-NC-SA-4.0 for the dataset; consult upstream terms before reuse. No datasets are bundled. See [SOURCES.md](SOURCES.md).
