# MarketAI

**An explainable machine-learning decision-support project for digital marketing campaign conversion analysis and what-if comparison.**

**Research author:** Aabha Chaudhari

MarketAI investigates whether campaign conversion can be estimated using information available before a campaign launches, while excluding post-launch engagement variables that could introduce target leakage. The project combines a model-analysis notebook, an IEEE-style research paper, and screenshots of the campaign-planning interface.

## Project highlights

- Leakage-aware selection of eight pre-launch features.
- Stratified 80/20 train-test split.
- Training-only random undersampling to address class imbalance.
- One-hot encoding, numerical standardisation, and PCA.
- Comparison of seven classifiers.
- XGBoost selected in the supplied notebook run based on its F1 score.
- Research discussion of SHAP, permutation importance, and what-if model inference.
- Interface screenshots showing campaign analysis, simulation, insights, budget recommendations, scenario comparison, and report export.

## Reported evaluation

| Model | Accuracy | Precision | Recall | F1 | Balanced accuracy |
|---|---:|---:|---:|---:|---:|
| XGBoost | 0.6406 | 0.9215 | 0.6448 | 0.7587 | 0.6280 |
| Random Forest | 0.6356 | 0.9244 | 0.6362 | 0.7537 | 0.6338 |
| Logistic Regression | 0.6238 | 0.9219 | 0.6234 | 0.7438 | 0.6248 |
| Gradient Boosting | 0.6212 | 0.9146 | 0.6262 | 0.7434 | 0.6061 |
| SVM | 0.6225 | 0.9200 | 0.6234 | 0.7432 | 0.6198 |
| KNN | 0.5513 | 0.9024 | 0.5471 | 0.6812 | 0.5639 |
| Decision Tree | 0.5100 | 0.9013 | 0.4950 | 0.6390 | 0.5556 |

These are the outputs recorded in the supplied notebook. The research paper cautions that the performance advantage of XGBoost over Random Forest and Logistic Regression is within the reported bootstrap uncertainty range and that model rankings vary across repeated splits.

## Repository structure

```text
MarketAI/
├── README.md
├── requirements.txt
├── research/
│   └── MarketAI_IEEE_Research_Paper.docx
├── notebooks/
│   └── MarketAI_Model_Analysis.ipynb
├── docs/
│   └── MarketAI_Individual_Portfolio_Report.docx
└── screenshots/
    ├── marketai_demo_01.png
    ├── marketai_demo_02.png
    ├── marketai_demo_03.png
    ├── marketai_demo_04.png
    ├── marketai_demo_05.png
    └── marketai_demo_06.png
```

## Notebook setup

The notebook expects the public dataset CSV at one of the following paths:

- `data/digital_marketing_campaign_dataset.csv`
- `digital_marketing_campaign_dataset.csv`
- `../data/digital_marketing_campaign_dataset.csv`

The dataset is **not included** in this repository package. Obtain it from its original source and check its licence and redistribution conditions before sharing it.

Install the notebook dependencies:

```bash
pip install -r requirements.txt
```

Then open `notebooks/MarketAI_Model_Analysis.ipynb` in Jupyter or Google Colab and update the dataset path if needed.

## Important limitations

- The dataset is a public benchmark and may not represent real-world campaign populations.
- Pre-launch features provide limited predictive signal in the reported experiments. Treat outputs as exploratory estimates for comparing scenarios, not guaranteed forecasts.
- What-if outputs describe how the trained model responds to changed inputs; they are not causal estimates of actual marketing outcomes.
- The screenshots document the supplied interface. Application source code was not part of the uploaded materials, so this repository does not claim to provide a complete runnable web application.
- The original research paper notes that the dataset licence could not be verified during the study.

## Authorship and attribution

The accompanying IEEE-style research paper lists **Aabha Chaudhari** as its sole author. The academic capstone project was originally undertaken in a group setting. The individual portfolio report in `docs/` is a portfolio-oriented presentation of the supplied individual research and model-analysis artifacts; it does not change the official authorship or contribution record of the original institutional submission.

## Contact

Use the GitHub profile associated with this repository for project-related communication.
