# Simple Option Pricing Calculator

Prices a European call and put option using the closed-form Black-Scholes
formula.

## What it does

Given:
- `s` — underlying asset price (42)
- `k` — strike price (40)
- `t` — time to expiration in years (0.5)
- `r` — risk-free interest rate (0.1)
- `sigma` — volatility (0.2)

Computes `d1`, `d2`, and the Black-Scholes call and put prices using the
standard normal CDF (`scipy.stats.norm.cdf`), then prints both prices.

## Setup

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
python simple_option_pricing_calculator.py
```

No internet access required — all inputs are hardcoded constants at the top
of the script.

## Customize

Edit `s`, `k`, `t`, `r`, `sigma` at the top of the script to price a
different option contract.

## Disclaimer

Educational use only. Black-Scholes assumes constant volatility, no
dividends, European-style exercise, and frictionless markets — real option
pricing (especially for American-style or dividend-paying underlyings)
requires more sophisticated models.
