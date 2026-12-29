# Lab 8: Random forest

Decides whether a fruit is an apple or a banana by letting many decision trees vote.

- **Notebook:** `LabActivity8.1.ipynb`
- **Data:** 300 fruits with five features each, generated in the notebook

The notebook builds the forest by hand first: it draws random samples with replacement, trains one tree on each, and takes the majority vote. It then does the same with scikit-learn's `RandomForestClassifier` and shows which features matter most.

| Model | Accuracy |
|---|---|
| Average single tree | 84% |
| Hand-built majority vote | 90% |
| `RandomForestClassifier` | 92.2% |
