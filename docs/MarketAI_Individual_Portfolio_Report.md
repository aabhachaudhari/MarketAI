# MarketAI — Individual Research & Project Portfolio

**Author:** Aabha Chaudhari

## 1. Project overview

MarketAI is a machine-learning decision-support project for evaluating digital marketing campaign options before launch. It estimates conversion probability from planning-time attributes, explains model behaviour, and compares alternative campaign configurations. The research investigates predictive signal when post-launch engagement variables are excluded.

## 2. Individual research and attribution

This portfolio edition is prepared under the name Aabha Chaudhari and highlights the individual research paper and model-analysis artifacts supplied for this portfolio. The underlying academic capstone was completed in a group setting. This document does not alter the authorship, contribution record, or institutional status of the original group submission.

The accompanying IEEE-style research paper lists Aabha Chaudhari as its sole author. Original institutional group documents containing other students' details and student identifiers are not included in this individual portfolio edition.

## 3. Objectives

- Support campaign planning using customer and campaign attributes available before launch.
- Audit features for target leakage and exclude post-launch engagement signals.
- Compare classification models on a held-out test set.
- Use feature-importance and explainability analysis to understand prediction drivers.
- Explore what-if scenarios involving campaign type, channel, and advertising budget.

## 4. Dataset and methodology

The supplied research artifacts describe an 8,000-row, 20-column public digital-marketing conversion dataset. The target contains 7,012 positive and 988 negative observations (87.65% positive).

Eight pre-launch inputs are retained: Gender, CampaignChannel, CampaignType, Age, Income, AdSpend, PreviousPurchases, and LoyaltyPoints. Post-launch engagement fields are excluded to reduce target-leakage risk.

- Stratified 80/20 train-test split (6,400 training rows and 1,600 held-out test rows).
- Random undersampling is applied to the training split only; the test set retains its original class distribution.
- Categorical variables are one-hot encoded and numerical variables are standardised.
- PCA retains nine components, accounting for 92.49% of the variance in the supplied notebook output.
- Seven classifiers are compared: Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, XGBoost, SVM, and KNN.

## 5. Model evaluation

| Model | Accuracy | Precision | Recall | F1 | Balanced accuracy |
|---|---:|---:|---:|---:|---:|
| XGBoost | 0.6406 | 0.9215 | 0.6448 | 0.7587 | 0.6280 |
| Random Forest | 0.6356 | 0.9244 | 0.6362 | 0.7537 | 0.6338 |
| Logistic Regression | 0.6238 | 0.9219 | 0.6234 | 0.7438 | 0.6248 |
| Gradient Boosting | 0.6212 | 0.9146 | 0.6262 | 0.7434 | 0.6061 |
| SVM | 0.6225 | 0.9200 | 0.6234 | 0.7432 | 0.6198 |
| KNN | 0.5513 | 0.9024 | 0.5471 | 0.6812 | 0.5639 |
| Decision Tree | 0.5100 | 0.9013 | 0.4950 | 0.6390 | 0.5556 |

XGBoost achieved the highest F1 score in the supplied notebook run and was selected as the exported pipeline. Precision is high, while recall and balanced accuracy are substantially lower. The research paper cautions that XGBoost's advantage over Random Forest and Logistic Regression falls within the reported bootstrap uncertainty range and model rankings vary across repeated splits.

## 6. Explainability and what-if analysis

The research paper reports that SHAP and permutation feature importance identify advertising spend, campaign type, previous purchases, and loyalty points among influential factors. Channel and demographic variables show comparatively limited importance in the reported analysis. What-if experiments compare model inference under alternative campaign settings; they are not causal estimates.

## 7. Application demonstration

The supplied screenshots illustrate a web interface with campaign analysis, a campaign simulator, campaign insights, budget recommendations, scenario comparison, and a downloadable campaign-report view. Screenshots are interface evidence, not proof of production deployment, live integrations, or independently validated business outcomes.

## 8. Limitations

- The dataset is a public benchmark and may not represent every real marketing environment.
- Use model outputs for exploratory comparison, not guaranteed forecasts.
- What-if outputs describe model behaviour, not causal effects.
- Confirm dataset redistribution terms before uploading the dataset itself.
- The supplied notebook expects a local dataset CSV; the dataset is not bundled here.
- Application source code was not part of the supplied upload, so this repository does not claim to contain a complete runnable web application.

## 9. Authorship note

Author of this individual portfolio edition and the accompanying single-author research paper: **Aabha Chaudhari**. This portfolio document is not a replacement for the official college submission and does not change the original group project's institutional authorship.
