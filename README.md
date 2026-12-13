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

