# Assignment 4 · Wisconsin breast cancer clustering

Mazen Zanaty 9326 and Halla Elgammal 9292

Open Assignment4.ipynb next to cancer.csv. Run all cells in order with Python 3, NumPy and Matplotlib. The report in the submission ZIP summarizes the fixed seed run.

## Method

- Load the [UCI diagnostic dataset](https://doi.org/10.24432/C5DW2B) by Wolberg et al. (CC BY 4.0) from the included [CSV copy](https://github.com/scikit-learn/scikit-learn/blob/main/sklearn/datasets/data/breast_cancer.csv). The last column holds diagnosis. Zero means malignant and one means benign.
- Standardize all 30 measurements. Use seed 42 throughout. Compare k from 1 to 5, with silhouette starting at 2. Use five uniform reference samples for gap. The two-cluster formulas and matrices are specific to this dataset and the selected k.
- K-Means uses K-Means++ except in the random comparison. Stop at 200 updates or center movement below 0.00001. GMM starts from K-Means. Stop after 150 steps or an average log likelihood change below 0.00001. Add 0.00001 to covariance diagonals and floor membership weights at 1e-12.
- Use dimensions 2, 5, 10, 15 and 20. PCA sorts the covariance eigenvectors by decreasing eigenvalue. The network uses 30, 64, 48, 32, d, 32, 48, 64 and 30 units. Hidden layers use tanh with a linear code and output. Weights are Gaussian with variance 2/(input width + output width). Biases start at zero. Train for 60 epochs with batches of 32, L2 coefficient 0.0001 and rate 0.13/(1 + epoch/40).
- Compare covariance types by BIC within each representation. Compare dimensions by silhouette. Diagnosis is used only for evaluation. The confusion matrices show the highest observed ARI in each algorithm family.
