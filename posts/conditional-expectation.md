---
title: "Conditional Expectation"
date: "2026-12-03"
tag: "Mathematics"
compact: true
math: true
summary: "Chapter Twenty-Three Notes of MA-UY 3514 Honors Theory of Probability"
---

## 23 条件期望

设 $X,Y$ 是随机变量，$Y$ 为实值，$X$ 只取至多可数个值。我们常常已经知道 $X$ 的值，希望在这个信息下计算 $Y$ 的期望。例如，已知 $\{X=j\}$ 发生后，$Y$ 的期望可能改变。此时令 $Q(A)=P(A\mid X=j)$，在条件概率测度 $Q$ 下计算 $E_Q\{Y\}$ 就能反映所获得的信息。这里 $E_R$ 表示关于概率测度 $R$ 的期望。

### 定义 23.1（给定事件的条件期望）

设 $X$ 取值于 $\{x_1,x_2,\ldots\}$。当 $P(X=x_j)>0$ 时，定义 $Q(A)=P(A\mid X=x_j)$。若 $E_Q\{|Y|\}<\infty$，则给定 $\{X=x_j\}$ 时 $Y$ 的**条件期望**定义为

$$
E\{Y\mid X=x_j\}=E_Q\{Y\}.
$$

### 定理 23.1（可数取值情形的计算）

在上述设定下，若 $Y$ 也只取至多可数个值 $\{y_1,y_2,\ldots\}$，且 $P(X=x_j)>0$，则

$$
\begin{gathered}
E\{Y\mid X=x_j\}\\
=\sum_{k=1}^\infty y_kP(Y=y_k\mid X=x_j),
\end{gathered}
$$

其中要求右端级数绝对收敛。

**证明。** 由可数取值随机变量的期望定义，

$$
\begin{gathered}
E\{Y\mid X=x_j\}=E_Q\{Y\}\\
=\sum_{k=1}^\infty y_kQ(Y=y_k)\\
=\sum_{k=1}^\infty y_kP(Y=y_k\mid X=x_j).
\end{gathered}
$$

$\square$

接下来仍设 $X$ 至多可数取值，定义给定整个随机变量 $X$ 时实值随机变量 $Y$ 的条件期望。记 $p_x=P(X=x)$，令

$$
\begin{gathered}
f(x)=\\
\begin{cases}
E\{Y\mid X=x\},&p_x>0,\\
0,&p_x=0.
\end{cases}
\end{gathered}
\tag{23.1}
$$

零概率取值处也可指定其他实数。

### 定义 23.2（给定可数取值随机变量的条件期望）

定义 $E\{Y\mid X\}=f(X)$，其中 $f$ 由（23.1）给出。这里要求对每个满足 $P(X=x_j)>0$ 的 $j$，$Y$ 关于条件概率测度 $Q_j(A)=P(A\mid X=x_j)$ 都可积。

**注 23.1。** 对 $P(X=x)=0$ 的取值，条件期望可以任意指定。因此 $E\{Y\mid X\}$ 只在几乎必然的意义下唯一确定，这也是一般条件期望的基本特征。

### 例（泊松次数与成功次数）

设 $X$ 服从参数为 $\lambda>0$ 的泊松分布。给定 $X=n$ 后，进行 $n$ 次相互独立的试验，每次成功概率为 $p$，记成功总次数为 $S$。求 $E\{S\mid X\}$ 和 $E\{X\mid S\}$。

给定 $X=n$，$S$ 服从二项分布 $B(p,n)$，所以 $E\{S\mid X=n\}=np$，从而 $E\{S\mid X\}=pX$。

为计算 $E\{X\mid S\}$，先求给定 $S=k$ 时 $X$ 的分布。对 $0<p<1$，令

$$
a_{n,k}=\binom nk p^k(1-p)^{n-k}\frac{\lambda^n}{n!}e^{-\lambda},
\qquad n\ge k.
$$

由 Bayes 公式，

$$
\begin{gathered}
P(X=n\mid S=k)\\
=\frac{P(S=k\mid X=n)P(X=n)}{P(S=k)}\\
=\frac{a_{n,k}}{\sum_{m=k}^\infty a_{m,k}}\\
=\frac{((1-p)\lambda)^{n-k}}{(n-k)!}e^{-(1-p)\lambda}.
\end{gathered}
$$

因此，给定 $S=k$ 时，$X-k$ 服从参数为 $(1-p)\lambda$ 的泊松分布。于是

$$
\begin{aligned}
E\{X\mid S=k\}
&=\sum_{n=k}^\infty n\,
  \frac{((1-p)\lambda)^{n-k}}{(n-k)!}e^{-(1-p)\lambda}\\
&=k+(1-p)\lambda,
\end{aligned}
$$

所以 $E\{X\mid S\}=S+(1-p)\lambda$。当 $p=0$ 或 $p=1$ 时，这个公式也可直接验证。最后，可以直接计算或由下面定理 23.3 的全期望性质得到

$$
E\{S\}=E\{E\{S\mid X\}\}=pE\{X\}=p\lambda.
$$

### 定义 23.3（随机变量生成的 $\sigma$-代数）

若 $X$ 取连续值，事件 $\{X=x\}$ 往往概率为零，前面的条件概率定义就需要推广。可数情形提示我们，条件期望应当写成某个函数 $f(X)$。先回顾第 10 章中的定义。

设 $X:(\Omega,\mathcal A)\to(\mathbb R^n,\mathcal B^n)$ 可测，其中 $\mathcal B^n$ 为 Borel $\sigma$-代数。$X$ **生成的 $\sigma$-代数**为

$$
\sigma(X)=X^{-1}(\mathcal B^n)
=\{X^{-1}(B):B\in\mathcal B^n\}.
$$

它确实是 $\sigma$-代数，见定理 8.1 的证明。

### 定理 23.2（可测函数表示）

设 $X$ 取值于 $\mathbb R^n$，$Y$ 为实值随机变量。$Y$ 关于 $\sigma(X)$ 可测，当且仅当存在 $\mathbb R^n$ 上的 Borel 可测函数 $f$，使 $Y=f(X)$。

**证明。** 若存在这样的 $f$，对任意 Borel 集 $B\subseteq\mathbb R$，有 $Y^{-1}(B)=X^{-1}(f^{-1}(B))$。由于 $f^{-1}(B)\in\mathcal B^n$，所以 $Y^{-1}(B)\in\sigma(X)$（也可参见定理 8.2）。

反过来，设 $Y$ 关于 $\sigma(X)$ 可测。先设 $Y$ 是简单随机变量，写成 $Y=\sum_{i=1}^k a_i1_{A_i}$，其中各 $a_i$ 不同，$A_i=\{Y=a_i\}$ 两两不交。每个 $A_i\in\sigma(X)$，所以存在 $B_i\in\mathcal B^n$，使 $A_i=X^{-1}(B_i)$。令 $f(x)=\sum_{i=1}^k a_i1_{B_i}(x)$，就有 $Y=f(X)$，且 $f$ 为 Borel 可测函数。

若 $Y\ge0$，可取非负简单随机变量 $Y_m\uparrow Y$（见第 9 章）。由刚才的结论，$Y_m=f_m(X)$。令 $f=\limsup_m f_m$，则 $f(X)=\lim_mY_m=Y$。$f$ 可测，并且在 $X(\Omega)$ 上有限，可把它在无穷取值处改为零，从而取得实值 Borel 函数。一般的 $Y$ 写成 $Y^+-Y^-$，分别应用非负情形即可。$\square$

### 定义 23.4（$L^2$ 中给定 $X$ 的条件期望）

以下固定概率空间 $(\Omega,\mathcal A,P)$。$\mathcal L^2(\Omega,\mathcal A,P)$ 是满足 $E\{Y^2\}<\infty$ 的随机变量组成的空间。将几乎必然相等的随机变量视为同一个元素，就得到 $L^2(\Omega,\mathcal A,P)$。内积定义为 $\langle Y,Z\rangle=E\{YZ\}$。

由第 22 章，$L^2(\Omega,\mathcal A,P)$ 是 Hilbert 空间。由于 $\sigma(X)\subseteq\mathcal A$，$L^2(\Omega,\sigma(X),P)$ 是它的闭线性子空间，并使用相同的内积。

设 $Y\in L^2(\Omega,\mathcal A,P)$。给定 $X$ 的条件期望是 $L^2(\Omega,\sigma(X),P)$ 中唯一的元素 $\hat Y$，使对所有 $Z\in L^2(\Omega,\sigma(X),P)$ 都满足

$$
E\{\hat YZ\}=E\{YZ\}.
\tag{23.2}
$$

记这个元素为 $E\{Y\mid X\}$。它就是 $Y$ 在上述闭子空间上的正交投影。由推论 22.1（或习题 23.4），投影存在且唯一。

根据定理 23.2，存在 Borel 函数 $f$，使 $E\{Y\mid X\}=f(X)$。因此（23.2）等价于

$$
E\{f(X)g(X)\}=E\{Yg(X)\},
\tag{23.3}
$$

对每个满足 $g(X)\in L^2$ 的 Borel 函数 $g$ 成立。

### 定义 23.5（给定子 $\sigma$-代数的条件期望）

用一般的子 $\sigma$-代数 $\mathcal G\subseteq\mathcal A$ 替换 $\sigma(X)$。此时 $L^2(\Omega,\mathcal G,P)$ 仍是 $L^2(\Omega,\mathcal A,P)$ 的闭子空间。对 $Y\in L^2$，定义 $E\{Y\mid\mathcal G\}$ 为该子空间中唯一的元素，使对所有 $Z\in L^2(\Omega,\mathcal G,P)$ 都有

$$
E\{YZ\}=E\{E\{Y\mid\mathcal G\}Z\}.
\tag{23.4}
$$

**约定。** 条件期望是一个几乎必然相等的等价类。因此，下文有关条件期望的等式、不等式和唯一性，都理解为几乎必然成立。具体选取的随机变量称为它的一个版本。

### 定理 23.3（$L^2$ 条件期望的基本性质）

设 $Y\in L^2$，$\mathcal G\subseteq\mathcal A$，则

- （a）若 $Y\ge0$，则 $E\{Y\mid\mathcal G\}\ge0$。
- （b）若 $\mathcal G=\sigma(X)$，则存在 Borel 函数 $f$，使 $E\{Y\mid\mathcal G\}=f(X)$。
- （c）$E\{E\{Y\mid\mathcal G\}\}=E\{Y\}$。
- （d）映射 $Y\mapsto E\{Y\mid\mathcal G\}$ 是线性的。

**证明。** （b）由定理 23.2 得到。在（23.4）中取 $Z=1$，就得到（c）。对（d），设 $U,V\in L^2$、$\alpha\in\mathbb R$，记 $U_{\mathcal G}=E\{U\mid\mathcal G\}$、$V_{\mathcal G}=E\{V\mid\mathcal G\}$。则对任意 $Z\in L^2(\mathcal G)$，

$$
\begin{aligned}
E\{(U+\alpha V)Z\}
&=E\{UZ\}+\alpha E\{VZ\}\\
&=E\{U_{\mathcal G}Z\}+\alpha E\{V_{\mathcal G}Z\}\\
&=E\{(U_{\mathcal G}+\alpha V_{\mathcal G})Z\}.
\end{aligned}
$$

由唯一性得线性性，也可用推论 22.2 中正交投影的线性性。

最后证（a）。设 $Y\ge0$，在（23.4）中取 $Z=1_{\{E\{Y\mid\mathcal G\}<0\}}$。左端非负。若 $P(E\{Y\mid\mathcal G\}<0)>0$，右端 $E\{E\{Y\mid\mathcal G\}Z\}$ 就严格为负，矛盾。因此 $E\{Y\mid\mathcal G\}\ge0$ 几乎必然成立。$\square$

**注 23.2。** 条件期望的核心是（23.4）中的积分恒等式。Hilbert 空间投影在这里提供了存在性。为把定义推广到 $L^1$，接下来用非负截断来构造条件期望。

### 引理 23.1（非负随机变量的条件期望）

记 $L^+(\Omega,\mathcal A,P)$ 为非负随机变量按几乎必然相等取商得到的空间，允许取值 $+\infty$，并约定非负乘积中的 $0\cdot\infty=0$。若 $Y\in L^+$，则存在唯一的 $E\{Y\mid\mathcal G\}\in L^+(\Omega,\mathcal G,P)$，使对所有 $X\in L^+(\Omega,\mathcal G,P)$ 都有

$$
E\{YX\}=E\{E\{Y\mid\mathcal G\}X\}.
\tag{23.5}
$$

当 $Y\in L^2$ 时，这与定义 23.5 一致。此外，若 $0\le Y\le Y'$，则

$$
E\{Y\mid\mathcal G\}\le E\{Y'\mid\mathcal G\}.
\tag{23.6}
$$

**证明。** 先设 $Y\ge0$ 且 $Y\in L^2$，按定义 23.5 取条件期望。对任意非负 $\mathcal G$-可测 $X$，令 $X_n=X\wedge n$，则 $X_n\in L^2$。两次使用单调收敛定理及（23.4），得到

$$
\begin{aligned}
E\{YX\}
&=\lim_{n\to\infty}E\{YX_n\}\\
&=\lim_{n\to\infty}E\{E\{Y\mid\mathcal G\}X_n\}\\
&=E\{E\{Y\mid\mathcal G\}X\}.
\end{aligned}
\tag{23.7}
$$

所以（23.5）对所有非负测试随机变量 $X$ 成立。

对于一般的 $Y\in L^+$，令 $Y_m=Y\wedge m$。这些截断有界，属于 $L^2$。由正性和线性性，$E\{Y_m\mid\mathcal G\}$ 随 $m$ 单调不减，可选取版本使这个单调性同时成立。定义

$$
E\{Y\mid\mathcal G\}
=\lim_{m\to\infty}E\{Y_m\mid\mathcal G\}.
\tag{23.8}
$$

对任意非负 $\mathcal G$-可测的 $X$，反复应用单调收敛定理，

$$
\begin{aligned}
E\{YX\}
&=\lim_m E\{Y_mX\}\\
&=\lim_m E\{E\{Y_m\mid\mathcal G\}X\}\\
&=E\{E\{Y\mid\mathcal G\}X\}.
\end{aligned}
$$

如果 $Y\le Y'$，则 $Y\wedge m\le Y'\wedge m$。由 $L^2$ 情形的单调性，再令 $m\to\infty$，得到（23.6）。

最后证唯一性。设 $U,V$ 是两个满足（23.5）的非负版本。令 $A_n=\{U<V,\ U\le n\}\in\mathcal G$。在 $A_n$ 上 $U$ 有界，由（23.5），$E\{U1_{A_n}\}=E\{Y1_{A_n}\}=E\{V1_{A_n}\}$。若 $P(A_n)>0$，由于 $V>U$，右端严格大于左端，矛盾。因此所有 $P(A_n)=0$。又有 $\{U<V\}=\bigcup_n A_n$，故 $P(U<V)=0$。交换 $U,V$，同样得到 $P(V<U)=0$。$\square$



### 定理 23.4（$L^1$ 条件期望）

设 $Y\in L^1(\Omega,\mathcal A,P)$，$\mathcal G\subseteq\mathcal A$。存在唯一的 $E\{Y\mid\mathcal G\}\in L^1(\Omega,\mathcal G,P)$，使对所有有界的 $\mathcal G$-可测随机变量 $X$ 都有

$$
E\{YX\}=E\{E\{Y\mid\mathcal G\}X\}.
\tag{23.9}
$$

当 $Y\in L^2$ 时，它与定义 23.5 一致。当 $Y\ge0$ 时，它与引理 23.1 一致。并且

- （a）若 $Y\ge0$，则 $E\{Y\mid\mathcal G\}\ge0$。
- （b）映射 $Y\mapsto E\{Y\mid\mathcal G\}$ 是线性的。

**证明。** 写成 $Y=Y^+-Y^-$，其中 $Y^+=\max(Y,0)$、$Y^-=-\min(Y,0)$。二者都属于 $L^1(\Omega,\mathcal A,P)$。令

$$
E\{Y\mid\mathcal G\}
=E\{Y^+\mid\mathcal G\}-E\{Y^-\mid\mathcal G\}.
$$

由（23.5）取 $X=1$，有 $E\{E\{Y^\pm\mid\mathcal G\}\}=E\{Y^\pm\}<\infty$，所以这两个条件期望都可积，几乎必然有限，上面的差有意义。对有界非负测试变量分别应用引理 23.1，再将一般有界测试变量分解成正负部，就得到（23.9）。

为证唯一性，设 $U,V$ 是两个可积版本。取 $A=\{U<V\}\in\mathcal G$，由（23.9），$E\{U1_A\}=E\{Y1_A\}=E\{V1_A\}$。若 $P(A)>0$，则 $E\{U1_A\}<E\{V1_A\}$，矛盾。所以 $P(U<V)=0$，同理 $P(V<U)=0$。正性由构造得到，线性性及与先前定义的一致性由积分恒等式和唯一性得到。$\square$

### 例（用联合密度计算条件期望）

设实值随机变量 $(X,Z)$ 具有联合密度 $f(x,z)$，$g$ 为有界 Borel 函数，令 $Y=g(Z)$。我们希望计算 $E\{Y\mid X\}=E\{g(Z)\mid X\}$。

$X$ 的边缘密度为 $f_X(x)=\int_{\mathbb R}f(x,z)\,dz$。当 $0<f_X(x)<\infty$ 时，给定 $X=x$ 的条件密度为 $f_{Z\mid X=x}(z)=f(x,z)/f_X(x)$（见定理 12.2）。令

$$
h(x)=\int_{\mathbb R}g(z)f_{Z\mid X=x}(z)\,dz.
$$

在其余零概率取值处令 $h(x)=0$。由条件密度的定义，$h(x)f_X(x)=\int g(z)f(x,z)\,dz$ 对几乎所有 $x$ 成立。因此，对任意有界 Borel 函数 $k$，由 Fubini 定理，

$$
\begin{gathered}
E\{h(X)k(X)\}\\
=\int_{\mathbb R}h(x)k(x)f_X(x)\,dx\\
=\int_{\mathbb R}\int_{\mathbb R}
  g(z)k(x)f(x,z)\,dz\,dx\\
=E\{g(Z)k(X)\}=E\{Yk(X)\}.
\end{gathered}
$$

每个有界 $\sigma(X)$-可测随机变量都能写成 $k(X)$，所以由（23.9），$E\{Y\mid X\}=h(X)$。这就在具有密度的情形下给出了显式计算方法。

### 定理 23.5（已知信息的条件期望）

设 $Y$ 是非负或可积随机变量，$\mathcal G$ 是子 $\sigma$-代数。$E\{Y\mid\mathcal G\}=Y$ 几乎必然成立，当且仅当 $Y$ 有一个 $\mathcal G$-可测版本。

**证明。** 如果 $Y$ 是 $\mathcal G$-可测的，它自身满足条件期望的积分恒等式，所以由唯一性得到结论。反过来，条件期望有 $\mathcal G$-可测版本，因此与它几乎必然相等的 $Y$ 也有这样的版本。$\square$

### 定理 23.6（独立时的条件期望）

若 $Y\in L^1$，且 $X,Y$ 独立，则 $E\{Y\mid X\}=E\{Y\}$。

**证明。** 对任意有界 Borel 函数 $g$，独立性给出 $E\{Yg(X)\}=E\{Y\}E\{g(X)\}$。因此常数函数 $f(x)=E\{Y\}$ 满足（23.9）的刻画，结论由唯一性得到。$\square$

### 定理 23.7（提出已知因子）

设 $X$ 是 $\mathcal G$-可测随机变量。在下列任一情形下，都有

$$
E\{XY\mid\mathcal G\}=X E\{Y\mid\mathcal G\}.
$$

- （a）$X,Y,XY$ 都可积。
- （b）$X,Y$ 都非负。

**证明。** 先证（b）。对任意非负 $\mathcal G$-可测随机变量 $Z$，由（23.5），

$$
E\{XYZ\}=E\{XZ E\{Y\mid\mathcal G\}\}.
$$

又因为 $X E\{Y\mid\mathcal G\}$ 非负且 $\mathcal G$-可测，再次应用（23.5）的唯一性即可。

对于（a），$X^+Y^+$、$X^-Y^+$、$X^+Y^-$、$X^-Y^-$ 都非负且可积，因为它们都由 $|XY|$ 控制。分别使用（b），例如 $E\{X^+Y^+\mid\mathcal G\}=X^+E\{Y^+\mid\mathcal G\}$。再利用线性性以及 $XY=X^+Y^++X^-Y^--X^+Y^--X^-Y^+$，就得到所求结论。$\square$

### 定理 23.8（条件期望的收敛定理）

主要的积分收敛定理也适用于条件期望。设 $(Y_n)_{n\ge1}$ 为随机变量序列，$\mathcal G\subseteq\mathcal A$。

- （a）（单调收敛）若 $Y_n\ge0$，且 $Y_n\uparrow Y$ 几乎必然成立，则 $E\{Y_n\mid\mathcal G\}\uparrow E\{Y\mid\mathcal G\}$ 几乎必然成立。
- （b）（法图引理）若 $Y_n\ge0$，则

$$
E\{\liminf_{n\to\infty}Y_n\mid\mathcal G\}
\le\liminf_{n\to\infty}E\{Y_n\mid\mathcal G\}
\quad\text{a.s.}
$$

- （c）（控制收敛）若 $Y_n\to Y$ 几乎必然成立，且对某个 $Z\in L^1$ 有 $|Y_n|\le Z$，则

$$
E\{Y_n\mid\mathcal G\}\longrightarrow E\{Y\mid\mathcal G\}
\quad\text{a.s.}
$$

**证明。** （a）由（23.6），$E\{Y_n\mid\mathcal G\}$ 单调不减，因此其极限 $U$ 几乎必然存在。对任意非负 $\mathcal G$-可测随机变量 $X$，由单调收敛定理和（23.5），

$$
\begin{aligned}
E\{UX\}
&=\lim_n E\{E\{Y_n\mid\mathcal G\}X\}\\
&=\lim_n E\{Y_nX\}=E\{YX\}.
\end{aligned}
$$

由唯一性，$U=E\{Y\mid\mathcal G\}$。

（b）令 $V_n=\inf_{k\ge n}Y_k$，则 $V_n\uparrow\liminf_nY_n$。由单调性，$E\{V_n\mid\mathcal G\}\le\inf_{k\ge n}E\{Y_k\mid\mathcal G\}$，再用（a）取极限即可。

（c）分别对非负序列 $Z+Y_n$ 和 $Z-Y_n$ 使用（b）。由线性性，两次所得不等式给出条件期望序列的下极限至少为 $E\{Y\mid\mathcal G\}$，上极限至多为它，故得结论。这些论证与无条件的法图引理、控制收敛定理的证明相同。$\square$

### 定理 23.9（条件 Jensen 不等式）

设 $\varphi:\mathbb R\to\mathbb R$ 为凸函数，且 $X,\varphi(X)$ 都可积。对任意子 $\sigma$-代数 $\mathcal G$，

$$
\varphi(E\{X\mid\mathcal G\})
\le E\{\varphi(X)\mid\mathcal G\}.
$$

**证明。** 实分析中的一个结果是，每个实值凸函数都可以写成可数个仿射函数的上确界，即 $\varphi(x)=\sup_n(a_nx+b_n)$。由线性性，

$$
E\{a_nX+b_n\mid\mathcal G\}
=a_nE\{X\mid\mathcal G\}+b_n.
$$

又因为 $a_nX+b_n\le\varphi(X)$，由单调性，$a_nE\{X\mid\mathcal G\}+b_n\le E\{\varphi(X)\mid\mathcal G\}$。由于只有可数个 $n$，可令这些不等式在同一个概率为 $1$ 的集合上同时成立。对 $n$ 取上确界就得到结论。$\square$

取 $\varphi(x)=x^2$，对 $X\in L^2$，得到 $(E\{X\mid\mathcal G\})^2\le E\{X^2\mid\mathcal G\}$。下面证明 Jensen 不等式的另一个推论。

### 定理 23.10（Hölder 不等式）

设 $p>1$、$1/p+1/q=1$。若 $E\{|X|^p\}<\infty$、$E\{|Y|^q\}<\infty$，则

$$
\begin{gathered}
|E\{XY\}|\le E\{|XY|\}\\
\le E\{|X|^p\}^{1/p}E\{|Y|^q\}^{1/q}.
\end{gathered}
$$

因此，$X\in L^p$、$Y\in L^q$ 时，乘积 $XY$ 属于 $L^1$。

**证明。** 先对 $|X|,|Y|$ 证明，可设 $X,Y\ge0$。若 $E\{X^p\}=0$，则 $X=0$ 几乎必然成立，结论立即得到。以下设 $C=E\{X^p\}>0$，定义新概率测度

$$
Q(A)=\frac1C E\{1_AX^p\}.
$$

参见习题 9.5 和 9.7。令 $Z=Y/X^{p-1}$ 在 $\{X>0\}$ 上成立，在 $\{X=0\}$ 上取零。由于 $(p-1)q=p$，

$$
\begin{aligned}
E_Q\{Z^q\}
&=\frac1C E\{Z^qX^p\}\\
&=\frac1C E\{Y^q1_{\{X>0\}}\}\\
&\le\frac1C E\{Y^q\}<\infty.
\end{aligned}
$$

由 $z\le1+z^q$（$z\ge0$），$Z$ 在 $Q$ 下可积。对凸函数 $z\mapsto|z|^q$ 应用 Jensen 不等式，得到 $(E_Q\{Z\})^q\le E_Q\{Z^q\}$。注意 $E_Q\{Z\}=C^{-1}E\{XY\}$，所以

$$
\frac{E\{XY\}^q}{C^q}
\le\frac1C E\{Y^q\}.
$$

取 $q$ 次方根，利用 $(q-1)/q=1/p$，即得 $E\{XY\}\le C^{1/p}E\{Y^q\}^{1/q}$。最后由积分的三角不等式，$|E\{XY\}|\le E\{|XY|\}$。$\square$

### 推论 23.1（Minkowski 不等式）

设 $1\le p<\infty$，且 $X,Y\in L^p$，则

$$
E\{|X+Y|^p\}^{1/p}
\le E\{|X|^p\}^{1/p}+E\{|Y|^p\}^{1/p}.
$$

**证明。** $p=1$ 时，由 $|X+Y|\le|X|+|Y|$ 即可。设 $p>1$，取共轭指数 $q=p/(p-1)$。先由 $|X+Y|^p\le2^{p-1}(|X|^p+|Y|^p)$ 知 $M=E\{|X+Y|^p\}<\infty$。由三角不等式，再分别使用 Hölder 不等式，

$$
\begin{aligned}
M
&\le E\{|X||X+Y|^{p-1}\}\\
&\quad{}+E\{|Y||X+Y|^{p-1}\}\\
&\le A\,E\{|X+Y|^{(p-1)q}\}^{1/q}.
\end{aligned}
$$

这里 $A=E\{|X|^p\}^{1/p}+E\{|Y|^p\}^{1/p}$。由于 $(p-1)q=p$、$1/q=1-1/p$，右端等于 $AM^{1-1/p}$。若 $M=0$，结论显然成立；若 $M>0$，除以 $M^{1-1/p}$ 即可。$\square$

### 定义 23.6（$L^p$ 范数）

对于 $X\in L^p$，定义

$$
\|X\|_p=E\{|X|^p\}^{1/p}.
$$

Minkowski 不等式给出了三角不等式，所以在按几乎必然相等取商后，$L^p$ 是赋范线性空间。它还是完备的，因此是 Banach 空间。$p=2$ 时，范数来自内积。对一般的 $p\ne2$，该范数通常不由内积诱导。

**译注。** 本文按原文顺序保留了全部定义、定理和证明，并修正了若干笔误。非负条件期望的唯一性证明采用 $\{U<V,\ U\le n\}$ 作为截断集，以覆盖允许取 $+\infty$ 的情形。定理 23.5 按几乎必然相等解释为存在可测版本。Hölder 证明中，$\{X=0\}$ 上的贡献保留为不等式，并使用指数 $q$ 的凸函数。Minkowski 证明的第一步使用三角不等式。各处幂次统一写成 $|X|^p$。

*来源为 Jean Jacod 与 Philip Protter 的《Probability Essentials》，第 23 章，Springer，2004 年。*

