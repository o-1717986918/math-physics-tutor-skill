# Python 数值计算参考 — 高数/大物验证工具

## 概述

本文件涵盖 SciPy + NumPy 的数值计算能力，用于验证高数和大物中的分析解。核心理念：**分析解值得信赖，但数值验证能给学生双重信心。**

## 环境要求

```bash
pip install numpy scipy
```

## 1. 数值积分 — 验证不定积分/定积分/反常积分结果

### 1.1 定积分验证

```python
import numpy as np
from scipy import integrate

# 例：验证 ∫₀^π sin(x)dx = 2
f = lambda x: np.sin(x)
result, error = integrate.quad(f, 0, np.pi)
# result ≈ 2.0, error ≈ 2.2e-14

# 例：验证 ∫₀^1 x²e^x dx
f = lambda x: x**2 * np.exp(x)
result, error = integrate.quad(f, 0, 1)
```

### 1.2 反常积分

```python
# 无穷区间：∫₀^∞ e^(-x)dx = 1
result, error = integrate.quad(lambda x: np.exp(-x), 0, np.inf)

# 无界函数：∫₀^1 dx/√x = 2
result, error = integrate.quad(lambda x: 1/np.sqrt(x), 0, 1)
```

### 1.3 二重/三重积分

```python
# 二重积分：∬ x*y dxdy, x∈[0,1], y∈[0,2]
result, error = integrate.dblquad(
    lambda y, x: x*y,  # 内层积分 y，外层 x
    0, 1,              # x 范围
    lambda x: 0, lambda x: 2  # y 范围
)

# 三重积分
result, error = integrate.tplquad(
    lambda z, y, x: x*y*z,
    0, 1, 0, 1, 0, 1  # x∈[0,1], y∈[0,1], z∈[0,1]
)
```

### 1.4 使用方法（在教学中的位置）

学生算出积分结果后，用数值积分快速验证：
```python
# 学生在 solve 步骤得到结果 analytical_result
# agent 在后台跑：
f = lambda x: <被积函数的numpy版>
numerical = integrate.quad(f, a, b)[0]
print(f"分析解：{analytical_result}, 数值验证：{numerical}")
if abs(analytical_result - numerical) < 1e-10:
    print("✓ 验证通过")
```

---

## 2. ODE 求解 — 验证微分方程通解/特解

### 2.1 初值问题

```python
from scipy.integrate import solve_ivp

# 例：验证 y' = y, y(0) = 1 → y = e^x
def ode(t, y):
    return y

sol = solve_ivp(ode, [0, 2], [1.0], method='RK45', rtol=1e-9)
# sol.t: 时间点, sol.y[0]: y 值
# 在 t=2 处：sol.y[0][-1] ≈ 7.389 ≈ e²

import numpy as np
print(f"数值解: {sol.y[0][-1]:.10f}")
print(f"分析解: {np.exp(2):.10f}")
```

### 2.2 常用求解器

| 求解器 | 适用场景 |
|--------|---------|
| `RK45` | 默认，非刚性 ODE |
| `RK23` | 低精度但快速 |
| `DOP853` | 高精度非刚性 |
| `Radau` | 刚性 ODE |
| `BDF` | 刚性 ODE |
| `LSODA` | 自动检测刚性/非刚性 |

### 2.3 二阶 ODE → 一阶方程组

```python
# y'' + ω²y = 0 → y = A sin(ωt) + B cos(ωt)
# 改写为：[y, y']' = [y', -ω²y]
def harmonic(t, state):
    y, v = state
    omega = 2.0
    return [v, -omega**2 * y]

sol = solve_ivp(harmonic, [0, 10], [1.0, 0.0], method='RK45', rtol=1e-9)
# 验证：sol.y[0][-1] 应与 cos(2*10) ≈ cos(20) 一致
```

### 2.4 方向场 + 积分曲线叠加

```python
import matplotlib.pyplot as plt

# 方向场 dy/dx = f(x,y)
def f(x, y): return x - y
X, Y = np.meshgrid(np.linspace(-3, 3, 15), np.linspace(-3, 3, 15))
U = np.ones_like(X)
V = f(X, Y)
N = np.sqrt(U**2 + V**2) + 1e-9

fig, ax = plt.subplots(figsize=(8, 8))
ax.quiver(X, Y, U/N, V/N, angles='xy', scale=30, alpha=0.5)

# 叠加积分曲线
for y0 in [-2, -1, 0, 1, 2]:
    sol = solve_ivp(lambda t, y: f(t, y), [-3, 3], [y0],
                    t_eval=np.linspace(-3, 3, 100), rtol=1e-9)
    ax.plot(sol.t, sol.y[0], 'b-', lw=1.5)
```

---

## 3. 求根 — 验证方程求解

### 3.1 一元方程求根

```python
from scipy.optimize import root_scalar

# 例：验证 x³ - 2x - 5 = 0 在 x=2 附近有解
f = lambda x: x**3 - 2*x - 5

# 二分法
result = root_scalar(f, bracket=[2, 3], method='bisect')
print(f"根: {result.root}")

# Newton 法（需要导数）
fprime = lambda x: 3*x**2 - 2
result = root_scalar(f, fprime=fprime, x0=2, method='newton')
```

### 3.2 方程组求根

```python
from scipy.optimize import root

# 例：x² + y² = 5, x·y = 2
def system(vars):
    x, y = vars
    return [x**2 + y**2 - 5, x*y - 2]

sol = root(system, [1, 2])  # 初始猜测
print(f"解: x={sol.x[0]:.6f}, y={sol.x[1]:.6f}")
```

---

## 4. 优化 — 验证极值/最值问题

### 4.1 一元函数极值

```python
from scipy.optimize import minimize_scalar

# 例：f(x) = x⁴ - 2x² + 1，求最小值
f = lambda x: x**4 - 2*x**2 + 1
result = minimize_scalar(f, bounds=(-2, 2), method='bounded')
# result.x ≈ ±1.0（两个极小值点），result.fun ≈ 0
```

### 4.2 多元函数极值

```python
from scipy.optimize import minimize

# 例：f(x,y) = x² + xy + y² - 3x - 3y
f = lambda vars: vars[0]**2 + vars[0]*vars[1] + vars[1]**2 - 3*vars[0] - 3*vars[1]
result = minimize(f, [0, 0])
# 验证与偏导等于零的分析解一致
```

### 4.3 约束优化 — 拉格朗日乘数法验证

```python
from scipy.optimize import minimize

# 例：max f(x,y) = xy subject to x + y = 10
# Lagrange 分析解：x=5, y=5, f=25
f = lambda vars: -vars[0] * vars[1]  # 负号：minimize → maximize

constraints = [{'type': 'eq', 'fun': lambda vars: vars[0] + vars[1] - 10}]
result = minimize(f, [1, 1], constraints=constraints)
# result.x ≈ [5, 5]，与 Lagrange 分析解一致
```

---

## 5. 线性代数 — 验证矩阵运算/特征值

### 5.1 特征值与特征向量

```python
import numpy as np

# 例：验证特征值
A = np.array([[1, 2], [2, 1]])
eigenvalues, eigenvectors = np.linalg.eig(A)
# eigenvalues ≈ [3, -1]

# 验证：A·v = λ·v
for i in range(len(eigenvalues)):
    lhs = A @ eigenvectors[:, i]
    rhs = eigenvalues[i] * eigenvectors[:, i]
    assert np.allclose(lhs, rhs)
```

### 5.2 矩阵分解

```python
# LU 分解
from scipy.linalg import lu
P, L, U = lu(A)

# QR 分解
Q, R = np.linalg.qr(A)

# SVD
U, S, Vt = np.linalg.svd(A)

# Cholesky（需正定）
L = np.linalg.cholesky(np.array([[4, 2], [2, 3]]))
```

### 5.3 线性方程组

```python
# Ax = b
A = np.array([[3, 1], [1, 2]])
b = np.array([9, 8])
x = np.linalg.solve(A, b)  # x ≈ [2, 3]

# 验证
assert np.allclose(A @ x, b)
```

### 5.4 条件数与数值稳定性

```python
cond = np.linalg.cond(A)
# cond > 1e15 → 病态矩阵，数值结果不可靠
```

---

## 6. FFT — 傅里叶级数验证

```python
import numpy as np

# 例：验证方波的傅里叶级数
T = 2 * np.pi
N = 1000
t = np.linspace(0, T, N, endpoint=False)
f = np.sign(np.sin(t))  # 方波

# FFT
F = np.fft.fft(f) / N
freq = np.fft.fftfreq(N, d=T/N)

# 重构（只用前 K 项）
K = 20
f_reconstructed = np.zeros(N, dtype=complex)
for k in range(-K, K+1):
    idx = k if k >= 0 else N + k
    f_reconstructed += F[idx] * np.exp(1j * 2*np.pi * freq[idx] * t)

# f_reconstructed.real 应与原始方波近似
# 验证 Gibbs 现象：不连续点处有振荡
```

---

## 7. 插值与拟合

### 7.1 多项式拟合

```python
# 最小二乘多项式拟合
x = np.array([0, 1, 2, 3, 4, 5])
y = np.array([0, 0.8, 0.9, 0.1, -0.8, -1.0])
coeffs = np.polyfit(x, y, 3)  # 3次多项式
p = np.poly1d(coeffs)

# 验证：p(x_i) 应接近 y_i
```

### 7.2 插值

```python
from scipy.interpolate import interp1d, CubicSpline

# 线性插值
f_linear = interp1d(x, y, kind='linear')

# 三次样条
f_spline = CubicSpline(x, y)
```

---

## 8. 数学/物理专用验证工具函数

### 8.1 通用验证包装器

```python
def verify_integral(f_numpy, analytical_result, a, b, tol=1e-10):
    """验证定积分结果"""
    from scipy import integrate
    numerical, error = integrate.quad(f_numpy, a, b)
    diff = abs(analytical_result - numerical)
    return {
        'analytical': analytical_result,
        'numerical': numerical,
        'error_estimate': error,
        'difference': diff,
        'passed': diff < tol
    }

def verify_ode(ode_func, analytical_func, t_span, y0, t_check, tol=1e-8):
    """验证 ODE 解"""
    from scipy.integrate import solve_ivp
    import numpy as np
    sol = solve_ivp(ode_func, t_span, y0, method='RK45', rtol=1e-9)
    numerical = sol.y[0][-1]
    analytical = analytical_func(t_check)
    diff = abs(numerical - analytical)
    return {
        'analytical': analytical,
        'numerical': numerical,
        'difference': diff,
        'passed': diff < tol
    }

def verify_roots(f_numpy, analytical_roots, bracket, tol=1e-10):
    """验证求根结果"""
    from scipy.optimize import root_scalar
    import numpy as np
    result = root_scalar(f_numpy, bracket=bracket, method='bisect')
    diff = abs(result.root - analytical_roots)
    return {
        'analytical': analytical_roots,
        'numerical': result.root,
        'difference': diff,
        'passed': diff < tol
    }

def verify_extrema(f_numpy, analytical_point, bounds, tol=1e-8):
    """验证极值点"""
    from scipy.optimize import minimize_scalar
    import numpy as np
    result = minimize_scalar(f_numpy, bounds=bounds, method='bounded')
    diff = abs(result.x - analytical_point)
    return {
        'analytical_x': analytical_point,
        'numerical_x': result.x,
        'numerical_f': result.fun,
        'difference': diff,
        'passed': diff < tol
    }

def verify_gradient(f_numpy, analytical_grad, point, h=1e-8, tol=1e-6):
    """数值梯度验证分析梯度（多元函数）"""
    import numpy as np
    n = len(point)
    numerical_grad = np.zeros(n)
    for i in range(n):
        p_plus = point.copy()
        p_minus = point.copy()
        p_plus[i] += h
        p_minus[i] -= h
        numerical_grad[i] = (f_numpy(p_plus) - f_numpy(p_minus)) / (2*h)
    analytical = analytical_grad(point)
    diff = np.max(np.abs(numerical_grad - analytical))
    return {
        'numerical_grad': numerical_grad,
        'analytical_grad': analytical,
        'max_diff': diff,
        'passed': diff < tol
    }
```

### 8.2 物理量纲检查

```python
def dimensional_check(result_units, expected_units):
    """检查物理结果量纲"""
    # 例：速度 = m/s, 验证结果是 LT⁻¹
    from sympy.physics.units import convert_to, Dimension
    # 使用 sympy dimension 系统验证
    pass
```

---

## 9. 在教学中使用计算脚本的原则

### 什么情况下做数值验证

| 场景 | 是否验证 | 理由 |
|------|----------|------|
| 学生刚算出解析解 | **必验证** | 给学生双重信心，展示数值方法 |
| 学生解题过程中 | **不插话** | 先让学生完成推理 |
| 解析解看起来很复杂 | **必验证** | 防止分析推导中的代数错误 |
| 纯概念问题 | 不需要 | 数值方法无帮助 |
| 证明题 | 可选 | 对具体参数做数值演示 |
| 参数含变量（无具体值） | **选参数验证** | 代入几个典型参数值 |

### 展示原则

1. **不喧宾夺主**：分析推理是主线，数值验证是辅助确认
2. **解释差异**：如果数值和分析结果不同，诊断原因（积分精度？符号错误？条件假设？）
3. **教方法不教工具**：不只是跑代码，要解释"为什么数值方法可以验证分析结果"
4. **代码简洁**：5行以内的验证代码直接嵌入回复，复杂的放文件
