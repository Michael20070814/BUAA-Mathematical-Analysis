# Stokes 公式

## 核心思路

**线积分 → 旋度 → 有向曲面积分 → 二重积分**

将沿闭曲线 $L$ 的第二型曲线积分，转化为曲线所围曲面 $\Sigma$ 上的曲面积分。

## Stokes 公式

$$
\oint_L P\,dx + Q\,dy + R\,dz = \iint_\Sigma \begin{vmatrix} \cos\alpha & \cos\beta & \cos\gamma \\ \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\ P & Q & R \end{vmatrix} dS
$$

等价写法（展开后）：

$$
\oint_L P\,dx + Q\,dy + R\,dz = \iint_\Sigma \left(\frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}\right)dydz + \left(\frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}\right)dzdx + \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right)dxdy
$$

## 解题步骤

### 第一步：求旋度

对照线积分 $P\,dx + Q\,dy + R\,dz$，读出 $P, Q, R$，用行列式计算旋度 $\nabla \times \vec{F}$：

$$
\nabla \times \vec{F} = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\ P & Q & R \end{vmatrix}
$$

展开得三个分量：

$$
\nabla \times \vec{F} = \left(\frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}\right)\vec{i} + \left(\frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}\right)\vec{j} + \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right)\vec{k}
$$

> 记忆口诀：每个分量都是"后对前求偏导 − 前对后求偏导"，按 $x \to y \to z$ 轮换。

### 第二步：确定法向量方向

**右手定则**：右手四指沿曲线 $L$ 的方向弯曲，大拇指所指方向即为曲面 $\Sigma$ 的法向量正方向。

设曲面方程为 $z = z(x, y)$，求出 $z_x, z_y$，则**有向面积元素**为：

- 法向量朝 $z$ 轴**正方向**（拇指朝上）：$\vec{n}\,dS = (-z_x,\; -z_y,\; 1)\,dxdy$
- 法向量朝 $z$ 轴**负方向**（拇指朝下）：$\vec{n}\,dS = (z_x,\; z_y,\; -1)\,dxdy$

### 第三步：化为二重积分

将旋度与有向面积元素做点乘，直接得到二重积分：

$$
\iint_\Sigma (\nabla \times \vec{F}) \cdot \vec{n}\,dS = \iint_{D_{xy}} \left[\left(\frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}\right)(-z_x) + \left(\frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}\right)(-z_y) + \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right)\right] dxdy
$$

（以法向量朝上为例）

### 第四步：计算二重积分

- 将曲面方程 $z = z(x,y)$ 代入被积函数，消去 $z$
- 确定曲面在 $xOy$ 面上的投影区域 $D_{xy}$
- 选择合适的方法计算：直角坐标、极坐标等

## 例题

计算 $\oint_{\Gamma} (2e^x + y^2 - z^2)\,dx + (y^2 + z^2 - x^2)\,dy + (x^2 - y^2 + 4\ln z^2)\,dz$，其中 $\Gamma$ 是平面 $x + y + z = \dfrac{3}{2}$ 截立方体 $0 \leq x \leq 1,\; 0 \leq y \leq 1,\; 0 \leq z \leq 1$ 所得的截痕，从 $Ox$ 轴正向看去取逆时针方向。

**第一步：求旋度**

读出 $P = 2e^x + y^2 - z^2$，$Q = y^2 + z^2 - x^2$，$R = x^2 - y^2 + 4\ln z^2$，计算各分量：

$$
\frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z} = -2y - 2z
$$

$$
\frac{\partial P}{\partial z} - \frac{\partial R}{\partial x} = -2z - 2x
$$

$$
\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} = -2x - 2y
$$

**第二步：确定法向量方向**

从 $Ox$ 轴正向看去逆时针 → 右手定则拇指指向 $x$ 轴正方向 → 法向量的 $x$ 分量为正。

取 $z = \dfrac{3}{2} - x - y$，则 $z_x = -1$，$z_y = -1$，向上的有向面积元素为：

$$
\vec{n}\,dS = (-z_x,\; -z_y,\; 1)\,dxdy = (1,\; 1,\; 1)\,dxdy
$$

其 $x$ 分量为正，与右手定则一致 ✓

**第三步：化为二重积分**

旋度 $\cdot$ 有向面积元素：

$$
\iint_{D_{xy}} [(-2y-2z) \cdot 1 + (-2z-2x) \cdot 1 + (-2x-2y) \cdot 1]\,dxdy
$$

$$
= \iint_{D_{xy}} (-4x - 4y - 4z)\,dxdy = \iint_{D_{xy}} -4(x+y+z)\,dxdy
$$

曲面上 $x + y + z = \dfrac{3}{2}$，代入：

$$
= \iint_{D_{xy}} -4 \cdot \frac{3}{2}\,dxdy = -6 \iint_{D_{xy}} dxdy
$$

**第四步：计算二重积分**

投影区域 $D_{xy}$：在单位正方形 $0 \leq x \leq 1,\; 0 \leq y \leq 1$ 内，还需满足 $0 \leq z \leq 1$，即：

$$
0 \leq \frac{3}{2} - x - y \leq 1 \implies \frac{1}{2} \leq x + y \leq \frac{3}{2}
$$

即单位正方形减去两个角上的小三角形（$x+y < \frac{1}{2}$ 和 $x+y > \frac{3}{2}$），每个三角形面积 $= \dfrac{1}{2} \times \dfrac{1}{2} \times \dfrac{1}{2} = \dfrac{1}{8}$，故：

$$
\iint_{D_{xy}} dxdy = 1 - \frac{1}{8} - \frac{1}{8} = \frac{3}{4}
$$

最终结果：

$$
\oint_{\Gamma} = -6 \times \frac{3}{4} = -\frac{9}{2}
$$

注意：这里的面积一定是投影到`XOY`平面上的面积，若只有倾斜的面积

可以利用倾斜面积的法向量与z轴正方向夹角的余弦值来进行求解

$$
\text{Area}(D_{xy}) = S_{\Sigma} \cdot |\cos\gamma| = \pi R^2 \cdot \frac{1}{\sqrt{3}} = \frac{\pi R^2}{\sqrt{3}}
$$

## 易错点

1. **方向判断最关键**：右手定则判错 → 正负号全反 → 整题报废
2. **旋度行列式展开**：注意 $\vec{j}$ 分量的偏导顺序是 $\frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}$，不要搞反
3. **代入消元**：化成二重积分后，被积函数里不能再有 $z$，必须用 $z = z(x,y)$ 代掉
4. **投影区域**：要分析曲面在 $xOy$ 平面上的投影，而不是曲面本身的范围
5. **不涉及 $dS$ 转换**：Stokes 公式的结果是第二型曲面积分，有向面积元素 $\vec{n}\,dS = (-z_x, -z_y, 1)\,dxdy$ 直接将其化为二重积分，无需额外的 $dS = \sqrt{1+z_x^2+z_y^2}\,dxdy$ 转换













