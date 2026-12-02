# Project sources

## S1. Dataset

- Creator/account: KTHESAT.
- Title: European Used Car Market Dataset (2,000,000+ Listings).
- Host: Hugging Face.
- Dataset page: https://huggingface.co/datasets/KTHESAT/european-used-car-market-2m-listings
- Pinned revision: https://huggingface.co/datasets/KTHESAT/european-used-car-market-2m-listings/tree/3d369f6f52bc5898f786d0210162e94bc4badc65
- Snapshot: October 2026, as recorded in project notes.
- Previously recorded access/verification date: 18 November 2026.
- Recorded declared licence: CC-BY-NC-SA-4.0; check upstream terms before reuse.
- Local input: `data/european_used_cars.parquet`.
- Observed original file: 2,003,645 listing rows, 26 columns, 78,681,600 bytes.
- SHA-256: `81e37434c013672a68290e062b02664cc23e4bc61cf7284c2422354a03b50807`.

The local file hash was checked again during repository preparation. A matching hash identifies the file version, not the accuracy or uniqueness of records. The upstream page was not accessible during this update, so availability and current terms were not reverified. No matching GitHub mirror has been verified.

Suggested report reference:

> KTHESAT. (2026). *European Used Car Market Dataset (2,000,000+ Listings)* [Data set; October 2026 snapshot]. Hugging Face. https://huggingface.co/datasets/KTHESAT/european-used-car-market-2m-listings

## S2. Publisher provenance reference

- Publisher: AutoMarketAPI.
- Title: Vehicle Dataset Snapshot Report: October 2026.
- URL: https://www.automarketapi.com/vehicle-data-snapshot-report-2026-10
- Previously recorded publication date: 18 October 2026.
- Previously recorded access date: 18 November 2026.

Retained from project notes; not reverified during repository preparation. This is the publisher's account, not independent validation. Listings are not necessarily unique vehicles; asking prices are not completed sales.

## S3. Encoding and grouped splits

- OneHotEncoder: https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html
- GroupShuffleSplit: https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupShuffleSplit.html
- StandardScaler: https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html

Implementation: `modeling.ipynb`. Categories and scaling are fitted on training rows only. Approximately 70/15/15 partitions keep potential-duplicate groups together. Direct package versions are pinned in `requirements.txt`.

## S4. Preparation and descriptive evidence

Implementation: `data_prep.ipynb` and `visualizations.ipynb`, using S1. Preparation writes `data/european_used_cars_cleaned.parquet`. Country counts, missingness, retention, label mappings, descriptive charts and Golf cohort sizes are project calculations, not independently verified publisher claims.

Report attribution: "Source: author's calculations from KTHESAT (2026), October 2026 snapshot." State each population and denominator. Country shares describe collected listings, not market share or buyer demand.

## S5. Model evaluation

Implementation: `modeling.ipynb`, using the cleaned export. Validation comparison, reused-benchmark scores, subgroup errors and permutation importance are displayed in the notebook. Cite the dataset and report results tables; do not attribute predictive performance to the publisher or software documentation.

The previously evaluated benchmark is reused, not a fresh final holdout. Models and intermediate objects stay in notebook memory. No saved models, JSON manifests or evaluation CSVs are required.

## S6. Model methods

- Ridge: https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html
- DecisionTreeRegressor: https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html
- RandomForestRegressor: https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html
- Permutation importance background: https://scikit-learn.org/stable/modules/permutation_importance.html

The comparison is limited to the training-median baseline, Ridge, Decision Tree and Random Forest. These references describe methods, not this project's accuracy. Permutation checks are implemented directly in `modeling.ipynb`.

## S7. Golf scenarios and report figures

The common descriptive Golf comparison and count-based selection are in `visualizations.ipynb`. Training-only country-specific configuration selection, support checks and predicted year/mileage curves are in `modeling.ipynb`. Charts are displayed notebook outputs and included in `Used_Car_Dataset_Report.docx`; no separate figure export is required.

These are project calculations, not causal depreciation estimates. Exact Volkswagen/Golf labels do not establish engine, trim, generation or physical vehicle identity.

## S8. Data dictionary

The dictionary is in `Used_Car_Dataset_Report.docx`. Cleaning and derived-field definitions can be checked against `data_prep.ipynb`. Original-field meanings are interpretations of dataset names/content unless separately verified; observed ranges are not manufacturer-approved validity rules.

The report and active notebooks are the current evidence. Earlier scripts, separate dictionaries, audit exports and metadata manifests referenced by older documentation are not part of this repository.
