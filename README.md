# ScamShield AI

An educational AI-assisted prototype for analyzing suspicious messages and website URLs.

## Features
- Message/email text analysis using transparent indicators.
- Basic URL structure analysis (does not visit the submitted website).
- Risk score with explanations and safety guidance.
- Local SQLite scan history.
- Cyber-awareness tips.

## Setup (Windows)
1. Install Python 3.11 or newer.
2. Open this folder in VS Code.
3. Open Terminal and create a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

4. Install dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

5. Run:

   ```powershell
   streamlit run app.py
   ```

## Important limitations
This is a college prototype, not a production security product. It uses simple explainable rules, not a validated fraud-detection model. A low-risk result does not mean content is safe. It does not open or fetch submitted URLs. Do not submit real passwords, OTPs, banking details, or private emails.

## Planned ML upgrade
A later version can add a labelled dataset, TF-IDF features, Logistic Regression training, model evaluation, and calibrated probability estimates.
