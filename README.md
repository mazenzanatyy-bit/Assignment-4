# Assignment 4 | Wisconsin breast cancer clustering

Mazen Zanaty 9326 · Halla Elgammal 9292

## Running the notebook

Open Assignment4.ipynb beside cancer.csv in a Python 3 Jupyter kernel with NumPy and Matplotlib. Run all cells in order to regenerate Report.pdf. The last cell closes the PDF. The full sweep can take several minutes on a laptop.

## Data and design

The [UCI Wisconsin Diagnostic dataset](https://doi.org/10.24432/C5DW2B) by Wolberg, Mangasarian, Street and Street (CC BY 4.0) is included in [CSV format](https://github.com/scikit-learn/scikit-learn/blob/main/sklearn/datasets/data/breast_cancer.csv). The first line describes the file. Each remaining row contains 30 measurements followed by diagnosis (0 malignant, 1 benign). No identifier enters the model. All 569 rows are complete. The loader replaces missing measurements with column medians before z-scoring with population standard deviations.

This is a descriptive analysis of one sample. We use diagnoses only after clustering for external scores and confusion matrices. The silhouette maximum on the original data fixes k across all six experiments. Within each experiment we select the highest mean silhouette across seeds 42 through 51. The external ARI ranking is shown separately for interpretation.

## Settings

- K-Means tests k from 1 to 8 with ten K-Means++ starts and keeps minimum inertia for each k. Silhouette starts at 2. Gap uses 15 uniform reference samples from the feature bounding box (seed 42), ten starts each. Maximum center shift in aggregate Frobenius norm is tested against 1e-5 with 200 updates allowed.
- EM starts from K-Means++ assignments. It uses a 1e-5 diagonal ridge, a 1e-12 responsibility floor and a 1e-5 per-row log likelihood change threshold with a limit of 150 steps. The information criteria sweep uses seeds 42 to 44 for each covariance and k from 1 to 8.
- PCA uses all covariance eigenvectors in descending order. Both reductions test 2, 5, 10, 15 and 20 dimensions. The network uses 30–64–48–32–d–32–48–64–30 units, tanh hidden layers and linear bottleneck and output. We use zero biases, Gaussian weights with variance 2/(fan-in + fan-out), shuffled batches of 32, 120 epochs, L2 weight penalty 0.0001 and learning rate 0.13/(1 + epoch/40) starting at epoch zero.
- For both reductions GMM uses the same representation as K-Means for each seed. Time includes reduction and fitting, excluding metrics and parameter searches. WCSS and density criteria depend on feature space. Compare them within the same representation. Lower DB, WCSS, MSE, BIC and AIC are preferable. Higher silhouette, CH, ARI, NMI, purity, explained variance and likelihood are preferable within their appropriate comparisons.
