# Multimodal Satellite Land Use Classification

MSc Computer Science (Data Science) research project, TU Dublin, 2025. Author: Arya Milind Gothankar.

## Overview

Investigates land use classification using Sentinel-2 multispectral imagery and numerical geospatial features (mean NDVI and distance to roads). PyTorch CNNs and GIS-only networks are compared with feature-level fusion, including regional and international transfer experiments.

```mermaid
flowchart LR
 A[Multispectral imagery] --> B[CNN encoder]
 C[NDVI and road distance] --> D[GIS MLP]
 B --> E[Feature concatenation]
 D --> E
 E --> F[Land use classifier]
```

## Historical Germany 80/20 results

| Model | Recorded accuracy |
|---|---:|
| RGB CNN | 88.94% |
| Multispectral CNN | 93.02% |
| GIS-only | 37.92% |
| Fusion | 93.12% |

Fusion exceeds RGB by 4.18 percentage points, but the multispectral-only result is only 0.10 points lower than fusion. These are historical notebook outputs, not a newly reproduced benchmark. Differences in inputs and experimental settings prevent attributing the full gain to GIS features.

## Notebooks

| Notebook | Focus |
|---|---|
| [01](notebooks/01_city_level.ipynb) | City-level experiments and feature extraction |
| [02](notebooks/02_regional_transfer.ipynb) | Regional transfer and visualisations |
| [03](notebooks/03_germany_training.ipynb) | Germany model training and 80/20 evaluation |
| [04](notebooks/04_cross_country.ipynb) | Seven-country evaluation |
| [05](notebooks/05_international_transfer.ipynb) | France/Austria training and transfer |

Earlier experiments are in `exploratory/`. Saved outputs are retained, including errors, as a research record.

## Setup

Create a Python virtual environment and install the dependencies:

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook
```

Dependencies are inferred from imports, not a tested version lock. Consult PyTorch installation guidance for your hardware. Geospatial packages may require platform-specific dependencies. Obtain the data separately (see [data notes](data/README.md)). Run notebooks with the repository root as the working directory, or adjust relative paths in the cells. Some cells depend on outputs from previous experiments; do not blindly run all notebooks in sequence. Back up model files before running training cells.

## Research limitations

- Cross-country experiments use sampled German road distances for some target-country inputs, rather than measured local distances.
- Country bounding boxes approximate national boundaries.
- Label mappings and spectral inputs vary between experiments.
- Checkpoint names are reused across experiments; verify provenance before evaluation.
- Saved outputs have not been independently reproduced; some cells have historical errors.
- No datasets or model weights are distributed in this release. Redistribution permissions and original dependency versions have not been verified.

## Status

Recovered research archive prepared for portfolio publication, not a production system or a fully reproducible benchmark. Original training logic retained; local path prefixes adjusted. No new training performed.
