# Time Series Foundation Models — Reproducible Benchmark (July 2026)

Companion code for the article **[[Foundation Models for Time Series, Part 2: SAP Built the Bridge](https://www.linkedin.com/pulse/foundation-models-time-series-part-2-sap-built-bridge-antonio-leites-5u7ke/)](#)** — a hands-on comparison of zero-shot time series foundation models against a classical baseline, on both synthetic and real data.

## What this benchmark does

| | |
|---|---|
| **Models** | TabPFN-TS-3 (Prior Labs / SAP), Chronos-Bolt (Amazon), Prophet (baseline), TimeGPT (optional, needs credentials) |
| **Datasets** | Synthetic series (240 daily points: trend + biweekly seasonality + noise) and 50 real series from **M4 Daily** |
| **Protocol** | Rolling-origin backtesting (5 windows, H=14) on synthetic; official H=14 horizon with 400-day context on M4 |
| **Metrics** | MAE, RMSE, MAPE **plus** pinball loss (quantiles 0.1–0.9) and 80% interval coverage |

The probabilistic metrics are the point: if you plan safety stock with these forecasts, the interval *is* the product.

## Results

**Synthetic series** (mean over 5 windows):

| Model | MAPE (%) | Pinball | Cov80 (%) |
|---|---|---|---|
| Prophet (tuned) | **0.84** | **1.65** | 74.3 |
| TabPFN-TS-3 | 1.42 | 4.59 | **87.1** |
| Chronos-Bolt | 2.17 | 6.86 | 94.3 |

**M4 Daily**, 50 real series (mean, H=14):

| Model | MAPE (%) | Pinball | Cov80 (%) |
|---|---|---|---|
| Chronos-Bolt | **2.93** | **50.8** | **82.6** |
| TabPFN-TS-3 | 3.60 | 60.7 | 66.7 |
| Prophet (defaults) | 9.24 | 152.0 | 27.7 |

Short version: a tuned classical model wins on a textbook series it was practically designed for; on 50 heterogeneous real series with no per-series optimization, the zero-shot foundation models win on both accuracy and calibration.

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # then add your keys
jupyter lab benchmark_tsfm.ipynb   # or open in VS Code
```

**Credentials**

- `PRIORLABS_API_KEY` — required for TabPFN-TS via the free Prior Labs cloud client ([sign up](https://ux.priorlabs.ai)). Alternatively switch to `TabPFNMode.LOCAL` if you have a GPU.
- `NIXTLA_API_KEY` / `AZURE_TIMEGEN_ENDPOINT` — optional. As of 2026 TimeGPT requires an Enterprise plan or Azure managed compute; the notebook skips that section cleanly when no credentials are present.

Chronos-Bolt and Prophet need no credentials and run locally on CPU.

## Reproducibility notes

- `np.random.seed(42)` fixes the synthetic series; the M4 subset is deterministic (first 50 daily series from the AutoGluon mirror).
- Run **Restart Kernel and Run All** — results accumulate in in-memory lists, so re-running individual cells duplicates rows.
- Figures are saved as `fig_*.png` next to the notebook.
- Versions used: `tabpfn-time-series` 1.1.x (TabPFN-TS-3 checkpoint), `chronos-forecasting` (chronos-bolt-base), `prophet`.

## References

- [TabPFN-TS — Zero-Shot Time Series Forecasting](https://github.com/PriorLabs/tabpfn-time-series) · [paper](https://arxiv.org/abs/2501.02945)
- [Chronos — Learning the Language of Time Series](https://github.com/amazon-science/chronos-forecasting)
- [M4 Competition dataset](https://github.com/Mcompetitions/M4-methods)
- [Part 1 — The End of the Data-Starved Era](https://www.linkedin.com/pulse/foundation-models-time-series-forecasting-end-era-antonio-leites-fwf4f/)

---

Antonio Leites —  Personal project; views my own. Code released under MIT.
