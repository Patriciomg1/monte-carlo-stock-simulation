# Monte Carlo Stock Price Simulation

Simulate hypothetical asset-price trajectories with geometric Brownian motion (GBM), analyze terminal prices and downside risk, and visualize the distribution of simulated outcomes.

## Project provenance

This is a **refactored portfolio demonstration** based on an earlier Google Colab coursework notebook authored by Patricio Mijares González (`ECONOMETRICS5class.ipynb`). The demonstration has been rewritten for clarity, methodological consistency and reproducibility. It is **not** a validated reproduction of the original academic results.

## Dataset and privacy

This version uses **synthetic / simulated data** generated directly inside the notebook. No confidential client, employer, or academic team records are included. All quantitative findings describe synthetic data only and must not be interpreted as real-world business performance.

## Reproduce

1. Use Python 3.11+ and create a virtual environment.
2. Install dependencies: `pip install -r requirements.txt`.
3. Open `analysis.ipynb` in Jupyter or Google Colab and run all cells in order.
4. Set `SEED` in the notebook if you want to generate a different synthetic sample.

## Methods and technical notes

- Corrected the original additive price-change formula to standard GBM.
- Vectorized 5,000 paths and included reproducible random seed.
- Summarizes terminal distribution and model-implied loss probability.

## Further development

- Compare model assumptions on an openly licensed real dataset.
- Add automated tests and a CI workflow after reviewing the notebook.

## Disclaimer

Educational demonstration only. Results are not investment advice, forecasts, or evidence about a real organization.
