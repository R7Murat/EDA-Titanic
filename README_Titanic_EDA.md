# Survival on the Titanic — EDA (Kaggle)

This repository contains a polished, well-documented exploratory analysis of the **Kaggle Titanic** dataset. The emphasis is on clarity, reproducibility, and business-friendly storytelling.

## Contents
- `titanic_reviewed.ipynb` — Notebook with improved documentation (code unchanged).  
- `data/` — Place raw CSVs here (`train.csv`, `test.csv`). *(Not included)*  
- `reports/` — Optional exports of figures/tables.

## Quick Start
```bash
# (Optional) create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Methodology (Summary)
1. Load & inspect data, address missingness.  
2. Engineer features if needed (e.g., age bins, family size).  
3. Visualize survival patterns across Sex, Pclass, Age, Fare, Embarked.  
4. (Optional) Train baseline models and evaluate with accuracy/ROC-AUC.  
5. Interpret results and highlight business-facing insights.

## Notes
- This repo keeps the **original code** intact and improves only the **Markdown documentation**.  
- For Kaggle, you can upload the reviewed notebook directly.  
- Ensure your local `data/` path matches your code.

## License
MIT — see `LICENSE` (feel free to change as needed).
