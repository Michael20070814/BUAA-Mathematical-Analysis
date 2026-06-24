# Gauss 公式

## 核心公式

$$\oiint_{\Sigma} P\,dy\,dz + Q\,dz\,dx + R\,dx\,dy = \iiint_{\Omega} \left( \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} + \frac{\partial R}{\partial z} \right) dV$$

其中 $\Sigma$ 为闭曲面（**取外侧**），$\Omega$ 为其围成的空间区域。

## 核心思路

**曲面积分 → 逐个求偏导 → 体积分 → 选坐标换元**

## 解题步骤

1. **确认方向**：$\Sigma$ 必须取外侧；若题目给的是内侧，结果加负号
2. **求偏导**：分别计算 $\dfrac{\partial P}{\partial x}$、$\dfrac{\partial Q}{\partial y}$、$\dfrac{\partial R}{\partial z}$，代入右端
3. **化为体积分**：$\iiint_{\Omega}\left(\dfrac{\partial P}{\partial x} + \dfrac{\partial Q}{\partial y} + \dfrac{\partial R}{\partial z}\right) dV$
4. **判断坐标系并换元**：
   - 球形区域 → **球坐标**：$x = r\sin\varphi\cos\theta,\; y = r\sin\varphi\sin\theta,\; z = r\cos\varphi$
     $$dV = r^2 \sin\varphi \, dr\, d\varphi\, d\theta$$
   - 柱形区域 → **柱坐标**：$x = \rho\cos\theta,\; y = \rho\sin\theta,\; z = z$
     $$dV = \rho \, d\rho\, d\theta\, dz$$
5. **积分计算**：确定各变量的积分上下限，完成计算

## 例题1

设 $S$ 为上半球面 $z=\sqrt{a^2-x^2-y^2}$ 的**上侧**，计算

$$
I = \iint_S x(x-2y+x^2)\,dy\,dz + y(y-2z+y^2)\,dz\,dx + z(z-2x+z^2)\,dx\,dy
$$

---

**【Step 1 — 补面封闭】** $S$ 是上半球面，**不封闭**，Gauss 公式用不了。

👉 补底面 $S_1$：圆盘 $x^2+y^2 \leq a^2,\; z=0$，取**下侧**（法向量朝 $-z$，使整体朝外）

$$
\underbrace{\iint_{S} + \iint_{S_1}}_{\text{闭曲面}} = \iiint_{\Omega} \left(\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z}\right) dV
$$

因此 $\displaystyle I = \iiint_{\Omega}(\cdots)\,dV - \iint_{S_1}$

**【Step 2 — 求偏导】**

$$
P = x^2 - 2xy + x^3 \;\Rightarrow\; \frac{\partial P}{\partial x} = 2x - 2y + 3x^2
$$

$$
Q = y^2 - 2yz + y^3 \;\Rightarrow\; \frac{\partial Q}{\partial y} = 2y - 2z + 3y^2
$$

$$
R = z^2 - 2xz + z^3 \;\Rightarrow\; \frac{\partial R}{\partial z} = 2z - 2x + 3z^2
$$

三项相加，交叉项全部抵消：

$$
\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z} = 3(x^2+y^2+z^2)
$$

**【Step 3 — 算补面 $S_1$ 的贡献】**

$S_1$ 上 $z=0$，平面平行于 $xOy$，所以 $dy\,dz=0$，$dz\,dx=0$。

又 $R\big|_{z=0} = 0\cdot(0-2x+0) = 0$，故

$$
\iint_{S_1} = 0
$$

> 补面贡献为零，因此 $I$ 直接等于体积分，白补了但**必须验证**，不能跳过。

**【Step 4 — 球坐标换元算体积分】**

积分区域 $\Omega$ 为上半球体，使用球坐标：$r\in[0,a],\;\varphi\in[0,\frac{\pi}{2}],\;\theta\in[0,2\pi]$

$$
I = \iiint_{\Omega} 3(x^2+y^2+z^2)\,dV = 3\iiint_{\Omega} r^2 \cdot \underbrace{r^2\sin\varphi}_{\text{Jacobi}} \,dr\,d\varphi\,d\theta
$$

$$
= 3\int_0^{2\pi}d\theta \int_0^{\pi/2}\sin\varphi\,d\varphi \int_0^a r^4\,dr
$$

$$
= 3 \cdot 2\pi \cdot \Big[-\cos\varphi\Big]_0^{\pi/2} \cdot \frac{a^5}{5} = 3 \cdot 2\pi \cdot 1 \cdot \frac{a^5}{5}
$$
$$
\boxed{I = \dfrac{6\pi a^5}{5}}
$$

## 例题2

设 $S$ 为长方体 $V = {(x,y,z) \mid |x| \leqslant 1; |y| \leqslant 3; |z| \leqslant 3}$ 的表面外侧，计算

$$
I = \iint_{S} \frac{xdydz + (y-2)dzdx + (z+2)dxdy}{r^3}
$$

其中 $r = \sqrt{x^2 + (y-2)^2 + (z+2)^2}$。

------

**【Step 1 — 检查奇点】** 令 $r=0$ 得奇点 $(0, 2, -2)$。验证：$|0|\leq1$，$|2|\leq3$，$|-2|\leq3$，**奇点在区域内部**，Gauss 公式不能直接用。

**【Step 2 — 挖球】** 以 $(0,2,-2)$ 为球心，取充分小的 $\varepsilon > 0$，作小球 $B_\varepsilon$，记其球面为 $S_\varepsilon$（取**外侧**）。

在 $\Omega \setminus B_\varepsilon$ 上验证散度为零：

$$
P = \frac{x}{r^3},\quad Q = \frac{y-2}{r^3},\quad R = \frac{z+2}{r^3}
$$

$$
\frac{\partial P}{\partial x} = \frac{r^2 - 3x^2}{r^5},\quad \frac{\partial Q}{\partial y} = \frac{r^2 - 3(y-2)^2}{r^5},\quad \frac{\partial R}{\partial z} = \frac{r^2 - 3(z+2)^2}{r^5}
$$

$$
\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z} = \frac{3r^2 - 3[x^2+(y-2)^2+(z+2)^2]}{r^5} = \frac{3r^2 - 3r^2}{r^5} = 0
$$

> 这是经典的 $\vec{r}/r^3$ 型场，散度恒为零（奇点除外）。

**【Step 3 — Gauss 公式转移到小球面】** 对 $\Omega \setminus B_\varepsilon$ 用 Gauss 公式：

$$
\iint_{S(\text{外侧})} + \iint_{S_\varepsilon(\text{内侧})} = \iiint_{\Omega \setminus B_\varepsilon} 0 , dV = 0 
$$

$$
\Rightarrow\quad I = \iint_{S} = -\iint_{S_\varepsilon(\text{内侧})} = \iint_{S_\varepsilon(\text{外侧})}
$$

> 注意 $S_\varepsilon$ 作为 $\Omega\setminus B_\varepsilon$ 的边界取内侧（朝向球心），翻转后变外侧加负号。

**【Step 4 — 在小球面上直接计算】** 在 $S_\varepsilon$ 上，$r \equiv \varepsilon$，外法向量为 $\vec{n} = \dfrac{1}{\varepsilon}(x, y-2, z+2)$，于是

$$
\vec{F} \cdot \vec{n} = \frac{x^2 + (y-2)^2 + (z+2)^2}{\varepsilon^3 \cdot \varepsilon} = \frac{\varepsilon^2}{\varepsilon^4} = \frac{1}{\varepsilon^2} 
$$

$$
I = \iint_{S_\varepsilon} \frac{1}{\varepsilon^2} , dA = \frac{1}{\varepsilon^2} \cdot 4\pi\varepsilon^2 = 4\pi 
$$

$$
\boxed{I = 4\pi} 
$$

## 例题3

设 $\Sigma$ 为 $z = \sqrt{4 - x^2 - y^2}$ 的**上侧**，计算

$$ I = \iint_{\Sigma} xydydz + xdzdx + x^2dxdy $$

------

**【Step 1 — 补面封闭】** $\Sigma$ 是上半球面（半径 $a=2$），不封闭。

👉 补底面 $S_1$：圆盘 $x^2+y^2 \leq 4,; z=0$，取**下侧**（法向量朝 $-z$），使整体构成封闭外侧。
$$
\iint_{\Sigma(\text{上侧})} + \iint_{S_1(\text{下侧})} = \iiint_{\Omega} \left(\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z}\right) dV
$$

**【Step 2 — 求偏导】**

$$
P = xy ;\Rightarrow; \frac{\partial P}{\partial x} = y, \qquad Q = x ;\Rightarrow; \frac{\partial Q}{\partial y} = 0, \qquad R = x^2 ;\Rightarrow; \frac{\partial R}{\partial z} = 0 
$$

$$
\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z} = y 
$$

**【Step 3 — 体积分】** 区域 $\Omega$ 为上半球体，球坐标下 $y = r\sin\varphi\sin\theta$：

$$
\iiint_{\Omega} y,dV = \int_0^{2\pi}\sin\theta,d\theta \int_0^{\pi/2}\sin^2\varphi,d\varphi \int_0^2 r^3,dr 
$$

$$
\int_0^{2\pi}\sin\theta,d\theta = 0 
$$

第一个因子直接为零，所以 $\iiint_{\Omega} y,dV = 0$。

**【Step 4 — 算补面 $S_1$ 的贡献（关键！）】**

$S_1$ 上 $z=0$，平面平行于 $xOy$，所以 $dy,dz = 0$，$dz,dx = 0$，只剩 $R,dx,dy = x^2,dx,dy$。

> ⚠️ $S_1$ 取的是**下侧**（法向量朝 $-z$），所以 $dx,dy$ 要加**负号**：

$$
\iint_{S_1(\text{下侧})} x^2dxdy = -\iint_D x^2dA
$$

用极坐标计算 $D: x^2+y^2 \leq 4$：

$$
\iint_D x^2,dA = \int_0^{2\pi}\cos^2\theta,d\theta \int_0^2 r^3,dr = \pi \cdot 4 = 4\pi 
$$

因此 $\displaystyle\iint_{S_1(\text{下侧})} = -4\pi$

> [!NOTE]
>
> 能不换元就不要换元！换了一定要看雅可比行列式有没有加入！
>
> 如果又忘记加入雅可比行列式那么你也**去死吧**

**【Step 5 — 回代求 $I$】**
$$
I + (-4\pi) = 0 \quad\Rightarrow\quad I = 4\pi 
$$

$$
\boxed{I = 4\pi}
$$

## 易错点

- ⚠️ **Jacobi 行列式不能忘**：球坐标多乘 $r^2\sin\varphi$，柱坐标多乘 $\rho$
- ⚠️ 曲面必须**封闭**；若不封闭，需补面构成闭曲面，算完再减去补面的贡献，补面需要考虑向上or向下，向下需要加入负号
- ⚠️ 被积函数在 $\Omega$ 内必须**无奇点**（如原点处 $1/r$ 型），否则需挖球处理
- ⚠️ 球坐标中 $\varphi$ 是与 $z$ 轴的夹角（$0 \to \pi$），$\theta$ 是投影的转角（$0 \to 2\pi$），别搞反
