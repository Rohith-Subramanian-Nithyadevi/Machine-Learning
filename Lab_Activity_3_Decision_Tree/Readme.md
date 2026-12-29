# Lab 3: Decision tree

Predicts whether a customer buys, using age and income, and checks a claim from the question that 70% of people over 30 bought.

- **Notebook:** `LabActivity3.1.ipynb`
- **Data:** `Customer_Attributes_and_Purchase_Propensity.csv`, 500 rows. **This file is not in the repository**, so add it to this folder before running the notebook. The saved results can be read without it.

The tree uses entropy to choose its splits. In this data 53.74% of customers over 30 bought, against 52.38% of the rest, so the 70% claim does not hold and age alone tells you very little. The tree reaches 54% accuracy, close to guessing, which fits.
