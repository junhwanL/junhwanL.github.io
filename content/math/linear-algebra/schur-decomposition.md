---
title: "Schur Decomposition"
description: "Even when a matrix has too few eigenvectors to form a basis, we can choose orthonormal coordinates that reveal its eigenvalues along the diagonal of an upper triangular matrix."
weight: 50
math: true
toc: false
---

## Motivation

In [Eigenvalue Decomposition](/math/linear-algebra/eigenvalue-decomposition/), we used a basis of eigenvectors to make a matrix diagonal. What can we do when there are too few independent eigenvectors?

Consider

$$
A=\begin{pmatrix}3&-1\\1&1\end{pmatrix}.
$$

Its characteristic polynomial is $(t-2)^2$, yet solving $(A-2I)x=0$ gives just one condition, $x_1=x_2$. All eigenvectors lie on a single line. We cannot form an eigenvector basis for the plane.

Let's keep that line as our first axis and choose a perpendicular second axis. What does $A$ look like in these coordinates?

## A change of axes

Take the unit vectors

$$
q_1=\frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix},
\qquad
q_2=\frac{1}{\sqrt{2}}\begin{pmatrix}1\\-1\end{pmatrix}.
$$

Multiplying by $A$ gives

$$
Aq_1=2q_1,\qquad Aq_2=2q_1+2q_2.
$$

Read these equations one column at a time. In the new basis, the coordinates of $Aq_1$ are $(2,0)^\top$, and those of $Aq_2$ are $(2,2)^\top$. Thus, with $Q=[q_1,q_2]$,

$$
Q^\top A Q=T=\begin{pmatrix}2&2\\0&2\end{pmatrix}.
$$

The **zero below the diagonal** means that a vector on the first axis stays on that axis. The **2 above the diagonal** tells us how much of the first direction appears when we transform $q_2$.

In these coordinates, $T$ sends $(a,b)$ to $(2a+2b,2b)$. Picture a unit square aligned with the new axes. Doubling both coordinates gives a larger square. Sliding its top edge two units along the first axis turns it into a parallelogram. This sliding motion is a **shear**.

## From orthogonal to unitary matrices

Can we always find a first eigenvector? A rotation through $90^\circ$ in the plane has no real eigenvector. Its eigenvalues are $i$ and $-i$. To cover every square matrix, we allow complex coordinates.

For real vectors, $x^\top x$ gives the squared length. Try this with the complex vector $x=(1,i)^\top$.

$$
x^\top x=1+i^2=0.
$$

A nonzero vector should have positive length. We fix this by taking the **complex conjugate** of each entry in the first factor. Conjugation changes $a+bi$ to $a-bi$. Conjugating and then transposing gives the **conjugate transpose**, written $x^*$.

$$
x^*=\begin{pmatrix}1&-i\end{pmatrix},
\qquad
x^*x=1+(-i)i=2.
$$

The same rule applies to matrices, so $Q^*=\overline{Q}^{\,\top}$. A square matrix $Q$ is **unitary** if

$$
Q^*Q=I,\qquad\text{or equivalently}\qquad Q^{-1}=Q^*.
$$

Each entry of $Q^*Q$ is an inner product $q_i^*q_j$ of two columns. The ones on the diagonal mean each column has length one. The zeros elsewhere mean distinct columns are perpendicular.

A unitary change of coordinates preserves length because

$$
\|Qx\|^2=x^*Q^*Qx=x^*x=\|x\|^2.
$$

For real entries, conjugation changes nothing. We recover the familiar condition $Q^\top Q=I$ for an orthogonal matrix.

## The Schur decomposition

Every square matrix $A\in\mathbb{C}^{n\times n}$ admits a **Schur decomposition**

$$
\boxed{A=QTQ^*},
$$

where $Q$ is unitary and $T$ is upper triangular. The diagonal entries of $T$ are the eigenvalues of $A$, counted with multiplicity. Indeed, a change of basis preserves the characteristic polynomial, and the determinant of a triangular matrix is the product of its diagonal entries.

$$
\det(tI-A)=\det(tI-T)=\prod_{j=1}^n(t-t_{jj}).
$$

### Why it works

The first step is exactly what we did in the plane. Choose a unit eigenvector $q_1$ with eigenvalue $\lambda_1$ and complete it to an orthonormal basis. Put these vectors in the columns of $Q_1$. Since $Aq_1=\lambda_1q_1$, the first column in this basis has zeros below its first entry.

$$
Q_1^*AQ_1=
\begin{pmatrix}
\lambda_1 & w^*\\
0 & B
\end{pmatrix}.
$$

The remaining block $B$ is a square matrix of size $n-1$. Repeat the same construction on $B$, keeping the first axis fixed. Each step reduces the block size by one and preserves the zeros already obtained. When only a single entry remains, the whole matrix is upper triangular.

## Connection to spectral decomposition

Suppose $A$ is **Hermitian**, meaning $A^*=A$. For a real matrix, this is precisely symmetry. Then

$$
T^*=(Q^*AQ)^*=Q^*A^*Q=T.
$$

Every entry above the diagonal must be the complex conjugate of the corresponding entry below it. Those lower entries are all zero, so the upper entries vanish as well.

We recover the [spectral decomposition](/math/linear-algebra/spectral-decomposition/) $A=Q\Lambda Q^*$. In the opening example, the second axis contributed to the first. Here, every axis is an eigenvector direction.
