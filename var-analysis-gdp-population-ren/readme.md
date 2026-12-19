<div align="center">

# Applied Time-Series Econometrics
### Dynamic Relationships Between GDP, Population Growth & Renewable Energy

**An empirical VAR analysis using annual data from 1991–2025**

[![View Full Report](https://img.shields.io/badge/📄_View-Full_Report-1f6feb?style=for-the-badge)](./econometrics-var-analysis.pdf)
[![Download PDF](https://img.shields.io/badge/⬇_Download-PDF-238636?style=for-the-badge)](./econometrics-var-analysis.pdf)

![EViews](https://img.shields.io/badge/Software-EViews-253746?style=flat-square)
![Method](https://img.shields.io/badge/Method-Time_Series_Econometrics-8250df?style=flat-square)
![Model](https://img.shields.io/badge/Model-VAR%281%29-0969da?style=flat-square)
![Period](https://img.shields.io/badge/Sample-1991--2025-6e7781?style=flat-square)

</div>

---

## Project Overview

This project investigates the dynamic relationships between **constant GDP, population growth, and renewable energy (REN)** using time-series econometric techniques.

The analysis examines the stationarity properties of the variables, estimates a Vector Autoregression (VAR) model, and explores how shocks propagate through the system. It also evaluates the relative contribution of each variable's innovations to forecast error variance.

The objective is to move beyond examining individual indicators and understand how economic, demographic, and energy-related variables interact over time.

## Research Questions

- Are the selected time series stationary, and what transformations are required?
- What lag length is appropriate for the VAR specification?
- How do GDP, population growth, and renewable energy respond to unexpected shocks?
- Which variables contribute most to the forecast error variance of each variable?
- Do the effects of shocks diminish over the forecast horizon or remain persistent?

## Variables

| Variable | Description | Model representation |
|---|---|---|
| GDPconst | Constant GDP | `D(GDPCONST)` |
| Population Growth | Population growth | `D(POPULATION_GROWTH)` |
| REN | Renewable energy | `D(REN)` |

The VAR analysis is estimated using the first-differenced series, following the stationarity testing reported in the project.

## Methodology

The project follows a time-series econometric workflow:

1. **Augmented Dickey-Fuller (ADF) unit root tests** — assess stationarity at level and after differencing.
2. **VAR lag-order selection** — compare information criteria to select the lag structure.
3. **VAR estimation** — estimate the dynamic relationships among the three variables.
4. **Impulse Response Functions (IRF)** — trace the responses to one-standard-deviation shocks over a 10-period horizon.
5. **Forecast Error Variance Decomposition (FEVD)** — quantify the percentage contribution of shocks to each variable's forecast error variance over 10 periods.

The IRFs and FEVD are based on Cholesky identification. The reported ordering is:

`D(GDPCONST) → D(POPULATION_GROWTH) → D(REN)`

## Selected Findings

### 1. VAR estimation

The selected specification is a **VAR(1)**. In the estimated equations, lagged changes in renewable energy have statistically significant negative coefficients in the GDP and population-growth equations. The lagged own values of GDP and population growth are also statistically significant in their respective equations. The lagged variables are not statistically significant in the REN equation.

### 2. Impulse Response Functions

The IRF results suggest that:

- Own-variable shocks generate the most noticeable initial responses.
- A REN shock produces an initially negative response in GDP.
- A GDP shock produces an initially positive response in REN.
- Most responses gradually move toward zero over the 10-period horizon.

### 3. Forecast Error Variance Decomposition

By period 10, each variable's own shocks remain the largest contributor to its forecast error variance:

| Variable being explained | Own-shock contribution | Other notable contribution |
|---|---:|---:|
| GDP | 87.72% | REN: 12.27% |
| Population growth | 56.19% | GDP: 33.89% |
| REN | 90.65% | GDP: 9.30% |

These results indicate that the variables are largely driven by their own innovations, while GDP and REN shocks also contribute to explaining fluctuations elsewhere in the system.

## Tools & Techniques

- **EViews** — time-series analysis and VAR estimation
- **ADF testing** — unit root and stationarity assessment
- **VAR(1)** — multivariate time-series modelling
- **IRF** — dynamic shock-response analysis
- **FEVD** — forecast error variance decomposition

## Repository Contents

```text
.
├── README.md
└── econometrics-var-analysis.pdf
```

Place the final, reviewed report PDF in the repository root using the filename `econometrics-var-analysis.pdf` so the report buttons above work.

## Interpretation & Limitations

The findings describe statistical relationships within the estimated VAR specification; they should not be interpreted as proof of structural or causal relationships. The Cholesky-based IRF and FEVD results are sensitive to the ordering of variables. The analysis also uses a 10-period forecast horizon, so the results describe the dynamics over that specified horizon rather than establishing permanent long-run effects.

The report presents the EViews outputs and interpretations used in this academic project. The underlying dataset and EViews workfile are not included in this repository unless added separately.

---

<div align="center">

**Academic Project | Time-Series Econometrics**

*Exploring the interactions between economic performance, demographic change, and renewable energy.*

</div>
