# MatSSL

Machine-learning platform for materials discovery with semi-supervised learning.

[![CI](https://github.com/Ibrahimlaref/MATSSL_ML_Project/actions/workflows/ci.yml/badge.svg)](https://github.com/Ibrahimlaref/MATSSL_ML_Project/actions/workflows/ci.yml)
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](.python-version)

MatSSL predicts properties of inorganic materials and small molecules, and measures whether
unlabeled data helps when labels are scarce. It compares semi-supervised, self-supervised and
unsupervised methods on open materials databases, then serves the resulting models through a
FastAPI backend and a React interface. It started as the Machine Learning mini-project at
ESI-SBA (supervised by Dr. N. Dif) and is meant for students and researchers who want a
reproducible example of machine learning on materials and molecular data.

![MatSSL overview page](assets/screenshots/01_overview.png)

More screenshots are in [assets/screenshots](assets/screenshots/).

## Features

- Predicts four properties of an inorganic formula: metallicity, magnetism, thermodynamic
  stability, and whether the PBE band gap falls in the 1.1-1.7 eV photovoltaic window.
- Uses structure-aware models when the lowest-energy crystal structure is known (Alexandria
  OPTIMADE API, or a bundled cache of 50 structures for offline use), and composition-only
  models otherwise. The structure-aware classifiers reach 90-95 % test accuracy and ROC-AUC
  0.96-0.98 on metallicity, magnetism and stability.
- Explains each prediction with SHAP contributions for the gradient-boosted models, and checks
  whether the formula lies inside the training data's applicability domain.
- Finds the nearest known materials in a self-supervised embedding space.
- Shows the crystal structure in 3D and compares up to four compositions side by side.
- Predicts 14 molecular endpoints from a SMILES string or a drawn molecule: 12 Tox21 toxicity
  assays, ClinTox clinical toxicity and FDA approval.
- Scores a molecule against 15 illnesses through 45 protein-activity models trained on ChEMBL
  data and weighted by Open Targets evidence.
- Ranks candidates from 554,054 unlabeled GNoME compositions for four applications:
  superconductor, battery cathode, permanent magnet and solar absorber.
- Includes a Research Lab dashboard with the semi-supervised experiments, learning curves and
  model comparisons.

## Tech stack

| Area | Tools |
|---|---|
| Languages | Python 3.12, JavaScript (Node.js 20) |
| API | FastAPI 0.165, Uvicorn 0.54, Pydantic 2.14 |
| Machine learning | scikit-learn 1.9, LightGBM 4.7, XGBoost 3.4, Optuna 5.1, DEAP 1.4, mlxtend 0.25 |
| Materials and chemistry | pymatgen 2026.10, matminer 0.10, spglib 2.8, RDKit 2026.9 |
| Frontend | React 18.3, Vite 5.4, Tailwind CSS 3.4, Recharts 2.13, 3Dmol.js 2.4, Ketcher 3.8 |
| Tooling | uv, Ruff 0.17, pytest 9.2, Docker, GitHub Actions |

## Getting started

### Prerequisites

- [uv](https://docs.astral.sh/uv/). It installs Python 3.12 and every Python dependency.
- Node.js 20 or later with npm, to build the web interface.
- On macOS, the OpenMP runtime that LightGBM needs: `brew install libomp`. Without it the
  LightGBM models fail to load and only the band-gap model is served.

### Install

```bash
git clone https://github.com/Ibrahimlaref/MATSSL_ML_Project.git
cd MATSSL_ML_Project
uv sync
cd frontend && npm ci && npm run build && cd ..
```

### Configure

Every setting has a default, so this step is optional:

```bash
cp .env.example .env
```

### Run

```bash
uv run uvicorn app.main:app --port 8000
```

Open <http://localhost:8000/ui/> for the interface and <http://localhost:8000/docs> for the API
reference.

To work on the interface with hot reload, keep the API running and start Vite in a second
terminal. It serves the interface at <http://localhost:5173/ui/> and forwards API calls to port
8000:

```bash
cd frontend && npm run dev
```

## Configuration

All variables are optional. See [.env.example](.env.example).

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `APP_NAME` | No | `Materials Discovery SSL API` | Name returned by `/` |
| `APP_VERSION` | No | `1.0.0` | Version returned by `/` and `/health/` |
| `ENVIRONMENT` | No | `development` | Label returned by `/health/` and sent to Sentry |
| `DEBUG` | No | `true` | FastAPI debug mode. While `true`, any `Host` header is accepted |
| `LOG_LEVEL` | No | `INFO` | Python log level |
| `DATABASE_URL` | No | empty | PostgreSQL URL (`postgresql+asyncpg://...`) checked by `/health/ready`. Predictions do not use it |
| `CORS_ORIGINS` | No | `["http://localhost:5173","http://127.0.0.1:5173"]` | JSON list of allowed browser origins |
| `ALLOWED_HOSTS` | No | `["localhost","127.0.0.1","*.onrender.com"]` | JSON list of accepted `Host` headers when `DEBUG=false` |
| `SENTRY_DSN` | No | empty | Enables Sentry error reporting |
| `MATSSL_OFFLINE` | No | unset | `1` stops the app from calling the Alexandria structure API |
| `PORT` | No | `8000` | Port the Docker image listens on |

## Usage

Predict the four properties of lithium iron phosphate:

```bash
curl -s -X POST http://localhost:8000/materials/predict \
  -H "Content-Type: application/json" \
  -d '{"formula": "LiFePO4"}' \
  | jq -c '.predictions[] | {task, prediction_label, probability, threshold}'
```

```
{"task":"metallicity","prediction_label":"Non-metal","probability":0.012541010415040027,"threshold":0.495}
{"task":"magnetism","prediction_label":"Magnetic","probability":0.9959917215859986,"threshold":0.505}
{"task":"stability","prediction_label":"Unstable","probability":0.4684176866839705,"threshold":0.495}
{"task":"band_gap","prediction_label":"PBE gap outside 1.1-1.7 eV","probability":0.04981120947664978,"threshold":0.555}
```

The full response also holds each model's test metrics, a per-feature explanation, the
applicability-domain check and the crystal structure that was used. The molecule, illness
screening and Design Lab endpoints are listed at `/docs`.

## Reproduce the models

The trained models and result tables are part of the repository. To rebuild them from the
public databases:

```bash
uv sync                                                  # Python 3.12 environment
uv run python pipeline/download_data.py --alexandria-files 5   # GNoME + Alexandria
uv run python pipeline/download_jarvis_matbench.py       # JARVIS + Matbench
uv run python pipeline/extract_alexandria.py
uv run python pipeline/prepare_datasets.py               # features for all tasks
uv run python pipeline/self_supervised.py                # masked autoencoder
uv run python pipeline/unsupervised_analysis.py          # association rules + clustering
bash pipeline/run_all.sh                                 # SSL campaign (3 tasks x 2 pools)
uv run python pipeline/band_gap_ga_ad.py                 # GA + applicability domain
uv run python pipeline/select_models.py                  # choose deployed models
uv run python pipeline/build_neighbor_index.py           # embedding index for /similar
uv run python pipeline/export_dashboard.py               # Research Lab data (dashboard.json)
uv run python pipeline/build_structure_dataset.py        # high-accuracy track
uv run python pipeline/train_high_accuracy.py --task stability   # also metallicity, magnetism, band_gap
uv run python pipeline/build_structure_cache.py          # offline structures for the demo
```

## Project structure

```
app/                FastAPI backend
  api/routes/       endpoints: materials, molecules, indications, design, health
  services/         prediction, explanations, structure lookup, screening
  models/           trained models and registry.json
frontend/           React interface, served by the API at /ui/
pipeline/           data download, featurisation, experiments and training
  molecules/        toxicity and protein-activity models, illness knowledge base
  industries/       superconductor model and Design Lab ranking
notebooks/          EDA, training and analysis notebooks per task
data/predictions/   result tables used by the app and the dashboard
data/processed/     curated illness knowledge base (diseases.json)
assets/screenshots/ screenshots of the interface
tests/              pytest suite for the API
```

## Testing

```bash
uv run pytest
make lint
```

The suite has 43 tests. On macOS without `libomp`, the tests that need the LightGBM models are
skipped.

## Deployment

The Dockerfile builds the interface and the API into one image that serves the interface at
`/ui/`:

```bash
docker build -t matssl .
docker run -p 8000:8000 matssl
```

`docker compose up --build` starts the same image next to a PostgreSQL container, which only the
readiness check uses. Pushing a tag that starts with `v` runs
[release.yml](.github/workflows/release.yml), which builds the image, smoke-tests it and pushes it
to the GitHub Container Registry.

## Roadmap

- Graph neural networks on crystal structures and molecular graphs, in place of hand-built
  descriptors.
- Active learning: let the model choose which materials to label next.
- Protein targets from pathogens, so illness screening can cover infectious diseases.
- Battery voltage and capacity from Materials Project insertion-electrode data, so the battery
  cathode ranking becomes quantitative.

## Contributing

Issues and pull requests are welcome. Before opening a pull request, run `make lint` and
`make test`. CI runs the Python checks and the frontend build on every push and pull request to
`main`.

## Data licenses

The datasets the pipeline downloads (Materials Project, JARVIS-DFT, Alexandria, GNoME, Tox21,
ClinTox, ZINC, ChEMBL, Open Targets and the UCI superconductivity data) keep their own licenses
and terms of use.

## Contact

Authors: Laref Ibrahim, Nemouchi Faycal Abdelhadi, Zerradi Abdelbasset and Medelci Djezzar Aymen.

Maintainer: [Laref Ibrahim (@Ibrahimlaref)](https://github.com/Ibrahimlaref). For questions and
bug reports, [open an issue](https://github.com/Ibrahimlaref/MATSSL_ML_Project/issues).
