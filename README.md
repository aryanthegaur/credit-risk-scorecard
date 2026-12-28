# Credit Risk Scorecard

**[Try the live demo](https://aryanthegaur.github.io/credit-risk-scorecard/)**

A model that estimates how likely a borrower is to default, turns that into a credit score, and explains each decision.

## Results (45,000 borrowers held out for testing)

| Measure | Result |
|---|---|
| AUC | 0.857 |
| KS statistic | 0.562 |
| Defaulters in the lowest-scoring 10% | about 54% |

At a cut-off score of 520, under the assumptions below:

| Strategy | Approved | Default rate | Profit |
|---|---|---|---|
| Approve everyone | 100% | 6.7% | about Rs 32.3 crore |
| Cut-off 520 | 89.4% | 3.3% | Rs 38.7 crore |

Assumption (illustrative, not real bank figures): a repaid Rs 1,00,000 loan earns Rs 12,000 and a default loses Rs 60,000.

![Charts](charts.png)

## Data

[Give Me Some Credit](https://www.kaggle.com/c/GiveMeSomeCredit) from Kaggle: 150,000 borrowers, 6.7% of whom were 90 or more days late within two years. The data file is not included here; download `cs-training.csv` from Kaggle.

## Method

1. **Split:** 70% for training, 30% for testing, with the same share of defaulters in each.
2. **Cleaning:** blank income filled with the training median and blank dependents with 0; codes 96 and 98 in the late-payment columns flagged separately; credit usage capped at 200% and debt ratio at 5.
3. **Weight of Evidence:** each column is grouped into bands. Debt ratios above 100% share one band, because a separate band above 200% wrongly rewarded very high debt. This cost 0.001 of AUC.
4. **Model:** logistic regression. The baseline on raw values scored AUC 0.854.
5. **Scorecard:** 600 points means 20 good borrowers per defaulter; every 50 points doubles those odds.
6. **Explanations:** the factors that lower each person's score are listed with their points.

The live demo shows the score out of 100 to make it easier to read: the cut-off of 520 becomes a pass mark of 60, and every 5 scorecard points equal 1.

The notebook also builds a small web page (Gradio) where you can enter a borrower's details and see the decision.

## Limitations

- The data is old, public and not Indian.
- The cut-off profits were measured on the test set, and the gain and loss figures are assumptions.
- The meaning of codes 96 and 98 is not documented. They affect very few people (269 of 150,000) but move the score a lot.
- Age is used as an input. A real lender would need to check this for fairness and legal compliance.
- About 44% of defaulters still score above the cut-off.
- This is a student project, not a tool for real lending decisions.

## How to run

Open the notebook in Google Colab, upload `cs-training.csv`, then choose **Runtime > Run all**.
