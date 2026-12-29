# Machine learning lab

Eight lab activities for the Machine Learning course (23CSE301), each a Jupyter notebook with its results saved in it.

| Lab | Topic | Data | Result |
|---|---|---|---|
| [1](Lab_Activity_1_Linear_Regression) | Linear regression | Height, age and gender | R² −11.25 (does not generalise) |
| [2](Lab_Activity_2_Logistic_Regression) | Logistic regression | Disease susceptibility | 87.5% accuracy |
| [3](Lab_Activity_3_Decision_Tree) | Decision tree | Customer purchases | 54% accuracy |
| [4](Lab_Activity_4_Support_Vector_Machine) | Support vector machine | Synthetic quadratic data | 95.8% accuracy |
| [5](Lab_Activity_5_K_Nearest_Neighbours) | K-nearest neighbours | Seven colours | New point is Blue |
| [6](Lab_Activity_6_K_Means_Clustering) | K-means clustering | A 396 × 396 photo | Compressed to 16 colours |
| [7](Lab_Activity_7_Principle_Component_Analysis) | Principal component analysis | Synthetic city ratings | First three components explain 49.2% |
| [8](Lab_Activity_8_Random_Forest_Classifier) | Random forest | Synthetic fruit basket | 92.2% accuracy |

## Run the notebooks

You need Python 3.

```bash
pip install notebook numpy pandas matplotlib seaborn scikit-learn pillow
jupyter notebook
```

Open a notebook from its own folder, because the data files are loaded by relative path. Lab 3 needs a dataset that is not in this repository; see its README.
