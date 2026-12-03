# Machine Learning

This repository contains the Jupyter/Google Colab notebooks and exercise code I used throughout my learning process of machine learning, from Python basics and the math behind ML to classic supervised and unsupervised algorithms.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

## About

A personal study collection from March 2022. It has two kinds of content:

- **Notebooks** (`.ipynb`): Python fundamentals and a long overview notebook on machine learning algorithms. The three Python-basics notebooks are adapted from open course material.
- **Lesson files** without extensions: code saved from individual online-course lessons, written directly in the GitHub editor. Most are Python; four are SQL. Many are saved step by step, so code repeats as it was refined.

The exercises read course-provided datasets (for example `dc_airbnb.csv`, `AmesHousing.txt`, `admissions.csv`, `114_congress.csv` and the Kaggle Titanic `train.csv`/`test.csv`), which are not included in this repository.

## Repository at a glance

| | |
|---|---|
| Created | March 1, 2022 |
| Last content update | March 18, 2022 |
| Commits (before this README) | 257 |
| Main language | Jupyter Notebook (Python) |
| License | GPL-3.0 |
| Status | Archived learning project, no longer maintained |

## What's inside

### Notebooks

| File | What it covers |
|---|---|
| `basics Python.ipynb` | Python basics: data types, operators, lists and tuples, string methods, dictionaries and conditionals |
| `Basic_loops_functions.ipynb` | `for` and `while` loops, comprehensions, `try`/`except`, functions, lambdas, generators and docstrings |
| `Exercise-1 Basic Pythons.ipynb` | Short Python exercises |
| `Machine_Learning_Algorithms_Application_(1).ipynb` | AI vs. ML vs. deep learning; supervised, unsupervised, semi-supervised and reinforcement learning; linear and logistic regression, decision trees, naive Bayes, kNN, random forests, neural networks and SVMs; classifier evaluation (holdout, cross-validation, classification report, ROC); worked examples classifying a fruits dataset with six scikit-learn models and clustering the Iris dataset with k-means |

### Lesson files (Python unless marked SQL)

| Area | Files |
|---|---|
| Math for ML | `Understanding Linear and Nonlinear Functions`, `Calculus`, `Linear Systems`, `Solution Sets`, `Vectors`, `Matrix Algebra` |
| k-nearest neighbors and evaluation | `Introduction to K-Nearest Neighbors`, `Evaluating Model Performance`, `Multivariate K-Nearest Neighbors`, `Hyperparameter Optimization`, `Cross Validation` |
| Regression | `The Linear Regression Model`, `Feature Selection`, `Gradient Descent`, `Processing and Transforming Features`, `Logistics Regression`, `Overfitting` |
| Clustering | `Clustering basics`, `K-means clustering` |
| Trees and ensembles | `DECISION TREES`, `Applying Decision Trees`, `Introduction to Random Forests` |
| Kaggle workflow | `Getting Started on Kaggle`, `Feature Preparation, Selection, and Engineering`, `Model Selection and Tuning` |
| Probability | `The Naive Bayes Algorithm` |
| Writing Python functions | `Best Practices for Writing Functions`, `Context Managers`, `Introduction to Decorators` |
| SQL | `Introduction to SQL`, `Summary Statistics`, `Group Summary Statistics`, `Intermediate of SQL` |
| APIs | `Working with APIs`, `Intermediate APIs` |

## Topics covered

- Python fundamentals and writing clean functions, context managers and decorators
- Linear algebra and calculus foundations for ML
- Supervised learning: kNN, linear and logistic regression, decision trees, random forests, naive Bayes
- Unsupervised learning: k-means clustering
- Model evaluation: train/test splits, cross-validation, hyperparameter search, overfitting
- Feature engineering and selection
- Basic SQL queries and aggregation
- Calling web APIs with `requests`
- Libraries seen in the code: NumPy, pandas, Matplotlib, seaborn, SymPy, SciPy, scikit-learn, requests

## Getting started

1. Open a notebook in [Google Colab](https://colab.research.google.com/) or Jupyter.
2. Install the libraries it imports, for example `pip install numpy pandas matplotlib seaborn scikit-learn scipy sympy requests`.
3. Supply the datasets yourself. The fruits example in the algorithms notebook loads `fruit_data_with_colors.txt` from a local Windows path, so update that path before running it.

The lesson files are reference snippets; to run one, copy it into a notebook or save it with a `.py` (or `.sql`) extension.

## Commit history

- **Mar 1, 2022:** Python basics notebooks uploaded and the Kaggle getting-started lesson added.
- **Mar 5-10, 2022:** Most lesson files, written in the GitHub editor: kNN and evaluation, math for ML, regression, trees, clustering, Kaggle workflow, function best practices and SQL.
- **Mar 15-18, 2022:** Naive Bayes, the machine learning algorithms notebook and the API lessons.

## License

Released under the GNU General Public License v3.0. See [LICENSE](LICENSE).

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
