---
title: "Eigenvalue Decomposition"
description: "When can we choose a basis in which a linear transformation acts by scaling each coordinate independently?"
weight: 10
math: true
toc: false
---
## Motivation

Consider a linear transformation of the plane represented by the matrix

$$
A=
\begin{pmatrix}
3 & 1\\
0 & 2
\end{pmatrix}.
$$

In standard coordinates, this transformation sends $(x,y)$ to $(3x+y,\,2y)$. The first output coordinate depends on both input coordinates. Yet there are two directions along which the action of $A$ is particularly simple:

$$
A\begin{pmatrix}1\\0\end{pmatrix}
=3\begin{pmatrix}1\\0\end{pmatrix},
\qquad
A\begin{pmatrix}-1\\1\end{pmatrix}
=2\begin{pmatrix}-1\\1\end{pmatrix}.
$$

Along the first direction, $A$ scales vectors by $3$. Along the second, it scales them by $2$. These directions span the plane, so knowing what happens along them tells us what happens to every vector.

This is the idea behind eigenvalue decomposition. We choose a basis in which the transformation acts by scaling each coordinate independently.

## Eigenvalues and eigenvectors

Let $A$ be an $n\times n$ matrix. A nonzero vector $v$ is an eigenvector of $A$ with eigenvalue $\lambda$ if

$$
Av=\lambda v.
$$

The line spanned by $v$ is invariant under $A$. Indeed, every vector on that line has the form $cv$, and $A(cv)=c\lambda v$ lies on the same line.

To find the eigenvalues, rewrite the equation as $(A-\lambda I)v=0$. A nonzero solution exists precisely when $A-\lambda I$ is singular. The eigenvalues are therefore the roots of the characteristic polynomial

$$
p_A(t)=\det(tI-A).
$$

Once we know an eigenvalue $\lambda$, we can find its eigenspace by solving the corresponding linear system:

$$
E_\lambda=\ker(A-\lambda I).
$$

## From eigenvectors to a matrix decomposition

Suppose we have chosen $n$ eigenvectors $v_1,\ldots,v_n$. Place them in the columns of $V$, and place their eigenvalues in the same order on the diagonal of $\Lambda$:

$$
V=[v_1,\ldots,v_n],
\qquad
\Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_n).
$$

Now read the matrix product one column at a time:

$$
\begin{aligned}
AV
&=[Av_1,\ldots,Av_n]\\
&=[\lambda_1v_1,\ldots,\lambda_nv_n]\\
&=V\Lambda.
\end{aligned}
$$

If the columns of $V$ are linearly independent, $V$ is invertible, and we obtain

$$
A=V\Lambda V^{-1}.
$$

The advantage becomes clearer with repeated multiplication:

$$

A^k=V\Lambda^kV^{-1}.
$$

## Repeated Eigenvalues and Diagonalizability

An $n\times n$ matrix $A$ is **diagonalizable** if it has $n$ linearly independent eigenvectors. Eigenvectors associated with distinct eigenvalues are linearly independent, so $n$ distinct eigenvalues guarantee diagonalizability. When an eigenvalue is repeated, we need to determine the dimension of its eigenspace.

The **algebraic multiplicity** of an eigenvalue $\lambda$ is its multiplicity as a root of the characteristic polynomial. Its **geometric multiplicity** is the dimension of the eigenspace $\ker(A-\lambda I)$. To compute this dimension, row-reduce $A-\lambda I$ and count the free variables in $(A-\lambda I)v=0$. Equivalently, the rank–nullity theorem gives

$$
\dim\ker(A-\lambda I) = n-\operatorname{rank}(A-\lambda I).
$$

Consider two matrices with the same characteristic polynomial $p(t)=(t-2)^2$:

$$
B=\begin{pmatrix}2&0\\0&2\end{pmatrix},
\qquad
C=\begin{pmatrix}2&1\\0&2\end{pmatrix}.
$$

The eigenvalue $2$ has algebraic multiplicity $2$ for both matrices. Writing $v=(x,y)^\top$, we can find its geometric multiplicity directly.

| Matrix | Eigenspace condition | Free variables | Geometric multiplicity |
|---|---|---|---|
| $B$ | $(B-2I)v=(0,0)^\top$ for every $v$ | $x$ and $y$ | $2$ |
| $C$ | $(C-2I)v=(y,0)^\top=0$, so $y=0$ | $x$ only | $1$ |

This difference determines whether the eigenvectors can form an invertible matrix $V$. Placing eigenvectors in the columns of $V$ gives

$$
AV=[Av_1,\ldots,Av_n]=[\lambda_1v_1,\ldots,\lambda_nv_n]=V\Lambda.
$$

For $B$, we can choose $(1,0)^\top$ and $(0,1)^\top$ as the columns of $V$. These columns are independent, so multiplying $BV=V\Lambda$ on the right by $V^{-1}$ gives $B=V\Lambda V^{-1}$.

For $C$, every eigenvector lies on the $x$-axis. Any two eigenvectors satisfy the same column identity $CV=V\Lambda$, but the resulting $V$ is singular. Hence $C$ has no decomposition of the form $C=V\Lambda V^{-1}$.

In general, if the characteristic polynomial splits into linear factors over the chosen field, **a matrix is diagonalizable if and only if the geometric and algebraic multiplicities agree for every eigenvalue**.

## Application: Matrix Powers

Once we have $A=V\Lambda V^{-1}$, we can compute powers of $A$ without repeatedly multiplying $A$ by itself. Squaring the decomposition shows why:

$$
\begin{aligned}
A^2
&=(V\Lambda V^{-1})(V\Lambda V^{-1})\\
&=V\Lambda(V^{-1}V)\Lambda V^{-1}\\
&=V\Lambda^2V^{-1}.
\end{aligned}
$$

The same cancellation occurs in every positive integer power. The eigenvectors stay fixed, and each eigenvalue is raised to the $k$th power:

$$
A^k=V\Lambda^kV^{-1},
\qquad
\Lambda^k=\operatorname{diag}(\lambda_1^k,\ldots,\lambda_n^k).
$$

For the matrix from the opening example, this gives an explicit formula for $A^k$:

$$
\begin{aligned}
A^k
&=\begin{pmatrix}1&-1\\0&1\end{pmatrix}
  \begin{pmatrix}3^k&0\\0&2^k\end{pmatrix}
  \begin{pmatrix}1&1\\0&1\end{pmatrix}\\[4pt]
&=\begin{pmatrix}3^k&3^k-2^k\\0&2^k\end{pmatrix}.
\end{aligned}
$$
