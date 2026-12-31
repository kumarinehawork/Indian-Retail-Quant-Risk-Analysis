# Indian-Retail-Quant-Risk-Analysis
Excited to share my latest Finance & Risk Analysis project on three major Indian fashion retail companies: Trent Ltd., ABFRL, and Shoppers Stop! 📊📈
After working in retail store operations and P&L management for 2 years, I wanted to combine my practical retail knowledge with the financial modeling and risk analysis skills from my Quant Finance Institute (QFI) Bootcamp 2026.
Here is what I found after studying 5 years of company financials (FY22–FY26) and 3 years of daily stock market data (734 trading days):

🔹 Strong Growth & Faster Stock Movement: Trent Ltd. steadily grew its operating profit margin from 13% to 19% and turned its inventory 8.8 times a year—nearly 3 times faster than ABFRL (2.9x) and Shoppers Stop (2.4x). In retail, selling stock faster prevents heavy end-of-season discounts and protects profits.

🔹 Store Lease & Debt Impact: While ABFRL and Shoppers Stop made positive operating profits (₹702 Cr and ₹744 Cr in FY26), high store lease and interest costs pulled their final net profits down.

🔹 Portfolio Risk Check (Value at Risk): On a simulated ₹10,00,000 portfolio (50% Trent, 30% ABFRL, 20% Shoppers Stop), the maximum expected 1-day loss is ₹28,101 (-2.81%) at 95% confidence and ₹41,289 (-4.13%) at 99% confidence.

🔹 Future Return Simulation (Monte Carlo): Running 734 simulated market scenarios in Excel showed that daily portfolio returns stay well-balanced, mostly clustering between 0% and +1% with daily swings staying within ±5%.

Swipe through the slides to see the 5-year tables, comparison charts, and risk breakdown! Would love to hear thoughts and feedback from finance professionals.

# Black Scholes Model
Option Greeks Valuation Lab using the Black-Scholes (BS) and dividend-adjusted Black-Scholes-Merton (BSM) models in Excel! 📊📈
Using live NSE derivatives market data for NIFTY 50 and Trent Ltd., I built an interactive pricing and risk engine to evaluate theoretical option fair values against live market prices:

🔹 Model vs. Market Valuation: Computed theoretical Call and Put fair values across BS and BSM frameworks (T = 2 trading days), benchmarking model prices against live NSE Last Traded Prices (LTP) to flag overvalued/undervalued contracts ahead of expiry.

🔹 Option Greeks Sensitivity Analysis: Calculated Delta (Δ), Gamma (Γ), Vega (ν), and daily Theta (Θ) for both index (NIFTY 50) and single-stock (Trent) options to measure directional exposure, volatility sensitivity, and daily time decay.

🔹 Interactive Scenario Testing: Designed dynamic Excel inputs allowing instant recalculation of fair value and Greeks across changing spot prices, strike levels, and implied volatilities.

#Stochastic Interest Rate & Stochastic Volatility Modeling (Vasicek & Heston Models) built in Excel! 📊📈
While standard models like Black-Scholes assume constant interest rates and constant volatility, real financial markets experience mean-reverting yield shifts and sudden volatility spikes. To model these dynamics across 252 trading days (1-Year Horizon), I built two simulation engines:
🔹 Vasicek Stochastic Interest Rate Model: Simulated multi-path daily interest rate trajectories (r₀ = 6.75%), demonstrating how yields fluctuate randomly while pulling back toward a long-term equilibrium mean (6.50%).
🔹 Heston Stochastic Volatility Model: Modeled time-varying variance (V₀ = 0.0225, long-run variance θ = 0.0324) coupled with simulated equity price paths using correlated Brownian motions (ρ = -0.70) to capture the leverage effect—where market downturns trigger sharp volatility spikes.
Swipe through the charts below to see the simulated interest rate trajectories and Heston volatility paths! Always open to feedback from finance and quantitative risk professionals.
