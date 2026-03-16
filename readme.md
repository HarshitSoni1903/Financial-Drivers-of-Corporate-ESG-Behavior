# Financial Drivers of Corporate ESG Behavior

## Overview
This project investigates how Corporate Financial Performance (CFP) influences Environmental, Social, and Governance (ESG) investment decisions. While most research examines whether ESG improves firm performance, this study reverses the direction to analyze whether financial conditions drive ESG behavior.

Using firm-level ESG data from Refinitiv and financial market data from CRSP, we applied time-series and econometric models to evaluate how firms adjust ESG engagement across market conditions. Results suggest ESG investment is dynamic and regime-dependent, increasing during financial instability and stabilizing during growth periods.

## Key Contributions
- Designed an end-to-end empirical workflow integrating CRSP financial data with Refinitiv ESG scores at the firm-year level.
- Implemented multiple modeling frameworks (LDS, DID, PTR, HMM) to evaluate linear, causal, and regime-based relationships.
- Identified regime-dependent ESG behavior, showing firms increase ESG engagement during periods of market stress.
- Demonstrated limitations of linear assumptions in financial-ESG modeling via strong negative out-of-sample performance in LDS.

## Methods (Quick View)
- **Linear Dynamical System (LDS)**: Evaluated linear CFP–ESG relationships using latent financial states; results highlighted poor generalization and strong nonlinear effects.
- **Difference-in-Differences (DID)**: Used the 2008 financial crisis as an exogenous shock; affected firms showed modest ESG increases post-event (not statistically significant).
- **Panel Threshold Regression (PTR)**: Tested regime-based ESG responses but lost temporal structure at the firm level.
- **Hidden Markov Model (HMM)**: Captured latent growth vs distress regimes and provided the strongest evidence of dynamic ESG investment behavior.

## Tech Stack
Python, `pandas`, `NumPy`, `statsmodels`, `hmmlearn`, `matplotlib`, `seaborn`

## Data Sources
- **Refinitiv (LSEG)**: Firm-level ESG scores.
- **CRSP**: Monthly stock data (PRC, RET, vwretd).

## Key Takeaway
Firms do not treat ESG as a static strategy. Instead, ESG investment appears responsive to financial conditions, increasing during periods of instability as a signaling mechanism consistent with **Stakeholder Theory**.

## Authors
- [Luke Ducker](mailto:ld3271@nyu.edu)
- [Harshit Soni](mailto:hs5666@nyu.edu)
- [Ryan Ghayour](mailto:rpg8343@nyu.edu)
