## Experiment 2: Introducing Different Libraries of Python (`NumPy`, `SymPy`, `Matplotlib`)

### Aim
Introduce different libraries of Python (`NumPy`, `SymPy`, `Matplotlib`) which serve as effective tools in solving mathematical and engineering problems.

### Theory & Computational Context
* **Analytical Formulation:** Engineering mathematics requires two complementary modes of computation:
  1. **Symbolic Computer Algebra (`SymPy`):** Exact manipulation of algebraic expressions, analytical differentiation $\frac{df}{dx}$, indefinite/definite integration $\int f(x)\,dx$, limits $\lim_{x \to x_0} f(x)$, and Taylor series expansions $\sum_{n=0}^N \frac{f^{(n)}(0)}{n!}x^n$.
  2. **Vectorized Tensor & Array Computing (`NumPy`):** Discretizing continuous domains $[a, b]$ into $N$-point vectors $\mathbf{x} \in \mathbb{R}^N$ and 2D matrices $\mathbf{A} \in \mathbb{R}^{M \times N}$ to perform simultaneous element-wise operations without slow scalar loops.
* **Computational Bridge:** `SymPy` derives the exact closed-form mathematical formula, `sp.lambdify()` compiles that symbolic expression into a fast `NumPy` vector function, and `Matplotlib` renders the resulting curves, bar charts, and statistical histograms.

### Algorithm
* **Step 1:** Import `numpy as np`, `sympy as sp`, and `matplotlib.pyplot as plt`.
* **Step 2:** Create 1D and 2D `NumPy` arrays (`array`, `zeros`, `ones`, `arange`, `linspace`), and perform element-wise arithmetic, mathematical evaluations (`sin`, `exp`, `sqrt`), reshaping, slicing, aggregations (`sum`, `mean`, `max`, `min`), and broadcasting.
* **Step 3:** Define symbolic variables in `SymPy` using `sp.symbols()`, and perform algebraic simplification (`sp.simplify`), expansion (`sp.expand`), and equation solving (`sp.Eq`, `sp.solve`).
* **Step 4:** Perform symbolic calculus operations in `SymPy`: differentiation (`sp.diff`), integration (`sp.integrate`), limits (`sp.limit`), and series expansion (`sp.series`).
* **Step 5:** Generate and customize scientific plots in `Matplotlib`, including line plots, scatter plots, bar plots, and histograms.

### Case
1. **NumPy:** Create 1D array `[1, 2, 3, 4, 5]` and 2D array `[[1, 2, 3], [4, 5, 6]]`; evaluate element-wise operations on `a = [1, 2, 3]` and `b = [4, 5, 6]`; compute $\sin([0, \pi/2, \pi])$, $e^a$, and $\sqrt{a}$; reshape `np.arange(6)` to `(2,3)`; slice and aggregate arrays; and broadcast a 1D array across a 2D array.
2. **SymPy:** Simplify and expand $x^2 + 2x + 1 = (x+1)^2$; solve $x^2 - 4 = 0$; differentiate and integrate $f(x) = \sin(x)e^x$; evaluate $\lim_{x \to 0} \frac{\sin x}{x}$; and compute the Maclaurin series of $e^x$ up to $O(x^6)$.
3. **Matplotlib:** Plot line and scatter data $x = [1, 2, 3, 4, 5], y = [2, 3, 5, 7, 11]$, categorical bar charts, and normal distribution histograms.

```{pyodide-python}
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

array_1d = np.array([1, 2, 3, 4, 5])
array_2d = np.array([[1, 2, 3], [4, 5, 6]])
a, b = np.array([1, 2, 3]), np.array([4, 5, 6])

print("=== 1. NUMPY ARRAYS & OPERATIONS ===")
print("1D Array:", array_1d, "| Add:", a + b, "| Mul:", a * b)
print(f"Sum: {np.sum(array_1d)}, Mean: {np.mean(array_1d)}, Max: {np.max(array_1d)}, Min: {np.min(array_1d)}")
print("Broadcasted 2D + 1D:\n", array_2d + a)

x, y = sp.symbols('x y')
f_calc = sp.sin(x) * sp.exp(x)
print("\n=== 2. SYMPY SYMBOLIC COMPUTATION ===")
print("Simplified x^2+2x+1:", sp.simplify(x**2 + 2*x + 1), "| Roots of x^2-4=0:", sp.solve(sp.Eq(x**2 - 4, 0), x))
print("Derivative:", sp.diff(f_calc, x), "| Integral:", sp.integrate(f_calc, x))
print("Limit sin(x)/x -> 0:", sp.limit(sp.sin(x)/x, x, 0), "| Series e^x:", sp.series(sp.exp(x), x, 0, 6))

x_data, y_data = [1, 2, 3, 4, 5], [2, 3, 5, 7, 11]
np.random.seed(ROLL_SEED)
fig, axes = plt.subplots(1, 3, figsize=(12, 3.5))
axes[0].plot(x_data, y_data, color='green', marker='o', linestyle='dashed', linewidth=2, markersize=8)
axes[0].set_title('Customized Line Plot'); axes[0].set_xlabel('x-axis'); axes[0].set_ylabel('y-axis'); axes[0].grid(True, alpha=0.3)

axes[1].bar(['A', 'B', 'C', 'D'], [4, 7, 1, 8], color=['royalblue', 'teal', 'darkorange', 'crimson'])
axes[1].set_title('Basic Bar Plot'); axes[1].set_xlabel('Categories'); axes[1].set_ylabel('Values')

axes[2].hist(np.random.randn(1000), bins=30, color='steelblue', edgecolor='white')
axes[2].set_title('Basic Histogram'); axes[2].set_xlabel('Value'); axes[2].set_ylabel('Frequency')
plt.tight_layout()
plt.show()
```

### Result and Discussion
Executed array manipulations in `NumPy`, symbolic algebra and calculus operations in `SymPy`, and multi-panel visualizations in `Matplotlib`.
