# Machine Learning From Scratch

A collection of Machine Learning algorithms implemented from scratch using Python.

The goal of this repository is to understand how Machine Learning algorithms work internally by implementing them step by step, focusing on the mathematics, algorithms, and underlying concepts rather than relying on ready-made ML libraries for the core logic.

## Projects

| # | Project | Description | Status |
| --- | --- | --- | --- |
| 01 | [Linear Regression](./01-linear-regression/) | Univariate and multivariable linear regression using gradient descent (NumPy) | Completed |
| 02 | Logistic Regression | Classification using logistic regression | Planned |
| 03 | Neural Network | Basic neural network from scratch | Planned |
| 04 | Decision Trees | Tree-based learning | Planned |

## Project Details

### 01. Linear Regression

Located in [`01-linear-regression/`](./01-linear-regression/). Includes:
- Univariate linear regression notebook (`data.txt`)
- Multivariable linear regression notebook (`house_prices.csv`)
- A small standalone gradient descent script (`gd_demo.py`)

**Concepts covered:**
- Hypothesis function and linear model parameters
- Mean Squared Error (MSE) cost
- Gradient Descent optimization
- Learning rate and convergence
- Feature scaling (multivariable case)

**Technologies:** Python, NumPy, Pandas, Matplotlib, Jupyter Notebook

## Repository Structure

```text
machine-learning-from-scratch/
├── README.md
└── 01-linear-regression/
    ├── README.md
    ├── gd_demo.py
    ├── data/
    │   ├── data.txt
    │   └── house_prices.csv
    └── notebooks/
        ├── univariate_linear_regression.ipynb
        └── multivariable_linear_regression.ipynb
```

## Learning Objectives

- Understand the mathematics behind Machine Learning algorithms.
- Implement algorithms from scratch.
- Develop a deeper understanding of optimization techniques.
- Practice Python and numerical computing.
- Build practical Machine Learning knowledge through experimentation.

## About

This repository is part of my journey into Machine Learning and Data Science. New projects and implementations will be added as I continue learning.

**Author:** Hashim Husseen
