# OLED Performance Predictor

[![CI](https://github.com/luckycharmer/OLED-Performance-Predictor/actions/workflows/ci-and-release.yml/badge.svg?branch=main)](https://github.com/luckycharmer/OLED-Performance-Predictor/actions/workflows/ci-and-release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

OLED Performance Predictor is a Streamlit application that uses machine learning
to estimate organic light-emitting diode (OLED) performance from material blend
properties and device parameters. It includes a dataset overview, model training,
and predictions for efficiency, lifetime, and turn-on voltage.

It is intended for researchers, students, and engineers exploring OLED
materials and device performance. Predictions are exploratory estimates, not a
substitute for experimental validation.

## Quick start

From the repository root, with Python 3.11 installed:

```bash
git clone https://github.com/luckycharmer/OLED-Performance-Predictor.git
cd OLED-Performance-Predictor
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
streamlit run app.py
```

Open the URL printed by Streamlit. The app reads `Blend_updated_csv.csv` and
the saved models from `models/`; run it from the repository root. The **Train
Models** button overwrites saved model files in `models/`. Only load model files
from sources you trust.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md)
for development and testing guidance.

The CI and Release workflow runs tests on pushes to `main` when `tests/` exists.
Its manual dispatch creates release `v0.1.0` from the selected ref; it fails if
that release already exists.

## Maintainer

[@luckycharmer](https://github.com/luckycharmer)

## License

This project is available under the [MIT License](LICENSE).
