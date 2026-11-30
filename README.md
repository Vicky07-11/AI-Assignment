# Exercise 1 — Run instructions (Windows)
1. Install Python 3.10+ from https://www.python.org/downloads/ and select “Add Python to PATH”.
2. Open the `global_parts_pricing_submission` folder (it contains this README, the notebook and `requirements.txt`) in File Explorer. Click the address bar, type `powershell`, press Enter.
3. Run:
   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   jupyter lab
   ```
4. In the browser, open `Exercise1_Global_Parts_Pricing.ipynb`; select the Python 3 kernel; choose Run > Run All Cells.
5. The notebook creates `data/synthetic_pricing_data.csv` and `outputs/forecast_comparison.csv`, `outputs/elasticity_summary.csv` and `outputs/price_anomaly_flags.csv`. The final cell runs the result checks and fails loudly if any check does not hold.

If activation is blocked, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then activate again.

The notebook is supplied with outputs from a full run, so results can be read without running it.

Assumptions: 280 parts × 6 regions × 12 months = 20,160 rows; synthetic demand; time split holds out Nov–Dec 2024 (one-step-ahead); previous-month demand is the baseline; gradient boosting is compared on the same holdout rows; elasticity is a log-log regression with part, region and month fixed effects, is observational rather than causal, and is based on revenue, not margin; a price change of at most 3% (within ±5%) is suggested only when the whole confidence interval is on one side of unit elasticity, otherwise hold; anomalies use a robust z-score of log price against each part's own median, and flags require human review.
