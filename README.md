# Statistics_Coefficients
# Automated Kinetic Data Analysis and Uncertainty Quantification in Heterogeneous Catalysis

## Project Overview
This project implements a reproducible Python pipeline for processing catalytic activity data, eliminating manual spreadsheet errors and subjective outlier rejection. It combines statistical hypothesis testing, Monte Carlo error propagation, and weighted Arrhenius regression into a single automated workflow.

## Key Methodologies & Features
1. **Monte Carlo Simulation of Dixon's Q-Test: Numerically derives two-sided critical values ($P = 0.95$) from $10^6$ synthetic normal samples instead of relying on limited textbook tables.
2. **Adaptive Hybrid Outlier Filtering: Automatically applies **Grubbs' test** for larger sample sizes ($n > 10$) and iteratively switches to **Dixon's Q-test** for small experimental series ($3 \le n \le 10$).
3. **Instrumental Uncertainty Propagation (BET Surface Area):** Uses Monte Carlo simulations ($10^4$ runs) to quantify how analytical uncertainties—specifically the $\pm 10\%$ error in BET surface area measurements—propagate into the specific catalytic activity ($\lg k_{\text{sp}}$).
4. **Weighted Least Squares (WLS) Arrhenius Regression:** Calculates the apparent activation energy ($E_a$) and pre-exponential factor by weighting each temperature point inversely to its experimental variance ($w_i = 1 / \text{SE}_i^2$), outperforming standard unweighted OLS regression on heteroscedastic kinetic data.

## Tech Stack
`Python` · `NumPy` · `Pandas` · `SciPy` · `Matplotlib` · `Seaborn`

#App Kinenic Catalysis Multilingual
Application for calculating reaction kinetic parameters.
