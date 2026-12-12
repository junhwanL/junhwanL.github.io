---
title: "Singular Value Decomposition"
description: "Even a rectangular matrix acts by scaling coordinates independently when we choose suitable orthonormal bases for the input and output spaces."
weight: 30
math: true
toc: false
---

## Motivation

In [Spectral Decomposition](/math/linear-algebra/spectral-decomposition/), we chose an orthonormal basis in which a real symmetric matrix acts by scaling each coordinate independently.

Can we do the same for a matrix that maps three dimensions to two? The input and output now live in different spaces. The key is to choose **one orthonormal basis for each space**.

## Singular value decomposition

Every real $m\times n$ matrix $A$ admits a singular value decomposition

$$
A=U\Sigma V^\top.
$$

- The columns of $V\in\mathbb{R}^{n\times n}$ are the right singular vectors, an orthonormal basis for the input space.
- The columns of $U\in\mathbb{R}^{m\times m}$ are the left singular vectors, an orthonormal basis for the output space.
- $\Sigma\in\mathbb{R}^{m\times n}$ is zero off the diagonal. Its diagonal entries are the singular values $\sigma_1\geq\cdots\geq\sigma_{\min(m,n)}\geq 0$.

The relation $AV=U\Sigma$ tells us what happens to each input basis vector. For each positive singular value,

$$
Av_i=\sigma_i u_i.
$$

The vector $u_i$ gives the direction of the output, and $\sigma_i$ gives its length.

## From the spectral theorem to the SVD

How do we choose input directions whose images are perpendicular? The dot product of two outputs gives us a clue.

$$
(Av_i)^\top(Av_j)=v_i^\top(A^\top A)v_j.
$$

The matrix $A^\top A$ is symmetric and positive semidefinite. By the spectral theorem, we can choose orthonormal eigenvectors $v_1,\ldots,v_n$ with eigenvalues $\lambda_1\geq\cdots\geq\lambda_n\geq 0$. Then

$$
(Av_i)^\top(Av_j)
=\lambda_j v_i^\top v_j
=\begin{cases}
\lambda_i & i=j,\\
0 & i\ne j.
\end{cases}
$$

This one calculation gives us both the lengths and the angles. The nonzero images are mutually perpendicular, and each has length $\sqrt{\lambda_i}$.

For each $\lambda_i>0$, set

$$
\sigma_i=\sqrt{\lambda_i},
\qquad
u_i=\frac{Av_i}{\sigma_i}.
$$

These $u_i$ are orthonormal. If $\lambda_i=0$, then $\|Av_i\|=0$, so $Av_i=0$. Completing the $u_i$ to an orthonormal basis of the output space gives $AV=U\Sigma$. Multiplying by $V^\top$ yields the SVD.

## Geometric interpretation

If $A$ has rank $r$, exactly $r$ singular values are positive. Expanding the product gives

$$
A=\sum_{i=1}^r \sigma_i u_i v_i^\top,
\qquad
Ax=\sum_{i=1}^r \sigma_i(v_i^\top x)u_i.
$$

Each term reads one input coordinate $v_i^\top x$, scales it by $\sigma_i$, and places the result along the output direction $u_i$.

