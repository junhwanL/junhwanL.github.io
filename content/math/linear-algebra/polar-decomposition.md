---
title: "Polar Decomposition"
description: "A matrix can stretch a circle into an ellipse, then rotate or reflect that ellipse while preserving its size and shape."
weight: 40
math: true
toc: false
---

## Motivation

Multiplying a complex number by $2i=2e^{i\pi/2}$ doubles its distance from the origin and rotates it counterclockwise by $90^\circ$. What if we want to stretch the plane by different amounts in different directions before rotating it?

## Polar decomposition

Every real square matrix $A\in\mathbb{R}^{n\times n}$ admits a **polar decomposition**

$$
A=QP,
$$

where $P$ is symmetric positive semidefinite and $Q$ is orthogonal. Reading $Ax=Q(Px)$ from the inside out, we first stretch or compress along perpendicular directions, then apply an orthogonal transformation.

## Derivation from the SVD

Start with the [singular value decomposition](/math/linear-algebra/singular-value-decomposition/) $A=U\Sigma V^\top$. Inserting $V^\top V=I$ gives

$$
A=U(V^\top V)\Sigma V^\top
=\underbrace{UV^\top}_{Q}
 \underbrace{V\Sigma V^\top}_{P}.
$$

The product $UV^\top$ is orthogonal. The expression $V\Sigma V^\top$ is a spectral decomposition with nonnegative eigenvalues, so $P$ is symmetric positive semidefinite.

## Geometric interpretation

The columns $v_i$ of $V$ give the axes of the stretch. These axes can be tilted relative to the usual coordinate axes. Along each one,

$$
Pv_i=\sigma_i v_i.
$$

The direction $v_i$ tells us **where** the scaling acts, and the singular value $\sigma_i$ tells us **by how much**.

In the plane, $P$ maps the unit circle to an ellipse with semiaxis lengths $\sigma_1$ and $\sigma_2$. If one singular value vanishes, the ellipse collapses to a line segment. If both vanish, it collapses to the origin.

Since $Q^\top Q=I$, we have $(Qx)^\top(Qy)=x^\top y$. Thus $Q$ preserves lengths and angles. It can rotate or reflect the ellipse while keeping its size and shape intact.

## Example

Consider the transformation

$$
\begin{pmatrix}0&-1\\2&0\end{pmatrix}
=
\underbrace{\begin{pmatrix}0&-1\\1&0\end{pmatrix}}_{Q}
\underbrace{\begin{pmatrix}2&0\\0&1\end{pmatrix}}_{P}.
$$

Here the stretch axes coincide with the coordinate axes. Follow a point on the unit circle through both steps.

$$
(x,y)\xrightarrow{P}(2x,y)\xrightarrow{Q}(-y,2x).
$$

First, $P$ doubles the horizontal coordinate and leaves the vertical coordinate unchanged. The unit circle becomes a horizontal ellipse. Then $Q$ rotates that ellipse counterclockwise by $90^\circ$.

$$
\begin{aligned}
\text{Unit circle}\quad & x^2+y^2=1,\\
\text{After }P\quad & \frac{x^2}{4}+y^2=1,\\
\text{After }Q\quad & x^2+\frac{y^2}{4}=1.
\end{aligned}
$$

The point $(1,0)$ moves to $(2,0)$ and then to $(0,2)$. The first step doubles its distance from the origin. The second changes only its direction.
