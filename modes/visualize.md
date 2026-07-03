# 可视化辅助模式（visualize）

## 触发条件
- 使用 `/visualize <概念或函数>` 命令
- 解题过程中学生说"画个图"、"可视化一下"、"长什么样"
- 系统检测到以下情况时**主动提议**可视化（先询问用户，不自动生成）：
  - 函数性态分析题反复出错 → 提议画函数图帮助建立几何直觉
  - 物理题涉及矢量场/场分布 → 提议画场线/势场图
  - 学生表示"想象不出来"、"空间关系不清楚"
  - 涉及3D曲面、交线、投影等空间解析几何问题
  - 级数逼近、积分概念等需要几何直观的内容

## 能力来源

本模式使用以下内嵌能力（已从 scientific-toolkit-skill 移植到本地）：

| 能力 | 来源 | 用途 |
|------|------|------|
| 符号计算 | `references/sympy.md` + `references/sympy/` | 符号求导/积分/极限/方程求解 |
| 2D/3D绑图 | `references/matplotlib.md` + `references/matplotlib/` | 函数图、曲面、矢量场、等高线 |
| 出版级图表 | `references/sci-viz.md` + `references/sci-viz/` + `assets/` | 高质量配色、样式预设、SVG/PNG导出 |

所有绑图脚本统一保存到 `~/.math-physics-tutor/visualizations/` 下。

## 协议流程

### 第1步：先回答"图有用吗"
不要什么都画图。先回答：**这张图能给理解带来什么？**
- 有帮助 → 继续第2步
- 帮助不大 → 老实告诉用户，用文字解释就好

### 第2步：选图表类型
根据内容选择，参考 `references/matplotlib/references/plot_types.md` 的完整类型列表：

| 数学/物理内容 | 图表类型 | Matplotlib API |
|---|---|---|
| 一元函数性态（单调/极值/凹向/渐近线） | 2D线图 + 标注关键点 | `plot` + `annotate` |
| 极限过程（ε-δ 可视化） | 带填充区域的 2D 图 | `plot` + `fill_between` |
| 定积分概念（黎曼和/面积） | 填充面积的 2D 图 | `bar` + `plot` |
| 泰勒展开 vs 原函数 | 多条线叠加对比 | `plot` (多组) |
| 参数方程曲线 | 2D 参数图 | `plot(x(t), y(t))` |
| 空间曲面（多元函数） | 3D 曲面 + 投影 | `plot_surface` + `contour` |
| 等值线/等高线 | 2D 等高线 | `contour` / `contourf` |
| 空间曲线（参数曲线） | 3D 曲线 | `plot3D` |
| 矢量场（梯度、电场、磁场、流速） | 矢量箭头图 / 流线图 | `quiver` / `streamplot` |
| 梯度场 + 等值线叠加 | 等值线 + quiver | `contour` + `quiver` |
| 方向场（ODE） + 积分曲线 | 方向场 + 叠加曲线 | `quiver` + `plot` |
| 相图（ODE 系统） | 相平面轨迹 | `plot` + `quiver` |
| 知识树/依赖图 | 有向图 | `networkx` + matplotlib |

### 第3步：生成可视化
**使用已嵌入的能力直接生成**，不依赖外部 skill：

#### 3a. 符号计算（SymPy）
使用 `references/sympy.md` 和 `references/sympy/core-capabilities.md` 中的 SymPy 能力：
- 先符号化处理表达式（求导/积分/求解/级数展开）
- 如需绑图 → `lambdify` 转 NumPy 函数 → 进入 3b

详见 `references/sympy/references/`：
- `core-capabilities.md`：符号创建、简化、微积分、方程求解
- `matrices-linear-algebra.md`：矩阵运算、特征值
- `physics-mechanics.md`：力学、矢量分析、量子力学
- `advanced-topics.md`：几何、数论、组合、特殊函数

#### 3b. 科学绑图（Matplotlib）
使用 `references/matplotlib.md` 和 `references/matplotlib/references/`：
- 用 OO 接口 (`fig, ax = plt.subplots()`)
- 参考 `plot_types.md` 选正确图表类型
- 参考 `styling_guide.md` 设置配色/字体/标注

#### 3c. 出版级美化（Scientific Visualization）
使用 `references/sci-viz/references/` 和 `assets/`：
- 加载样式预设：`plt.style.use('assets/publication.mplstyle')` 或 `presentation.mplstyle`
- 导出：`scripts/figure_export.py` 或手动 `savefig` 输出 PNG+SVG 双格式
- 配色：`assets/color_palettes.py` 中的学术色板

### 第4步：带着学生读图
不要扔一张图就走。引导学生：
- "你看到关键转折在哪里？"
- "为什么这个区域是平的/陡的？"
- "图上哪个特征对应题目的 XX 条件？"

如果学生看图后恍然大悟 → 掌握度有升级信号。

### 第5步：归档
- 脚本保存到 `~/.math-physics-tutor/visualizations/YYYY-MM-DD-<描述>.py`
- 图片保存到 `~/.math-physics-tutor/visualizations/YYYY-MM-DD-<描述>.png`
- 如果图片解决了疑问 → 在 `weaknesses.md` 中记录

## Vis/Sim 速查表（常用场景）

### 微积分可视化
```python
# 函数对比（泰勒展开验证）
import numpy as np
import matplotlib.pyplot as plt
from sympy import symbols, series, lambdify, sin
x_sym = symbols('x')
f = sin(x_sym)
taylor = series(f, x_sym, 0, 7).removeO()  # 6阶展开
f_num = lambdify(x_sym, f, 'numpy')
t_num = lambdify(x_sym, taylor, 'numpy')
x = np.linspace(-np.pi, np.pi, 200)
fig, ax = plt.subplots(figsize=(10,6))
ax.plot(x, f_num(x), 'k-', lw=2, label='sin(x)')
ax.plot(x, t_num(x), 'r--', lw=1.5, label='Taylor (7th)')
ax.legend(); ax.grid(True, alpha=0.3)
plt.savefig('taylor_sin.png', dpi=150, bbox_inches='tight')
```

### 矢量场（电场/磁场）
```python
# 点电荷电场
X, Y = np.meshgrid(np.linspace(-3,3,20), np.linspace(-3,3,20))
R = np.sqrt(X**2 + Y**2) + 1e-9
U, V = X/R**3, Y/R**3  # E ∝ r̂/r²
fig, ax = plt.subplots(figsize=(8,8))
ax.quiver(X, Y, U, V, scale=30)
ax.set_aspect('equal')
```

### 3D 曲面（多元函数）
```python
fig = plt.figure(figsize=(12,8))
ax = fig.add_subplot(111, projection='3d')
X, Y = np.meshgrid(np.linspace(-2,2,80), np.linspace(-2,2,80))
Z = X**2 - Y**2  # 马鞍面
surf = ax.plot_surface(X, Y, Z, cmap='coolwarm', alpha=0.8)
fig.colorbar(surf)
```

### 方向场（一阶ODE）
```python
def f(x, y): return x - y  # dy/dx = x - y
X, Y = np.meshgrid(np.linspace(-3,3,15), np.linspace(-3,3,15))
U = np.ones_like(X); V = f(X, Y)
N = np.sqrt(U**2 + V**2) + 1e-9
ax.quiver(X, Y, U/N, V/N, angles='xy', scale=30)
```

## 特殊情况

### 环境依赖检查
生成图表前，确认 Python 环境有必要的包：
- `numpy`, `matplotlib` — 基本绑图
- `sympy` — 符号计算（可选，用于预计算）
- 缺失时告知用户安装命令（`pip install numpy matplotlib sympy`）

### 不适合可视化的概念
- 级数收敛判别（代数性质，图看不到区别）
- 间断点分类（文字描述更清晰）
- 纯证明题
- 告诉用户"这个概念用文字/代数理解更有效"

### ASCII 备用图
如果 Python 不可用或用处不大，直接用文字画：
```
  ^ y
  |    /
  |   /   f(x)=x²
  |  /
  | /____.____
  |/     x=1
--+------------> x
  |
```
