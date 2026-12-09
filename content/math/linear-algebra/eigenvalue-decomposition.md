---
title: "Eigenvalue Decomposition"
description: "When can we choose a basis in which a linear transformation acts by scaling each coordinate independently?"
weight: 10
math: true
---
## What does an eigenvalue decomposition tell us?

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

This is the idea behind **eigenvalue decomposition**. We choose a basis in which the transformation acts by scaling each coordinate independently.

## Eigenvalues and eigenvectors

Let $A$ be an $n\times n$ matrix. A nonzero vector $v$ is an **eigenvector** of $A$ with **eigenvalue** $\lambda$ if

$$
Av=\lambda v.
$$

The line spanned by $v$ is invariant under $A$. Indeed, every vector on that line has the form $cv$, and $A(cv)=c\lambda v$ lies on the same line. A negative real eigenvalue reverses the direction of the vector, and a zero eigenvalue sends it to the origin.

To find the eigenvalues, rewrite the equation as $(A-\lambda I)v=0$. A nonzero solution exists precisely when $A-\lambda I$ is singular. The eigenvalues are therefore the roots of the **characteristic polynomial**

$$
p_A(t)=\det(tI-A).
$$

Once we know an eigenvalue $\lambda$, we can find its **eigenspace** by solving the corresponding linear system:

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

Now read the matrix product **one column at a time**:

$$
\begin{aligned}
AV
&=[Av_1,\ldots,Av_n]\\
&=[\lambda_1v_1,\ldots,\lambda_nv_n]\\
&=V\Lambda.
\end{aligned}
$$

The first equality is the column rule for matrix multiplication. The second uses the eigenvector equations. The third follows because multiplying on the right by a diagonal matrix scales each column by its corresponding diagonal entry.

If the columns of $V$ are linearly independent, $V$ is invertible, and we obtain

$$
\boxed{A=V\Lambda V^{-1}}.
$$

**Why does independence matter?** Think of the columns of $V$ as coordinate axes. In the plane, two independent arrows let us express every vector uniquely as $x=c_1v_1+c_2v_2$. The matrix $V$ takes the coefficients $(c_1,c_2)$ and builds $x$. Its inverse takes $x$ and recovers those coefficients. If both arrows lie on the same line, their combinations can only reach points on that line. They cannot serve as coordinates for the plane.

## Reading the decomposition from right to left

For our opening example, we have

$$
V=\begin{pmatrix}1&-1\\0&1\end{pmatrix},
\qquad
\Lambda=\begin{pmatrix}3&0\\0&2\end{pmatrix},
\qquad
V^{-1}=\begin{pmatrix}1&1\\0&1\end{pmatrix}.
$$

Take $x=(1,2)^\top$. Applying $A=V\Lambda V^{-1}$ gives three steps:

1. **Find the eigenbasis coordinates.** $V^{-1}x=(3,2)^\top$, so $x=3v_1+2v_2$.
2. **Scale each coordinate.** The coefficients become $3\cdot3=9$ and $2\cdot2=4$.
3. **Return to standard coordinates.** $Ax=9v_1+4v_2=(5,4)^\top$.

The advantage becomes clearer with repeated multiplication. To compute $A^kx$, we can keep the same two directions and raise only their scale factors to the $k$th power:

$$
A^kx=3\cdot 3^k v_1+2\cdot 2^k v_2,
\qquad
A^k=V\Lambda^kV^{-1}.
$$

## When does an eigenbasis exist?

Suppose a $2\times2$ matrix has characteristic polynomial $(t-2)^2$. The eigenvalue $2$ appears twice. Does that give us two independent eigenvectors?

Consider these two matrices:

$$
B=\begin{pmatrix}2&0\\0&2\end{pmatrix},
\qquad
C=\begin{pmatrix}2&1\\0&2\end{pmatrix}.
$$

Both have characteristic polynomial $(t-2)^2$. To see what differs, apply each matrix to an arbitrary vector.

**For $B$**, we have $B(x,y)^\top=(2x,2y)^\top$. Every vector is doubled, so we can choose the rightward and upward arrows as two independent eigenvectors. The eigenspace is the entire plane.

**For $C$**, we have $C(x,y)^\top=(2x+y,2y)^\top$. For this to equal $(2x,2y)^\top$, we need $y=0$. Every eigenvector lies on the horizontal axis. We can choose infinitely many arrows on that axis, but only one independent direction.

This example gives us two quantities worth distinguishing:

| Quantity for an eigenvalue $\lambda$ | What it counts | $B$ at $\lambda=2$ | $C$ at $\lambda=2$ |
|---|---|---|---|
| **Algebraic multiplicity** | How many times $\lambda$ occurs as a root of the characteristic polynomial | 2 | 2 |
| **Geometric multiplicity** | How many linearly independent eigenvectors its eigenspace supplies | 2 | 1 |

Why must the two multiplicities agree for diagonalization? If $C$ were diagonalizable, its diagonal matrix would have to be $\Lambda=\operatorname{diag}(2,2)$. Both columns of $V$ would then have to come from the eigenspace for $2$. That eigenspace supplies only one independent direction, so the second column cannot complete a basis.

In general, suppose the characteristic polynomial splits into linear factors over the field we are using. The algebraic multiplicity of each eigenvalue tells us how many columns it occupies in a diagonalization. Its geometric multiplicity tells us how many independent columns it can supply. The latter is always at most the former, and bases from distinct eigenspaces are linearly independent when combined. Therefore,

$$
\boxed{
A\text{ is diagonalizable}
\iff
m_g(\lambda)=m_a(\lambda)
\text{ for every eigenvalue }\lambda.
}
$$

In particular, $n$ distinct eigenvalues guarantee an eigenbasis. When an eigenvalue repeats, the dimension of its eigenspace decides whether it supplies enough independent directions.

## An application to continuous-time dynamics

Consider the differential equation $\dot{x}(t)=Ax(t)$. If $A=V\Lambda V^{-1}$, write $x(t)=Vc(t)$. In eigenbasis coordinates, the equation becomes

$$
\dot c(t)=V^{-1}AVc(t)=\Lambda c(t).
$$

Each coordinate now satisfies a scalar equation, $\dot c_i(t)=\lambda_i c_i(t)$, with solution $c_i(t)=e^{\lambda_i t}c_i(0)$. Transforming back gives

$$
e^{At}
=
V\operatorname{diag}
\bigl(e^{\lambda_1t},\ldots,e^{\lambda_nt}\bigr)V^{-1}.
$$

For a continuous-time model with drift matrix $A$, this gives a direct interpretation of the transition matrix $e^{A\Delta}$. Over a time interval $\Delta$, the component along $v_i$ is multiplied by $e^{\lambda_i\Delta}$. The eigenvectors describe the modes of the system, and the eigenvalues determine how those modes evolve.

In the opening example, the two eigenvectors span the plane even though they are not perpendicular. When can we choose an eigenbasis whose vectors are mutually perpendicular and have unit length? That question leads to the **spectral theorem**.
