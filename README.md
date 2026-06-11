**POLYNOMIAL REGRESSION MODEL SELECTION — KEY TAKEAWAYS:**

---

## Built:

A pipeline that tests polynomial degrees 1-5, fits each model using the normal equation, and selects the best degree by comparing training loss.

---

## Learned:

- **Feature transformation**: Same input `X`, transformed into powers (X, X², X³...)
- **Normal equation**: `θ = (XᵀX)⁻¹Xᵀy` — one-shot solution, no gradient descent
- **Bias-variance tradeoff**: Degree 1 underfits, degree 5 overfits, degree 3 hits the sweet spot
- **Model selection**: Loop through candidates, pick lowest loss

---

## What to improve next:

- Use **train/test split** instead of evaluating on training data
- Add **regularization** (Ridge/Lasso) to penalize high-degree coefficients
- Try **cross-validation** for more reliable model selection
- Test on **real datasets** with multiple features

---

## One-liner summary:

> Higher degree polynomials fit training data better, but eventually fit the noise — find the balance with validation.
