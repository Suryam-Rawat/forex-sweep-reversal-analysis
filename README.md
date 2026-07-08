# Intraday Reversal Dynamics at Stop-Loss Clusters

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Project Description
This repository contains the replication code, quantitative framework, and full working paper for **"Stop-Loss Cluster Excursions and Intraday Reversal Predictability in EUR/USD and XAU/USD on the One-Hour Timeframe."** [source: Forex_Paper_Final_Combined.pdf]

The research bridges the gap between practitioner trading concepts ("liquidity sweeps") and formal market microstructure theory. Drawing on Osler's (2003) work on stop-loss order clustering and Brunnermeier and Pedersen's (2009) predatory trading model, this project algorithmically identifies volume-conditioned price excursions at key structural levels over a 10-year sample period (January 2015 to December 2024) across ~62,000 hourly observations per instrument[cite: 2].

### Key Methodology & Findings
* **Event Detection:** A rule-based event-study framework triggers a signal based on a simultaneous structural wick extension (> 0.1 ATR), a body rejection close, and a critical tick-volume Z-score threshold (>= 1.5)[cite: 2].
* **Primary Results:** The null hypothesis of random directional predictability is not rejected (EUR/USD win rate: 45.27%; XAU/USD win rate: 45.49%)[cite: 2].
* **Expected Value:** Despite directional win rates sitting below 50%, the strategy demonstrates positive economic value, yielding gross profit factors of 1.241 and 1.252 due to an asymmetric 1.5:1 reward-to-risk exit structure[cite: 2].
* **Regime Sensitivity:** A synchronized performance decline is documented during the 2023–2024 macro regime, highlighting strategy crowding and structural trend misalignment[cite: 2].
