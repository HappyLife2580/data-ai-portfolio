# Land-Cover Classification and Urban Change Detection from Sentinel-2

Classifying land cover from 13-band Sentinel-2 satellite imagery, then applying the approach to detect urban growth over Dubai.

**Author:** Sasidhar Sure · MSc Cloud Computing (Distinction), University of Leicester

## Data

- **EuroSAT (all bands)**: 27,000 Sentinel-2 images, 64 × 64 pixels, 13 spectral bands, 10 land-cover classes.
- **Sentinel-2 scenes over Dubai**: same-season images from two dates, accessed through a STAC catalogue, for change detection.

## Method

| Phase | What it does |
| --- | --- |
| 2 | Data loading, quality checks, class balance, NDVI and NDBI spectral sanity checks |
| 3 | Stratified 70 / 15 / 15 split, robust per-band normalisation, efficient tf.data pipelines |
| 4 | Hybrid features: band statistics, NDVI / NDBI spectral indices, GLCM texture and LBP histograms |
| 5–6 | Logistic Regression, Extra Trees and HistGradientBoosting with randomised tuning; final test evaluation |
| 7 | Real Sentinel-2 change detection over Dubai outskirts |
| 8 | Final figures and tables |

## Results

Results tables and figures are added after the full run.

## How to run

Open `Sentinel2_Landcover_Urbanisation.ipynb` in Google Colab and run all cells.

## Tech stack

Python · TensorFlow (tf.data) · scikit-learn · scikit-image · rasterio · pystac-client · SHAP · Google Colab
