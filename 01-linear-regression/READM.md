# Linear Regression From Scratch

## Overview

This project implements **Univariate Linear Regression from scratch** using Python, NumPy, and Gradient Descent.

The goal is to understand the mathematical foundations of Linear Regression and how model parameters are optimized without using Scikit-learn.

## Dataset

The dataset contains two features:

- `population`: Population of a city.
- `profit`: Profit of a food truck in that city.

The model learns the relationship between population and profit to make predictions.

## Mathematical Concepts

### 1. Hypothesis Function

The model predicts the output using:

\[
h\_\theta(x) = \theta_0 + \theta_1 x
\]

### 2. Cost Function

Mean Squared Error (MSE), with a factor of 1/2:

\[
J(\theta) = \frac{1}{2m}
\sum*{i=1}^{m}
(h*\theta(x^{(i)})-y^{(i)})^2
\]

### 3. Gradient Descent

Gradient Descent updates the model parameters iteratively to minimize the cost function.

\[
\theta*j := \theta_j -
\alpha \frac{1}{m}
\sum*{i=1}^{m}
(h\_\theta(x^{(i)})-y^{(i)})x_j^{(i)}
\]

## Implementation

The project covers:

1. Loading and visualizing the dataset.
2. Preparing the input features and target values.
3. Initializing model parameters.
4. Implementing the Cost Function.
5. Implementing Gradient Descent using NumPy.
6. Training the model.
7. Visualizing the Best Fit Line.
8. Tracking Cost over iterations.

## Training Configuration

| Parameter             | Value  |
| --------------------- | ------ |
| Learning Rate (Alpha) | 0.01   |
| Iterations            | 1000   |
| Initial Theta         | [0, 0] |

## Training Results

The saved notebook execution produced:

- Final Theta: `[-3.2414, 1.1273]`
- Final Cost: `4.51596`

## Visualizations

The notebook includes:

- Training data scatter plot.
- Linear Regression best-fit line.
- Cost vs. Iterations plot.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
01-linear-regression/
│
├── README.md
├── linear_regression_gradient_descent.ipynb
└── data.txt
```

## How to Run

1. Clone the repository.
2. Install the required libraries:

```bash
pip install numpy pandas matplotlib jupyter
```

3. Open the notebook:

```bash
jupyter notebook linear_regression_gradient_descent.ipynb
```

4. Make sure `data.txt` is in the same project folder.
5. Run all notebook cells.

## Learning Objectives

- Understand Linear Regression mathematically.
- Implement Gradient Descent from scratch.
- Understand how gradients update model parameters.
- Learn how to minimize a Cost Function.
- Visualize and evaluate model training.

---

**Part of my Machine Learning From Scratch journey.**
