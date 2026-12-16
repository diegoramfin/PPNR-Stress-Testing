# PPNR Stress Testing (CCAR-Style)

Link a bank's pre-provision net revenue to the macro economy with a VAR, then project it nine quarters ahead under a baseline and two stressed scenarios.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/PPNR-Stress-Testing/blob/main/ppnr_stress_testing.ipynb)

## Data

Quarterly, 1995 to 2024, from FRED: real GDP growth, unemployment, fed funds, Moody's Baa spread, CPI and Case-Shiller. The PPNR series is synthetic.

## What is inside

- ADF stationarity tests
- Synthetic PPNR: interest income rises with rates and growth, provisions with unemployment and spreads
- A VAR with lag order chosen by AIC
- Adverse and severely adverse shocks to the starting point, projected nine quarters

## Results from the saved run

Cumulative nine-quarter PPNR falls by $11M under the adverse scenario and $25M under the severely adverse one, against a baseline of about $1,050M.

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (statsmodels). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- PPNR is synthetic, so the coefficients it recovers are the ones it was built with.
- Scenarios shock only the starting point; CCAR prescribes full nine-quarter paths for each variable.

## License

MIT
