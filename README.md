# Econometric Analysis of ^IXIC, ^TNX, and ^VIX (Phase 3)

## 1. Project Overview & Research Question
โปรเจกต์นี้ศึกษาความสัมพันธ์และพลวัตระหว่างดัชนีหุ้นกลุ่มเติบโต/เทคโนโลยี (`^IXIC`),
อัตราผลตอบแทนพันธบัตรรัฐบาลสหรัฐอายุ 10 ปี (`^TNX`) และดัชนีความผันผวน (`^VIX`)
โดยใช้แบบจำลองเศรษฐมิติพื้นฐาน (Stationarity tests, OLS with HAC, VAR, GARCH)

## 2. Variables & Transformations
- `^IXIC`: Nasdaq Composite -> แปลงเป็น log return (`r_ixic`)
- `^TNX`: 10-Year Treasury Yield -> ทดสอบทั้งผลต่างระดับ (`d_tnx`) และ log return (`r_tnx`) (ตรวจสอบหน่วย/สเกลก่อนตีความ)
- `^VIX`: CBOE Volatility Index -> แปลงเป็น log return (`r_vix`)

## 3. Methodology (Phase 3)
1. ทดสอบภาวะคงที่ของข้อมูลด้วย ADF และ KPSS
2. ประมาณค่า OLS แบบ HAC (Newey-West) และตรวจ ARCH-LM test
3. วิเคราะห์พลวัตหลายตัวแปรด้วย VAR และทดสอบ Granger Causality
4. จำลองความผันผวนด้วย ARX-GARCH(1,1) (Student-t) และตรวจ Ljung-Box บน standardized residuals

## 4. How to Run
```bash
pip install numpy pandas yfinance statsmodels arch
python phase3_econometrics.py

## Key Findings (Phase 3 Baseline)
- **Dataset & Sample:** Daily observations (`N = 3,002` after differencing/returns) for `^IXIC`, `^TNX`, and `^VIX`.
- **OLS (HAC, 5 lags):** `r_vix` is negatively associated with `r_ixic` (`coef = -0.1230, p < 0.001`, `R² = 0.538`), whereas contemporaneous `d_tnx` is statistically insignificant (`p = 0.918`). Strong ARCH effects are present (`ARCH-LM stat = 707.54, p < 0.0001`).
- **VAR(9) & Granger Causality:** AIC selects 9 lags. `d_tnx` Granger-causes `r_ixic` (`F = 3.08, p = 0.0011`), while `r_vix` alone is not statistically significant (`F = 1.48, p = 0.1483`). Residual correlation between `r_ixic` and `r_vix` is `-0.744`, highlighting strong contemporaneous co-movement.
- **ARX(1)-GARCH(1,1) (Student-t):** High volatility persistence (`alpha = 0.1242`, `beta = 0.8592`) and fat tails (`nu = 7.0821`). Ljung-Box tests on standardized residuals at lags 5 and 10 (`p = 0.0291` and `p = 0.0005`) indicate remaining serial dependence for further refinement.

## Next Steps
- Refine mean/volatility specification (e.g., higher/selected lags or alternative GARCH/time-series specifications) and address remaining residual autocorrelation.
- Extend toward causal/ML comparison in subsequent phases.