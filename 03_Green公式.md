# Green 公式使用指南

## 核心公式

$$
\oint_L P\,dx + Q\,dy = \iint_D \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) dxdy
$$

**使用条件：** $P, Q$ 在闭区域 $D$ 上有连续一阶偏导数，$L$ 为 $D$ 的正向边界（逆时针）。

---

## 解题思路

### 第一步：判断能否直接用 Green 公式

检查 $P, Q$ 在 $D$ 内是否处处有连续偏导。

**典型问题：** 被积函数分母含 $x^2 + y^2$（如 $\dfrac{-y}{x^2+y^2}$, $\dfrac{x}{x^2+y^2}$），在原点 $(0,0)$ 无定义 → **不能直接用**。

### 第二步：挖洞法（补小曲线）

当原点在 $D$ 内部时：

1. 以原点为中心作一个足够小的圆 $l$：$x^2 + y^2 = \varepsilon^2$（取**顺时针**方向，即负向）
2. 设 $D_1$ 为大曲线 $L$ 与小圆 $l$ 围成的区域（已挖去原点），此时 $P, Q$ 在 $D_1$ 上满足条件
3. 对 $D_1$ 用 Green 公式：

$$
\oint_L P\,dx + Q\,dy + \oint_{l^-} P\,dx + Q\,dy = \iint_{D_1} \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) dxdy
$$

### 第三步：利用恒等式简化

通常会发现：

$$
\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} = 0 \quad \text{（在 } D_1 \text{ 上）}
$$

又或者是因为对称性从而等于0。

于是右边二重积分 $= 0$，得到：
$$
\oint_L P\,dx + Q\,dy = -\oint_{l^-} P\,dx + Q\,dy = \oint_{l^+} P\,dx + Q\,dy
$$

> **即：大曲线上的线积分 = 小圆上的线积分（同向）**

### 第四步：对小圆做代换，消除分母奇点

小圆 $l$：$x = \varepsilon\cos\theta,\; y = \varepsilon\sin\theta$

代入被积函数后，分母 $x^2 + y^2 = \varepsilon^2$ 变为常数，不再有为零的问题。

### 第五步：再用 Green 公式，转为小圆面积

代换后的被积函数在小圆围成的区域内处处连续，满足 Green 公式使用条件，此时可直接用 Green 公式将线积分转为二重积分，结果往往就是小圆的面积 $\pi\varepsilon^2$（或其倍数），这里一定要看清楚图形的形状了，如果是椭圆来做，那就给我**去死吧**

---

## 例题

> 计算曲线积分 $I = \int_L \frac{x}{\sqrt{x^2 + y^2}} \mathrm{d}x - \frac{y}{\sqrt{x^2 + y^2}} \mathrm{d}y$，其中 $L: (x-1)^2 + y^2 = 4$，方向为逆时针。

很容易判断这里有分母奇点，所以补充$L_1$: $x^2 + y^2 = a^2$

直接使用挖洞法，得出$L$的线积分与$L_1$相同

那么$L_1$的线积分就化成：

$$
\begin{aligned}
I &= \int_{L_1} \frac{x}{\sqrt{x^2 + y^2}} \mathrm{d}x - \frac{y}{\sqrt{x^2 + y^2}} \mathrm{d}y = \frac{1}{a} \int_{L_1} x \mathrm{d}x - y \mathrm{d}y \\
&= \frac{1}{a} \iint_{x^2 + y^2 \leq a^2} 0 \mathrm{d}x \mathrm{d}y = 0
\end{aligned} 
$$

---

## 易错点 / 注意事项

- **方向问题：** 大曲线 $L$ 逆时针（正向），挖掉的小圆 $l$ 作为内边界取**顺时针**（负向），翻转方向后才与 $L$ 的积分相等
- **先验证再挖洞：** 只有当奇点在 $D$ 内部才需要挖洞；若奇点在 $D$ 外部，直接用 Green 公式
- **验证 $\dfrac{\partial Q}{\partial x} = \dfrac{\partial P}{\partial y}$：** 这一步是关键，等式成立才能让二重积分为零
- 挖的不一定是圆，也可以是椭圆，视被积函数形式而定
