# 全真模拟题（一）

## 一、填空题（每题3分，共30分）

1. 近似值 $x^* = 3.14$ 有 ______ 位有效数字。

2. 机器数系 $F(10,3,-2,2)$ 中，最小的正数是 ______。

3. 十进制数 $0.625$ 转换为二进制（保留4位小数，0舍1入）为 ______。

4. 已知 $f(0)=1, f(1)=3, f(2)=7$，二次Lagrange插值多项式 $L_2(x) = $ ______。

5. 已知 $f(1)=2, f(2)=5, f(3)=10$，一阶差商 $f[1,2] = $ ______。

6. 切比雪夫多项式 $T_3(x) = $ ______。

7. 梯形公式的代数精度为 ______。

8. 复化梯形公式 $T_n = \frac{h}{2}[f(a) + 2\sum_{k=1}^{n-1} f(x_k) + f(b)]$ 中，$h = $ ______。

9. 向量 $x = [1, -2, 3]^T$ 的 $\|x\|_\infty = $ ______。

10. Jacobi迭代收敛的充要条件是迭代矩阵的谱半径 ______。

---

## 二、程序填空题（每题2.5分，共10分）

1. 下面是列主元高斯消去法的消元过程，请填空：

```python
for k in range(n):
    # 选主元
    max_val = abs(A[k][k])
    max_row = k
    for i in range(k+1, n):
        if abs(A[i][k]) > max_val:
            max_val = abs(A[i][k])
            max_row = i
    # 交换行
    A[k], A[max_row] = A[max_row], A[k]
    b[k], b[max_row] = b[max_row], b[k]
    # 消元
    for i in range(k+1, n):
        m = ______(1)  # 填空：计算乘数
        for j in range(k, n):
            A[i][j] -= m * A[k][j]
        b[i] -= m * b[k]
```

2. 下面是Lagrange插值的基函数计算，请填空：

```python
def lagrange_basis(x, nodes, i):
    n = len(nodes)
    result = 1.0
    for j in range(n):
        if j != i:
            result *= ______(2)  # 填空：计算基函数
    return result
```

3. 下面是复化梯形公式，请填空：

```python
def composite_trapezoidal(f, a, b, n):
    h = (b - a) / n
    result = ______(3)  # 填空：初始化
    for k in range(1, n):
        result += f(a + k * h)
    result *= h
    result += h/2 * (f(a) + f(b))
    return result
```

4. 下面是最速下降法的步长计算，请填空：

```python
def steepest_descent_step(A, b, x):
    r = b - A @ x
    alpha = ______(4)  # 填空：计算步长
    x_new = x + alpha * r
    return x_new
```

---

## 三、解答题（共60分）

1.（10分）用交错点法求 $f(x) = x^2$ 在区间 $[0, 1]$ 上的一次最佳一致逼近多项式。

2.（10分）已知 $f(0)=1, f(1)=2, f(2)=9$，用二次Newton插值多项式估计 $f(3)$。

3.（10分）求 $f(x) = \sqrt{x}$ 在区间 $[0, 1]$ 上的一次最佳平方逼近多项式。

4.（10分）用列主元消去法解方程组：
$$\begin{bmatrix}1 & 2 & 1 \\ 3 & 8 & 1 \\ 2 & 4 & 5\end{bmatrix}\begin{bmatrix}x_0 \\ x_1 \\ x_2\end{bmatrix} = \begin{bmatrix}4 \\ 12 \\ 10\end{bmatrix}$$

5.（10分）用复化梯形公式（n=4）计算 $\int_0^1 \frac{1}{1+x^2} dx$。

6.（10分）判断Jacobi迭代法求解以下方程组是否收敛：
$$\begin{bmatrix}5 & 1 & 1 \\ 1 & 5 & 1 \\ 1 & 1 & 5\end{bmatrix}\begin{bmatrix}x_0 \\ x_1 \\ x_2\end{bmatrix} = \begin{bmatrix}7 \\ 7 \\ 7\end{bmatrix}$$

---

## 参考答案

### 一、填空题

1. **3**
   - $3.14 = 0.314 \times 10^1$，第一位是3
   - 误差限 $0.005 = 0.5 \times 10^{-2}$
   - 有3位有效数字

2. **$10^{-3}$**
   - 最小正数：$0.100 \times 10^{-2} = 10^{-3}$

3. **0.1010**
   - $0.625 \times 2 = 1.25$ → 1
   - $0.25 \times 2 = 0.5$ → 0
   - $0.5 \times 2 = 1.0$ → 1
   - $0.0 \times 2 = 0.0$ → 0
   - 二进制：0.1010

4. **$x^2 + x + 1$**
   - $L_2(x) = 1 \cdot \frac{(x-1)(x-2)}{(0-1)(0-2)} + 3 \cdot \frac{(x-0)(x-2)}{(1-0)(1-2)} + 7 \cdot \frac{(x-0)(x-1)}{(2-0)(2-1)}$
   - $= \frac{x^2-3x+2}{2} + \frac{3x^2-6x}{-1} + \frac{7x^2-7x}{2}$
   - $= \frac{1}{2}x^2 - \frac{3}{2}x + 1 - 3x^2 + 6x + \frac{7}{2}x^2 - \frac{7}{2}x$
   - $= x^2 + x + 1$

5. **3**
   - $f[1,2] = \frac{f(1) - f(2)}{1 - 2} = \frac{2 - 5}{-1} = 3$

6. **$4x^3 - 3x$**
   - $T_3(x) = 4x^3 - 3x$

7. **1**
   - 梯形公式对一次多项式精确，二次不精确

8. **$\frac{b-a}{n}$**
   - $h$ 是步长

9. **3**
   - $\|x\|_\infty = \max(|1|, |-2|, |3|) = 3$

10. **$\rho(G) < 1$**

---

### 二、程序填空题

1. **$A[i][k] / A[k][k]$**
   - 乘数 = 当前元素 / 主元

2. **$(x - nodes[j]) / (nodes[i] - nodes[j])$**
   - Lagrange基函数公式

3. **0**
   - 初始值为0，后续累加

4. **$\frac{r^T r}{r^T A r}$**
   - 最速下降法步长公式

---

### 三、解答题

**第1题**：

设 $p(x) = a_0 + a_1 x$

$f'(x) = 2x$，令 $f'(x_1) = a_1$，得 $x_1 = \frac{a_1}{2}$

三个交错点：$0, x_1, 1$

方程组：
$$\begin{cases}
0 - a_0 = \rho \\
x_1^2 - a_0 - a_1 x_1 = -\rho \\
1 - a_0 - a_1 = \rho
\end{cases}$$

由(1)和(3)：$a_0 = -\rho$，$1 - a_0 - a_1 = \rho$

代入：$1 + \rho - a_1 = \rho$，得 $a_1 = 1$

$x_1 = \frac{1}{2}$

由(2)：$\frac{1}{4} + \rho - \frac{1}{2} = -\rho$

$\rho = \frac{1}{4}$，$a_0 = -\frac{1}{4}$

$p(x) = x - \frac{1}{4}$

---

**第2题**：

差商表：

| $x$ | $f(x)$ | 一阶 | 二阶 |
|-----|--------|------|------|
| 0 | 1 | | |
| | | $\frac{1-2}{0-1}=1$ | |
| 1 | 2 | | $\frac{1-7}{0-2}=3$ |
| | | $\frac{2-9}{1-2}=7$ | |
| 2 | 9 | | |

Newton插值：$N_2(x) = 1 + 1 \cdot x + 3 \cdot x(x-1)$

$f(3) \approx N_2(3) = 1 + 3 + 3 \cdot 6 = 22$

---

**第3题**：

设 $p(x) = a_0 + a_1 x$

内积：
- $(1,1) = 1$
- $(1,x) = \frac{1}{2}$
- $(x,x) = \frac{1}{3}$
- $(f,1) = \int_0^1 \sqrt{x} dx = \frac{2}{3}$
- $(f,x) = \int_0^1 x\sqrt{x} dx = \frac{2}{5}$

法方程组：
$$\begin{cases}
a_0 + \frac{1}{2}a_1 = \frac{2}{3} \\
\frac{1}{2}a_0 + \frac{1}{3}a_1 = \frac{2}{5}
\end{cases}$$

解得：$a_0 = \frac{4}{15}$，$a_1 = \frac{4}{5}$

$p(x) = \frac{4}{15} + \frac{4}{5}x$

---

**第4题**：

第1列主元：3，交换第1、2行：
$$\begin{bmatrix}3 & 8 & 1 \\ 1 & 2 & 1 \\ 2 & 4 & 5\end{bmatrix}\begin{bmatrix}x_0 \\ x_1 \\ x_2\end{bmatrix} = \begin{bmatrix}12 \\ 4 \\ 10\end{bmatrix}$$

消元后：
$$\begin{bmatrix}3 & 8 & 1 \\ 0 & -\frac{2}{3} & \frac{2}{3} \\ 0 & -\frac{4}{3} & \frac{13}{3}\end{bmatrix}\begin{bmatrix}x_0 \\ x_1 \\ x_2\end{bmatrix} = \begin{bmatrix}12 \\ 0 \\ 2\end{bmatrix}$$

继续消元得上三角，回代：

$x_2 = \frac{6}{13}$，$x_1 = \frac{18}{13}$，$x_0 = \frac{2}{13}$

---

**第5题**：

$h = \frac{1}{4} = 0.25$

$T_4 = \frac{0.25}{2}[f(0) + 2(f(0.25) + f(0.5) + f(0.75)) + f(1)]$

$= 0.125[1 + 2(\frac{16}{17} + \frac{4}{5} + \frac{16}{25}) + \frac{1}{2}]$

$= 0.125[1 + 2 \cdot \frac{1348}{425} + 0.5]$

$\approx 0.7828$

精确值 $\frac{\pi}{4} \approx 0.7854$

---

**第6题**：

$D = 5I$，$L+U = A - D$

$G_J = D^{-1}(L+U) = \frac{1}{5}\begin{bmatrix}0 & -1 & -1 \\ -1 & 0 & -1 \\ -1 & -1 & 0\end{bmatrix}$

特征值：$\lambda_1 = -\frac{2}{5}$，$\lambda_{2,3} = \frac{1}{5}$

$\rho(G_J) = \frac{2}{5} < 1$

Jacobi迭代法收敛。
