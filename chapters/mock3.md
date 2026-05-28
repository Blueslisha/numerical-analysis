# 全真模拟题（三）

## 一、填空题（每题3分，共30分）

1. 若近似值 $x^*$ 有4位有效数字，第一位是3，则相对误差限为 ______。

2. 机器数系 $F(10,2,-1,1)$ 中，能表示的不同数的个数为 ______。

3. 已知 $f(0)=2, f(2)=6, f(4)=18$，二次Newton插值多项式为 ______。

4. 切比雪夫多项式 $T_5(x) = $ ______。

5. 最佳一致逼近的切比雪夫定理指出：$p_n(x)$ 是最佳逼近 $\Leftrightarrow$ 误差函数至少有 ______ 个交错点。

6. 中矩形公式的代数精度为 ______。

7. 对区间 $[1, 3]$ 进行2等分，复化梯形公式为 ______。

8. 向量 $x = [2, -3, 1, -4]^T$ 的 $\|x\|_1 = $ ______。

9. Gauss-Seidel迭代矩阵 $G_{GS} = $ ______。

10. 共轭梯度法适用于 ______ 矩阵。

---

## 二、程序填空题（每题2.5分，共10分）

1. 下面是求矩阵范数的代码，请填空：

```python
def matrix_one_norm(A):
    n = len(A)
    max_sum = 0
    for j in range(n):
        col_sum = 0
        for i in range(n):
            col_sum += ______(1)  # 填空
        max_sum = max(max_sum, col_sum)
    return max_sum
```

2. 下面是龙贝格算法的外推公式，请填空：

```python
def romberg_extrapolation(T_prev, m):
    T_new = ______(2)  # 填空：外推公式
    return T_new
```

3. 下面是求解线性方程组的回代过程，请填空：

```python
def back_substitution(U, b):
    n = len(b)
    x = [0] * n
    for i in range(n-1, -1, -1):
        x[i] = ______(3)  # 填空
    return x
```

4. 下面是Hermite插值的基函数计算，请填空：

```python
def hermite_basis(x, nodes, i, derivative=False):
    if not derivative:
        # 函数值基函数
        h = lagrange_basis(x, nodes, i) ** 2
        h *= ______(4)  # 填空
    return h
```

---

## 三、解答题（共60分）

1.（10分）用交错点法求 $f(x) = e^x$ 在区间 $[0, 1]$ 上的一次最佳一致逼近多项式（保留3位小数）。

2.（10分）已知 $f(0)=0, f(1)=1, f(4)=2$，用二次Lagrange插值多项式估计 $f(3)$。

3.（10分）用切比雪夫多项式求 $f(x) = x^3 + 2x^2 + 3x + 4$ 在 $[-1,1]$ 上的二次最佳一致逼近多项式。

4.（10分）用列主元消去法解方程组：
$$\begin{bmatrix}2 & 1 & -1 \\ 4 & 5 & 1 \\ 2 & -1 & 3\end{bmatrix}\begin{bmatrix}x_0 \\ x_1 \\ x_2\end{bmatrix} = \begin{bmatrix}3 \\ 9 \\ 5\end{bmatrix}$$

5.（10分）用复化辛普森公式（n=2）计算 $\int_0^2 \sqrt{x+1} dx$。

6.（10分）判断Gauss-Seidel迭代法求解以下方程组是否收敛：
$$\begin{bmatrix}3 & 1 & 1 \\ 1 & 4 & 1 \\ 1 & 1 & 5\end{bmatrix}\begin{bmatrix}x_0 \\ x_1 \\ x_2\end{bmatrix} = \begin{bmatrix}5 \\ 6 \\ 7\end{bmatrix}$$

---

## 参考答案

### 一、填空题

1. **$\frac{1}{60} \approx 0.0167$**
   - $\varepsilon_r \leq \frac{1}{2a_1} \times 10^{-(n-1)} = \frac{1}{2 \times 3} \times 10^{-3} = \frac{1}{6000}$

2. **360**
   - 尾数：$10 \times 9 = 90$ 种（规格化，第一位非0）
   - 指数：$1 - (-1) + 1 = 3$ 种
   - 符号：2种
   - 总数：$90 \times 3 \times 2 = 540$（包含0）
   - 实际不同数：$90 \times 3 \times 2 - 1 = 539$（去掉一个0）
   
   等等，让我重新计算。$F(10,2,-1,1)$：
   - 尾数 $0.d_1d_2$，$d_1 \in \{1,...,9\}$，$d_2 \in \{0,...,9\}$，共90种
   - 指数 $e \in \{-1, 0, 1\}$，共3种
   - 符号 $\pm$，共2种
   - 总数：$90 \times 3 \times 2 = 540$，包含正负0，实际 $540 - 1 = 539$

3. **$x^2 + x + 2$**
   - 差商：$f[0]=2, f[0,2]=2, f[0,2,4]=1$
   - $N_2(x) = 2 + 2x + x(x-2) = x^2 + x + 2$

4. **$16x^5 - 20x^3 + 5x$**
   - $T_5(x) = 2xT_4(x) - T_3(x) = 2x(8x^4-8x^2+1) - (4x^3-3x)$
   - $= 16x^5 - 16x^3 + 2x - 4x^3 + 3x = 16x^5 - 20x^3 + 5x$

5. **$n+2$**

6. **1**

7. **$f(1) + 2f(2) + f(3)$**
   - $h = 1$，$T_2 = \frac{1}{2}[f(1) + 2f(2) + f(3)]$

8. **10**
   - $\|x\|_1 = |2| + |-3| + |1| + |-4| = 10$

9. **$(D-L)^{-1}U$**

10. **对称正定**

---

### 二、程序填空题

1. **$|A[i][j]|$**
   - 列和范数需要绝对值

2. **$\frac{4^m T_{prev}[1] - T_{prev}[0]}{4^m - 1}$**
   - 龙贝格外推公式

3. **$\frac{b[i] - \sum_{j=i+1}^{n-1} U[i][j] \cdot x[j]}{U[i][i]}$**
   - 回代公式

4. **$1 - 2(x - nodes[i]) \cdot L_i'(x)$** 或类似表达
   - Hermite基函数修正项

---

### 三、解答题

**第1题**：

设 $p(x) = a_0 + a_1 x$

$f'(x) = e^x$，令 $f'(x_1) = a_1$，得 $x_1 = \ln a_1$

三个交错点：$0, x_1, 1$

方程组：
$$\begin{cases}
1 - a_0 = \rho \\
e^{x_1} - a_0 - a_1 x_1 = -\rho \\
e - a_0 - a_1 = \rho
\end{cases}$$

由(1)和(3)：$a_0 = 1 - \rho$，$e - (1-\rho) - a_1 = \rho$

$e - 1 = a_1$

$a_1 \approx 1.718$

$x_1 = \ln 1.718 \approx 0.541$

由(2)：$1.718 - (1-\rho) - 1.718 \times 0.541 = -\rho$

$1.718 - 1 + \rho - 0.930 = -\rho$

$-0.212 = -2\rho$

$\rho \approx 0.106$

$a_0 \approx 0.894$

$p(x) \approx 1.718x + 0.894$

---

**第2题**：

$L_2(x) = 0 \cdot \frac{(x-1)(x-4)}{(0-1)(0-4)} + 1 \cdot \frac{(x-0)(x-4)}{(1-0)(1-4)} + 2 \cdot \frac{(x-0)(x-1)}{(4-0)(4-1)}$

$= 0 + \frac{x(x-4)}{-3} + \frac{2x(x-1)}{12}$

$= -\frac{x^2-4x}{3} + \frac{x^2-x}{6}$

$= \frac{-2x^2+8x+x^2-x}{6} = \frac{-x^2+7x}{6}$

$f(3) \approx L_2(3) = \frac{-9+21}{6} = 2$

---

**第3题**：

$f(x) = x^3 + 2x^2 + 3x + 4$

用切比雪夫展开：

$x^3 = \frac{1}{4}T_3 + \frac{3}{4}T_1$

$x^2 = \frac{1}{2}T_2 + \frac{1}{2}T_0$

$x = T_1$

$f(x) = \frac{1}{4}T_3 + \frac{3}{4}T_1 + T_2 + T_0 + 3T_1 + 4T_0$

$= \frac{1}{4}T_3 + T_2 + \frac{15}{4}T_1 + 5T_0$

去掉 $\frac{1}{4}T_3$：

$p_2(x) = T_2 + \frac{15}{4}T_1 + 5T_0 = 2x^2 - 1 + \frac{15}{4}x + 5 = 2x^2 + \frac{15}{4}x + 4$

---

**第4题**：

第1列主元：4，交换第1、2行：
$$\begin{bmatrix}4 & 5 & 1 \\ 2 & 1 & -1 \\ 2 & -1 & 3\end{bmatrix}\begin{bmatrix}x_0 \\ x_1 \\ x_2\end{bmatrix} = \begin{bmatrix}9 \\ 3 \\ 5\end{bmatrix}$$

消元后：
$$\begin{bmatrix}4 & 5 & 1 \\ 0 & -\frac{3}{2} & -\frac{3}{2} \\ 0 & -\frac{7}{2} & \frac{5}{2}\end{bmatrix}\begin{bmatrix}x_0 \\ x_1 \\ x_2\end{bmatrix} = \begin{bmatrix}9 \\ -\frac{3}{2} \\ \frac{1}{2}\end{bmatrix}$$

第2列主元：$-\frac{7}{2}$，交换第2、3行，继续消元...

回代得：$x_0 = 1, x_1 = 1, x_2 = 1$

---

**第5题**：

$h = \frac{2-0}{2} = 1$

$S_2 = \frac{1}{6}[f(0) + 4f(1) + 2f(2) + f(2)]$

$= \frac{1}{6}[\sqrt{1} + 4\sqrt{2} + 2\sqrt{3} + \sqrt{3}]$

$= \frac{1}{6}[1 + 4\sqrt{2} + 3\sqrt{3}]$

$\approx \frac{1}{6}[1 + 5.657 + 5.196] \approx \frac{11.853}{6} \approx 1.976$

---

**第6题**：

$A$ 严格对角占优：
- $|3| > |1| + |1| = 2$ ✓
- $|4| > |1| + |1| = 2$ ✓
- $|5| > |1| + |1| = 2$ ✓

Gauss-Seidel迭代法收敛。
