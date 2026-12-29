# Lab 5: K-nearest neighbours

Classifies a colour as Red or Blue from its brightness and saturation, by looking at the closest known colours.

- **Notebook:** `LabActivity5.2.ipynb`
- **Data:** the seven colours in the exercise, entered in the notebook

The notebook works out the Euclidean distance from a new point to every known colour, then trains a KNN model to confirm the answer. The new point (brightness 45, saturation 45) is classified as **Blue**.
