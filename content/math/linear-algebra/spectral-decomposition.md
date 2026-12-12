---
title: "Spectral Decomposition"
description: "A real symmetric matrix acts by projecting a vector onto perpendicular eigenvector directions, scaling each component, and adding the results."
weight: 20
math: true
toc: false
---

## Motivation

In [Eigenvalue Decomposition](/math/linear-algebra/eigenvalue-decomposition/), we used the eigenvectors $(1,0)^\top$ and $(-1,1)^\top$ to describe a transformation of the plane. They form a basis, but their dot product is $-1$. The two directions are not perpendicular.

When can we choose an **orthonormal basis of eigenvectors**? Such a basis makes it easy to find the coordinates of any vector $x$. Its coordinate along each unit eigenvector $q_i$ is simply the dot product $q_i^\top x$.

## The spectral theorem

A real square matrix $A$ has an orthonormal basis of eigenvectors if and only if it is symmetric. Equivalently,

$$
A=A^\top
\quad\Longleftrightarrow\quad
A=Q\Lambda Q^\top,
$$

where $Q=[q_1,\ldots,q_n]$ is orthogonal and $\Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_n)$ contains the real eigenvalues of $A$. Since $Q^\top Q=I$, the inverse in the usual eigenvalue decomposition is simply $Q^\top$.

To see how symmetry leads to orthogonality, suppose $Aq_i=\lambda_i q_i$ and $Aq_j=\lambda_j q_j$. Since $A=A^\top$,

$$
\lambda_i q_i^\top q_j
=(Aq_i)^\top q_j
=q_i^\top A q_j
=\lambda_j q_i^\top q_j.
$$

If $\lambda_i\ne\lambda_j$, then $q_i^\top q_j=0$. For a repeated eigenvalue, the spectral theorem guarantees that its eigenspace has dimension equal to its algebraic multiplicity. We can choose an orthonormal basis within that eigenspace.

## Spectral decomposition

Expanding the matrix product one column at a time gives

$$
A=Q\Lambda Q^\top
=\sum_{i=1}^n \lambda_i q_iq_i^\top.
$$

What does each term do to a vector $x$? Since $q_i$ is a unit vector,

$$
q_iq_i^\top x=(q_i^\top x)q_i
$$

is the orthogonal projection of $x$ onto the line spanned by $q_i$. Comparing $x$ with $Ax$ makes the role of each eigenvalue clear.

$$
\begin{aligned}
x  &=\sum_{i=1}^n (q_i^\top x)q_i,\\
Ax &=\sum_{i=1}^n \lambda_i(q_i^\top x)q_i.
\end{aligned}
$$

Each eigenvalue scales its own component. A negative eigenvalue also reverses the direction of that component.

## Example

Consider the symmetric matrix

$$
A=\begin{pmatrix}2&1\\1&2\end{pmatrix}.
$$

Its two perpendicular eigenvector directions are the lines $y=x$ and $y=-x$. The corresponding unit eigenvectors and eigenvalues are

$$
q_1=\frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix},
\quad \lambda_1=3,
\qquad
q_2=\frac{1}{\sqrt{2}}\begin{pmatrix}1\\-1\end{pmatrix},
\quad \lambda_2=1.
$$

Take $x=(3,1)^\top$. Its projections onto these two lines are $(2,2)^\top$ and $(1,-1)^\top$. The first component triples while the second stays fixed.

$$
\begin{aligned}
x&=\begin{pmatrix}2\\2\end{pmatrix}
  +\begin{pmatrix}1\\-1\end{pmatrix},\\[4pt]
Ax&=3\begin{pmatrix}2\\2\end{pmatrix}
  +\begin{pmatrix}1\\-1\end{pmatrix}
  =\begin{pmatrix}7\\5\end{pmatrix}.
\end{aligned}
$$
