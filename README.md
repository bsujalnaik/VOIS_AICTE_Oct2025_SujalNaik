# VOIS-AICTE Conversational Data Analytics with LLMs — Airbnb Open Data Analysis

This repository contains my data analysis project completed during the AICTE Data Analysis Virtual Internship facilitated by Edunet Foundation under VOIS and Vodafone Idea Foundation’s VOIS for Tech Program.

## Project Overview
- Analyze Airbnb Open Data to uncover booking, pricing, and host trends.
- Explore and visualize data to derive insights for decision-making.
- Build a conversational analytics workflow using notebooks to iterate on questions and findings.

## Repository Contents
- `VOIS_AICTE_Oct2025_SujalNaik.ipynb`: Primary Jupyter notebook with data exploration, cleaning, EDA, and insights.
- `1730285881-Airbnb_Open_Data.xlsx`: Source dataset used by the notebook.
- `Sujal_Naik_Air BNB Hotel Booking Analysis Project PPT.pptx`: Presentation summarizing key insights and visuals.

## Getting Started
### Prerequisites
- Python 3.9+ (3.10 recommended)
- Jupyter (Notebook or Lab)

### Recommended Environment Setup
```bash
# Create and activate a virtual environment (Windows PowerShell)
python -m venv .venv
. .venv/Scripts/Activate.ps1

# Install common data stack
pip install -U pip
pip install jupyter pandas numpy matplotlib seaborn plotly scikit-learn openpyxl
```

### Run the Notebook
```bash
jupyter notebook VOIS_AICTE_Oct2025_SujalNaik.ipynb
```
If the dataset path differs, update the file path in the notebook cells that load `1730285881-Airbnb_Open_Data.xlsx`.

## How to Use
1. Open the notebook and run cells sequentially.
2. Review data cleaning steps and adapt filters/columns as needed.
3. Explore visualizations in-line; for interactive plots (Plotly), ensure the appropriate renderer is enabled.
4. Export key visuals or tables to update the presentation as needed.

## Results Summary (High-Level)
- Descriptive statistics for pricing and availability.
- Demand seasonality and booking patterns (where available in data).
- Host activity and listing distribution by neighborhood/room type.
- Price drivers explored via correlations and simple models.

Note: See the notebook and presentation for the full set of figures and insights.

## Acknowledgements and Internship Details
This work is part of the AICTE Data Analysis Virtual Internship.

- Program: Edunet Foundation, leveraging VOIS and Vodafone Idea Foundation’s VOIS for Tech Program on Conversational Data Analytics with LLMs
- Internship Period: 10th September 2025 to 8th October 2025
- Apply ID: APPLY_175569094368a5b7bfb59cb
- Internship ID: INTERNSHIP_17546440516895be537820f
- Offer Letter Date: 09th September 2025

Benefits provided by the internship include access to VOIS for Tech e-learning, curated technical courses, project-based learning, masterclasses by SMEs, opportunities to solve real-world challenges, and certification from AICTE and Edunet Foundation.

## Citation
If you use or build upon this work, please cite: “VOIS-AICTE Conversational Data Analytics with LLMs — Airbnb Open Data Analysis (2025), Sujal Naik.”

## License
This project is for educational purposes as part of the AICTE internship. Please review dataset/source terms before redistribution.
