# 01 - Linear Regression

Linear regression implementations built from scratch with Python and NumPy (no scikit-learn model training).

## Contents

| File | Description |
| --- | --- |
| `notebooks/univariate_linear_regression.ipynb` | Univariate linear regression with gradient descent (population vs. profit) |
| `notebooks/multivariable_linear_regression.ipynb` | Multivariable linear regression with gradient descent (house price features) |
| `gd_demo.py` | Small standalone gradient descent demo on synthetic data |
| `data/data.txt` | Dataset for the univariate notebook (`population`, `profit`) |
| `data/house_prices.csv` | Dataset for the multivariable notebook |

## 1) Univariate Linear Regression (Notebook)

**Notebook:** `notebooks/univariate_linear_regression.ipynb`  
**Dataset:** `data/data.txt`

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
jupyter notebook notebooks/univariate_linear_regression.ipynb
```
Run all cells from inside the `01-linear-regression/notebooks/` folder so `../data/data.txt` resolves correctly.

## 2) Multivariable Linear Regression (Notebook)

**Notebook:** `notebooks/multivariable_linear_regression.ipynb`  
**Dataset:** `data/house_prices.csv`

### Concepts
- Multivariable linear regression
- Feature scaling / normalization
- Vectorized gradient descent
- Cost tracking over iterations

### Run
```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook notebooks/multivariable_linear_regression.ipynb
```
Run all cells from inside the `01-linear-regression/notebooks/` folder so `../data/house_prices.csv` resolves correctly.

## 3) Gradient Descent Demo Script

**Script:** `gd_demo.py`

A minimal standalone script that generates random linear data and fits it with gradient descent (prints loss/parameters per epoch).

```bash
pip install numpy
python gd_demo.py
```
