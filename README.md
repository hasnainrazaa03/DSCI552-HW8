# DSCI 552 - Homework 8

Breast Cancer Wisconsin (Diagnostic) data set: supervised, semi-supervised and unsupervised
learning compared by Monte Carlo simulation over 30 random train/test splits. An L1-penalized
linear SVM trained on all labels, self-training with an L1-penalized SVM that starts from half
of the labels, k-means used as a classifier, and spectral clustering with an RBF kernel.
Banknote authentication data set: passive and active learning with L1-penalized linear SVMs,
with learning curves averaged over 50 repetitions.

Name: Mohammad Hasnain Raza
GitHub Username: hasnainrazaa03
USC ID: 1259246355

## Structure

```
data/breast_cancer_wisconsin/   wdbc.data, wdbc.names
data/banknote_authentication/   data_banknote_authentication.txt
notebook/                       Raza_MohammadHasnain_HW8.ipynb
requirements.txt                package versions used
```

## Running the notebook

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd notebook
jupyter notebook Raza_MohammadHasnain_HW8.ipynb
```

The notebook reads the data with relative paths such as `../data/breast_cancer_wisconsin/wdbc.data`,
so it runs from the `notebook` folder without any change. It takes a few minutes to run.
