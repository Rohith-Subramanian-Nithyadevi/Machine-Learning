# Lab 6: K-means clustering

Compresses an image by reducing it to 16 colours.

- **Notebook:** `LabActivity6.2.ipynb`
- **Input:** `landscape_396x396.jpg`
- **Output:** `compressed_image.png`

The result is 6 times smaller than the raw image (470,448 bytes down to 78,456).

Each of the 156,816 pixels is a point in red, green and blue space. K-means groups them into 16 clusters, and every pixel takes the average colour of its cluster. The notebook also uses the elbow method to choose the number of clusters and compares several values.

To try another picture, change `image_path` in the notebook. Any size works, because it is resized to 396 × 396.
