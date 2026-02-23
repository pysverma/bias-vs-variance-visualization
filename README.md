# 📉 Bias vs Variance — Visualization & Simulation

Understanding the Bias–Variance Tradeoff is one of the most fundamental concepts in Machine Learning.

This repository demonstrates both the **visual intuition** and the **mathematical simulation** behind:

- Underfitting (High Bias)
- Overfitting (High Variance)
- Optimal Model Complexity
- Bias–Variance Tradeoff Curve

---

## 📌 Why This Project?

Many ML tutorials focus on building models.

Very few explain **why models fail** when they are too simple or too complex.

This project was built to deeply understand:

- How model complexity affects performance
- Why training error and test error behave differently
- How bias and variance mathematically interact

---

## 📊 Part 1 — Visual Demonstration

Using synthetic sine wave data with noise, we trained polynomial regression models with different degrees:

- Degree 1 → Underfitting (High Bias)
- Degree 4 → Good Fit
- Degree 15 → Overfitting (High Variance)

---

### 🔹 Training vs Test Error

As model complexity increases:

- Training error decreases continuously
- Test error decreases initially
- Then increases due to overfitting

---

## 📊 Part 2 — Bias–Variance Mathematical Simulation

Instead of visual intuition alone, we simulated:

- 100 different training datasets
- Multiple polynomial models
- Averaged predictions
- Computed:
  - Bias²
  - Variance
  - Total Error

### 🔹 Bias–Variance Tradeoff Curve

This demonstrates:

- Bias decreases as model complexity increases
- Variance increases as model complexity increases
- Total error is minimized at an optimal complexity

---

## 📐 The Theory

The expected prediction error can be decomposed as:

Total Error = Bias² + Variance + Irreducible Error

Where:

- **Bias** → Error due to incorrect assumptions
- **Variance** → Error due to sensitivity to training data
- **Irreducible Error** → Noise in the data

The goal of Machine Learning is to find the balance between Bias and Variance.

---

## 🛠 Tech Stack

- Python
- NumPy
- Matplotlib
- scikit-learn

---

## 🎯 Key Takeaways

- Simple models → High Bias, Low Variance
- Complex models → Low Bias, High Variance
- Optimal models balance both
- Understanding this tradeoff is critical for real-world ML systems

---

## 📌 Conclusion

This project focuses on strengthening Machine Learning fundamentals by combining:

- Visual intuition
- Mathematical simulation
- Practical implementation

Understanding Bias–Variance is essential before moving into advanced topics like regularization, cross-validation, and model optimization.
