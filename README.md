# FNO-VAE-YUKON

Code for the paper **"Fourier neural operator variational autoencoders for unsupervised porphyry prospectivity mapping: regional and same-family transfer tests in Yukon, Canada"** by Neil Berrospi and Ardiansyah Koeshidayatullah (submitted to *Natural Resources Research*).

A variational autoencoder with a Fourier neural operator (FNO) encoder is trained without labels on 80 × 80 patches of six geoscience layers. Each patch of the study area is then scored by its latent similarity to a fingerprint of known porphyry occurrences, and the resulting prospectivity maps are tested on occurrences from a separate region and of a separate deposit family.

## Notebooks

Run them in order in Google Colab with a GPU (the paper used an NVIDIA L4).

| Notebook | What it does |
|---|---|
| `notebooks/01_train_fno_vae.ipynb` | Builds the six-layer mosaic, fills gaps, scales, cuts the jittered training patches, checks GPU determinism, and trains the FNO-VAE (seed 42). Logs parameters, data fingerprints and the model to MLflow. |
| `notebooks/02_evaluation_tests_A_B.ipynb` | Reloads the trained model and runs Tests A and B, their reverses, the mixed control and the 2 km variants, with four similarity settings and raw or declustered fingerprints. Produces the maps, success-rate curves and Tables 4–5. |
| `notebooks/03_latent_space_and_family_split.ipynb` | Latent-space analysis of the 111 occurrences (Fig. 6, Table 6). |
| `notebooks/04_encoder_comparison_baselines.ipynb` | Trains the CNN-VAE with identical data and settings, and scores it, an encoder-free baseline (window statistics) and a supervised random forest (set up as in Mantilla-Dulcey et al., 2024) with the same tests. Adds ROC-AUC against background points (Table 7, Fig. 7). |
| `notebooks/05_seed_replicates_and_ensemble.ipynb` | Retrains both encoders with seeds 43 and 44, summarises the three seeds (Table 8), and scores the mean maps of the three seeds (Table 9, Fig. 8). |

Each notebook saves its results to Google Drive and skips work that is already saved, so an interrupted run can be restarted with **Runtime → Run all**. The last cell of notebooks 04 and 05 disconnects the Colab runtime.

## Data

The input rasters are not redistributed here. Download them from their sources and place them in Google Drive under `MyDrive/YUKON FILES/STUDY_AREA_5000/` with the file names used in the first data cell of each notebook:

- Digital elevation model and aeromagnetic grids (reduced-to-pole magnetics and its tilt derivative): Yukon Geological Survey, https://data.geology.gov.yk.ca
- Bedrock geology (for the distance-to-plutons layer) and porphyry occurrences (Yukon MINFILE): Yukon Geological Survey
- Sentinel-1 VV and VH backscatter (modified Copernicus Sentinel data, European Space Agency): Alaska Satellite Facility, https://asf.alaska.edu

`data/Supplementary_Table_S1_porphyry_occurrences.csv` lists the 111 porphyry occurrences used in the tests, with MINFILE identifiers, coordinates (decimal degrees), region, family label and their roles in each test. The same labels are embedded in the evaluation notebooks.

## Environment

The notebooks record every package version in MLflow. The runs reported in the paper used Python 3.13, TensorFlow 2.21.0, Keras 3.15.1, NumPy 2.4.6, SciPy 1.16.3, scikit-learn 1.6.1, rasterio 1.5.2, GeoPandas 1.2.1 and MLflow 3.18.1 (`requirements.txt`).

Experiment tracking uses MLflow on Databricks. Before running:

1. Replace `https://<your-workspace>.cloud.databricks.com` with your workspace address (one line in each notebook).
2. Add a Colab secret named `DATABRICKS_TOKEN` and give the notebook access to it. Never write a token into a notebook.

## Reproducibility

- Seeds: model seed 42 for the headline run (43 and 44 for the replicates); the training patches use a separate seed (42), so they are identical across model seeds.
- A determinism check trains a few steps twice and compares weight hashes before the full run.
- SHA-256 fingerprints of the scaled mosaic, training patches and reference patches are logged and compared across notebooks.
- Each reloaded model is checked against its saved headline result before it is reused.

## Citation

If you use this code, please cite the paper (details to be added on publication) and this repository (see `CITATION.cff`).

## Licence

MIT (see `LICENSE`).
