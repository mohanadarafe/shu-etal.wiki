# Variability to pipeline

![Screenshot from 2022-11-19 17-52-09](https://user-images.githubusercontent.com/34899555/202874640-005117d6-516f-48d1-840d-913b2850e9ff.png)

### Imaging Segmentation
The original study uses SPM12 to segment WM. Could using FSL improve or worsen the results?

### Feature Extraction
Since A.K Software is not available for public use, we need to think of alternative ways to compute our features:

1. Use PyRadiomics - a python open source library that computes radiomic features

### Feature Selection
In the study, mRMR algorithm is used to select the top features. Additionally, least absolute shrinkage and selection operator (LASSO),
principal component analysis (PCA), Random Forest (RF) and Wilcoxon were performed to get the top features. A couple of things to consider here are:

1. Try to use a different algorithm and see how it affects the output
2. For mRMR, use different `K` values

Once features are selected, there is no discussion on how they were normalized, therefore, we could use various normalization techniques and study how they affect the results.

### Signature building
The machine learning stack is written using R v.3.5.1. The models developed are SVM with linear kernel, Bayes, k-nearest neighbor (KNN), and decision tree. The linear kernel showed the best results. Things we could vary:

1. Use scikit-learn instead of R (Python vs R?)
2. Apply cross-valdidation and study its effects
3. GridSearch best parameters

