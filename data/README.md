# Local data

Download the original Parquet from:
https://huggingface.co/datasets/KTHESAT/european-used-car-market-2m-listings/tree/3d369f6f52bc5898f786d0210162e94bc4badc65

Save it here as `european_used_cars.parquet`.

Expected size: 78,681,600 bytes.

Expected SHA-256: `81e37434c013672a68290e062b02664cc23e4bc61cf7284c2422354a03b50807`.

Check the download from the project root:

```powershell
Get-FileHash data/european_used_cars.parquet -Algorithm SHA256
```

Run `data_prep.ipynb` from the project root to create `european_used_cars_cleaned.parquet`. Then run either `visualizations.ipynb` or `modeling.ipynb`; neither requires running the other first.

Both datasets are ignored by Git. Attribution and recorded licence details are in `../SOURCES.md`.
