# 01 - Linear Regression

Linear regression implementations built from scratch with Python and NumPy (no scikit-learn model training).

## Contents

| File | Description |
| --- | --- |
| `linear_regression_gradient_descent.ipynb` | Univariate linear regression with gradient descent (population vs. profit) |
| `Multivariable_Regression.ipynb` | Multivariable linear regression with gradient descent (house price features) |
| `GD.py` | Small standalone gradient descent demo on synthetic data |
| `data.txt` | Dataset for the univariate notebook (`population`, `profit`) |
| `house_prices.csv` | Dataset for the multivariable notebook |

## 1) Univariate Linear Regression (Notebook)

**Notebook:** `linear_regression_gradient_descent.ipynb`  
**Dataset:** `data.txt` (same folder)

### Concepts
- Hypothesis: `h(x) = theta0 + theta1 * x`
- Cost: Mean Squared Error (with 1/2 factor)
- Optimization: Batch Gradient Descent

### Training configuration (from notebook)
- Learning rate (alpha): `0.01`
- Iterations: `1000`
- Initial theta: `[0, 0]`

### Reported results (saved notebook output)
- Final theta: `[-3.2414, 1.1273]`
- Final cost: `4.51596`

### Run
```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook linear_regression_gradient_descent.ipynb
```
Run all cells from inside the `01-linear-regression/` folder so `data.txt` resolves correctly.

## 2) Multivariable Linear Regression (Notebook)

**Notebook:** `Multivariable_Regression.ipynb`  
**Dataset:** `house_prices.csv` (same folder)

### Concepts
- Multivariable linear regression
- Feature scaling / normalization
- Vectorized gradient descent
- Cost tracking over iterations

### Run
```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook Multivariable_Regression.ipynb
```
Run all cells from inside the `01-linear-regression/` folder so `house_prices.csv` resolves correctly.

## 3) Gradient Descent Demo Script

**Script:** `GD.py`

A minimal standalone script that generates random linear data and fits it with gradient descent (prints loss/parameters per epoch).

```bash
pip install numpy
python GD.py
```
