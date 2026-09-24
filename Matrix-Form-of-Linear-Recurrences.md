*A reference for the matrix-exponentiation approach used in Fibonacci-style problems : how the closed form falls out of [eigenvalue decomposition](https://en.wikipedia.org/wiki/Eigendecomposition_of_a_matrix) of the [companion matrix](https://en.wikipedia.org/wiki/Companion_matrix).  The technique generalizes to any [linear recurrence with constant coefficients](https://en.wikipedia.org/wiki/Linear_recurrence_with_constant_coefficients).*

This page collects the deeper mathematical structure underlying matrix exponentiation for linear recurrences.  It is split out from the individual problem writeups because the material is long enough to derail a problem-focused narrative, and because the same concepts will come back in future problems involving other linear recurrences.  See the [References](#references) section at the bottom for the list of problem pages that link here.

The matrix-exponentiation direction was AI-surfaced in the original problem writeups (see [Prob 0002](Prob-0002-‐-Even-Fibonacci-Numbers) section 10), and following it all the way to the eigenvalue decomposition is the natural mathematical completion of that line of investigation.

### The question this page answers

In [Prob 0002 section 10](Prob-0002-‐-Even-Fibonacci-Numbers), we saw that Fibonacci numbers can be computed by repeatedly multiplying a "companion matrix" :

```math
Q = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}
```

and that

```math
Q^n = \begin{bmatrix} F(n+1) & F(n) \\ F(n) & F(n-1) \end{bmatrix}
```

So the question "what is $F(n)$?" became "what is $Q^n$?".

Separately, in sections 04 and 06, we used **[Binet's formula](https://en.wikipedia.org/wiki/Fibonacci_sequence#Closed-form_expression)** :

```math
F(n) = \frac{\varphi^n - \psi^n}{\sqrt{5}}
```

where $\varphi = \frac{1 + \sqrt{5}}{2}$ (the [golden ratio](https://en.wikipedia.org/wiki/Golden_ratio)) and $\psi = \frac{1 - \sqrt{5}}{2}$ are the two roots of $x^2 - x - 1 = 0$.

These two approaches to Fibonacci - one a matrix power, the other a closed-form algebraic expression - turn out to be **the same thing** viewed through two different lenses.  The bridge between them is *eigenvalue decomposition*.  This page walks through that bridge in detail.

### Background : vectors, matrices, and linear transformations

A quick review of the pieces, just enough to make the derivation readable.

**[Vectors](https://en.wikipedia.org/wiki/Row_and_column_vectors)** are written as single-column matrices :

```math
\vec{v} = \begin{bmatrix} x \\ y \end{bmatrix}
```

A 2D vector has two entries; a 3D vector has three; and so on.  For our purposes, a vector is simply a list of numbers stacked vertically.

**[Matrices](https://en.wikipedia.org/wiki/Matrix_%28mathematics%29)** are rectangular grids of numbers.  A 2×2 matrix looks like :

```math
M = \begin{bmatrix} a & b \\ c & d \end{bmatrix}
```

Matrices do *not* represent vectors.  They represent **[linear transformations](https://en.wikipedia.org/wiki/Linear_map)** - functions that take vectors in and produce vectors out, preserving addition and scaling.  The action of the transformation on a vector is **[matrix multiplication](https://en.wikipedia.org/wiki/Matrix_multiplication)** :

```math
M \vec{v} = \begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} a x + b y \\ c x + d y \end{bmatrix}
```

For Fibonacci, $Q$ is the linear transformation that advances the Fibonacci state vector one step :

```math
\begin{bmatrix} F(n+1) \\ F(n) \end{bmatrix} = Q \begin{bmatrix} F(n) \\ F(n-1) \end{bmatrix}
```

So $Q^n$ applied to an initial vector produces the vector $n$ steps later.

### Eigenvectors

An **[eigenvector](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors)** of a matrix $M$ is a vector whose direction is preserved by $M$ - multiplying by $M$ just stretches or shrinks it, without rotating it.  Formally, $\vec{v}$ is an eigenvector of $M$ if :

```math
M \vec{v} = \lambda \vec{v}
```

for some scalar $\lambda$.  The vector comes out pointing in the same direction (or exactly opposite, if $\lambda$ is negative), scaled by the factor $\lambda$.

Notice that if $\vec{v}$ is an eigenvector with eigenvalue $\lambda$, then so is any nonzero multiple $c \vec{v}$ :

```math
M (c \vec{v}) = c (M \vec{v}) = c (\lambda \vec{v}) = \lambda (c \vec{v})
```

So eigenvectors come in infinite families.  The whole set of eigenvectors for a given $\lambda$ (together with the zero vector) forms a [subspace](https://en.wikipedia.org/wiki/Linear_subspace) called the **[eigenspace](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors#Eigenspaces%2C_geometric_multiplicities%2C_and_eigenbasis_for_a_matrix)** of $\lambda$.  For a 2×2 matrix with two distinct eigenvalues, each eigenspace is a one-dimensional line through the origin.

**Normalization is a convention, not part of the definition.**  Numerical libraries (like `numpy.linalg.eig`) usually hand back eigenvectors normalized to unit length, because that picks out a canonical representative.  But any nonzero vector in the eigenspace qualifies.  For our derivation we will pick eigenvectors with the form $\begin{bmatrix} \lambda \\ 1 \end{bmatrix}$ because the arithmetic comes out cleaner than with unit-length versions.

### Eigenvalues

The scalar $\lambda$ in $M \vec{v} = \lambda \vec{v}$ is the **eigenvalue** associated with the eigenvector $\vec{v}$.  If the eigenvector tells you which direction is preserved, the eigenvalue tells you by how much that direction gets stretched.

- $\lambda = 2$ means "doubled in length, same direction"
- $\lambda = 0.5$ means "halved in length, same direction"
- $\lambda = -1$ means "flipped backwards, same length"
- $|\lambda| > 1$ means "stretched", $|\lambda| < 1$ means "compressed"

An $n \times n$ matrix has up to $n$ eigenvalues (counting multiplicity), and may have complex eigenvalues even if its entries are real.  For our Fibonacci $Q$ there are exactly two real eigenvalues, and they turn out to be $\varphi$ and $\psi$ from Binet's formula.  That is not a coincidence - as we will see below, the eigenvalues of the companion matrix of a linear recurrence are exactly the roots of the recurrence's characteristic equation.

### The characteristic equation

The tool for finding eigenvalues.  The defining equation $M \vec{v} = \lambda \vec{v}$ can be rewritten as :

```math
(M - \lambda I) \vec{v} = \vec{0}
```

where $I$ is the [identity matrix](https://en.wikipedia.org/wiki/Identity_matrix).  For this to have a *nonzero* solution $\vec{v}$, the matrix $M - \lambda I$ must be **[singular](https://en.wikipedia.org/wiki/Invertible_matrix)** - that is, its [determinant](https://en.wikipedia.org/wiki/Determinant) must be zero.  (If it were invertible, the only solution would be $\vec{v} = \vec{0}$, and the zero vector is excluded from being an eigenvector.)  This gives us :

```math
\det(M - \lambda I) = 0
```

the **[characteristic equation](https://en.wikipedia.org/wiki/Characteristic_polynomial)** of $M$.  Expanding the determinant gives a polynomial in $\lambda$ of degree $n$ (for an $n \times n$ matrix).  Its roots are the eigenvalues.

For our Fibonacci $Q$ :

```math
M - \lambda I = \begin{bmatrix} 1 - \lambda & 1 \\ 1 & -\lambda \end{bmatrix}
```

and its determinant is :

```math
\det(M - \lambda I) = (1 - \lambda)(-\lambda) - (1)(1) = \lambda^2 - \lambda - 1
```

So the characteristic equation is :

```math
\lambda^2 - \lambda - 1 = 0
```

Solving with the [quadratic formula](https://en.wikipedia.org/wiki/Quadratic_formula) :

```math
\lambda = \frac{1 \pm \sqrt{5}}{2}
```

giving the two eigenvalues :

```math
\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618 \quad\quad \psi = \frac{1 - \sqrt{5}}{2} \approx -0.618
```

These are the same $\varphi$ and $\psi$ from Binet's formula.

### The key insight : the characteristic polynomial IS the recurrence

Here is the moment where the matrix formulation and the algebraic formulation merge.

Suppose we tried to solve the Fibonacci recurrence $F(n+1) = F(n) + F(n-1)$ directly by *conjecturing* that the solution has the form $F(n) = \lambda^n$ for some constant $\lambda$.  Substituting :

```math
\lambda^{n+1} = \lambda^n + \lambda^{n-1}
```

Dividing through by $\lambda^{n-1}$ (valid if $\lambda \neq 0$) :

```math
\lambda^2 = \lambda + 1
```

or equivalently :

```math
\lambda^2 - \lambda - 1 = 0
```

**This is the exact same equation as the characteristic equation of $Q$.**

That is not a coincidence.  It is the reason the matrix formulation works.  The companion matrix $Q$ is constructed specifically to encode the recurrence, so its eigenvalues - the values $\lambda$ that make $Q - \lambda I$ singular - are exactly the values that would satisfy the recurrence if we tried solutions of the form $\lambda^n$.  The "matrix approach" and the "try $\lambda^n$ approach" are two views of the same underlying algebraic object, with the determinant calculation playing the role of the polynomial identity.

This observation generalizes.  For *any* linear recurrence $a_{n+1} = c_1 a_n + c_2 a_{n-1} + \ldots + c_k a_{n-k+1}$, the companion matrix is $k \times k$ and its characteristic polynomial is $\lambda^k - c_1 \lambda^{k-1} - c_2 \lambda^{k-2} - \ldots - c_k$.  Solving this polynomial gives the eigenvalues, and the closed form of the sequence is always a linear combination of the $n$-th powers of those eigenvalues.

### Diagonalization

If a matrix $M$ has enough eigenvectors to form a [basis](https://en.wikipedia.org/wiki/Basis_%28linear_algebra%29) (which is always true when the eigenvalues are distinct, as they are for $Q$), then $M$ can be **[diagonalized](https://en.wikipedia.org/wiki/Diagonalizable_matrix)** : written in the form :

```math
M = P D P^{-1}
```

where :
- $P$ is a matrix whose columns are the eigenvectors of $M$
- $D$ is a diagonal matrix with the corresponding eigenvalues on the diagonal
- $P^{-1}$ is the [matrix inverse](https://en.wikipedia.org/wiki/Invertible_matrix) of $P$

The diagonal form $D$ is important because raising a diagonal matrix to a power is trivial - you just raise each diagonal entry :

```math
D^n = \begin{bmatrix} \lambda_1 & 0 \\ 0 & \lambda_2 \end{bmatrix}^n = \begin{bmatrix} \lambda_1^n & 0 \\ 0 & \lambda_2^n \end{bmatrix}
```

And the $P$ and $P^{-1}$ telescope when you raise $M$ to a power :

```math
M^n = (P D P^{-1})(P D P^{-1}) \cdots (P D P^{-1}) = P D^n P^{-1}
```

All the $P^{-1} P$ pairs in the middle collapse to the identity.  So :

```math
Q^n = P D^n P^{-1}
```

which turns "multiply $Q$ by itself $n$ times" into "just raise the eigenvalues to the $n$-th power, and change bases once on each side".  Conceptually very different, even though either version is $O(\log n)$ with [fast exponentiation](https://en.wikipedia.org/wiki/Exponentiation_by_squaring).

### Worked example : deriving Binet's formula

Now we assemble the pieces for Fibonacci's $Q$ specifically.

**Step 1 : Eigenvalues.**  Already done - $\varphi$ and $\psi$ are the roots of $\lambda^2 - \lambda - 1 = 0$.

**Step 2 : Eigenvectors.**  Find the eigenvector for $\varphi$ by solving $(Q - \varphi I) \vec{v} = \vec{0}$ :

```math
\begin{bmatrix} 1 - \varphi & 1 \\ 1 & -\varphi \end{bmatrix} \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}
```

From the second row : $v_1 - \varphi v_2 = 0$, so $v_1 = \varphi v_2$.  Picking $v_2 = 1$ gives the eigenvector :

```math
\vec{v_\varphi} = \begin{bmatrix} \varphi \\ 1 \end{bmatrix}
```

By symmetry (swap $\varphi$ for $\psi$ throughout), the eigenvector for $\psi$ is :

```math
\vec{v_\psi} = \begin{bmatrix} \psi \\ 1 \end{bmatrix}
```

**Step 3 : Build $P$, $D$, $P^{-1}$.**  Stacking the eigenvectors as columns of $P$ :

```math
P = \begin{bmatrix} \varphi & \psi \\ 1 & 1 \end{bmatrix} \quad\quad D = \begin{bmatrix} \varphi & 0 \\ 0 & \psi \end{bmatrix}
```

The determinant of $P$ is $\varphi - \psi = \frac{1 + \sqrt{5}}{2} - \frac{1 - \sqrt{5}}{2} = \sqrt{5}$, so the inverse is :

```math
P^{-1} = \frac{1}{\sqrt{5}} \begin{bmatrix} 1 & -\psi \\ -1 & \varphi \end{bmatrix}
```

**Step 4 : Compute $Q^n = P D^n P^{-1}$.**

First, $P D^n$ (right-multiplying by $D^n$ scales each column of $P$ by the corresponding eigenvalue to the $n$-th power) :

```math
P D^n = \begin{bmatrix} \varphi^{n+1} & \psi^{n+1} \\ \varphi^n & \psi^n \end{bmatrix}
```

Then $(P D^n) P^{-1}$ :

```math
Q^n = \frac{1}{\sqrt{5}} \begin{bmatrix} \varphi^{n+1} & \psi^{n+1} \\ \varphi^n & \psi^n \end{bmatrix} \begin{bmatrix} 1 & -\psi \\ -1 & \varphi \end{bmatrix}
```

The top-right entry of this product is :

```math
\frac{1}{\sqrt{5}} \left( -\psi \cdot \varphi^{n+1} + \varphi \cdot \psi^{n+1} \right) = \frac{1}{\sqrt{5}} \cdot \varphi \psi \cdot (\psi^n - \varphi^n)
```

Now, $\varphi \psi = \frac{(1 + \sqrt{5})}{2} \cdot \frac{(1 - \sqrt{5})}{2} = \frac{1 - 5}{4} = -1$.  Substituting :

```math
\frac{1}{\sqrt{5}} \cdot (-1) \cdot (\psi^n - \varphi^n) = \frac{\varphi^n - \psi^n}{\sqrt{5}}
```

**Step 5 : Read off $F(n)$.**  From section 10 we know the top-right entry of $Q^n$ is $F(n)$, so :

```math
F(n) = \frac{\varphi^n - \psi^n}{\sqrt{5}}
```

**This is Binet's formula**, derived from the matrix exponentiation of $Q$ rather than from generating functions or direct algebra.  The two approaches are not coincidentally similar - they are the same thing computed two different ways, connected by the eigenvalue decomposition.

### [Cassini's identity](https://en.wikipedia.org/wiki/Cassini_and_Catalan_identities) (sidebar)

Here is a bonus result that falls out of the matrix formulation for free.

The determinant of our Fibonacci companion matrix is :

```math
\det(Q) = \det\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} = (1)(0) - (1)(1) = -1
```

Determinants are multiplicative - $\det(A B) = \det(A) \det(B)$ - so :

```math
\det(Q^n) = (\det Q)^n = (-1)^n
```

But we also know (from section 10) that

```math
Q^n = \begin{bmatrix} F(n+1) & F(n) \\ F(n) & F(n-1) \end{bmatrix}
```

and this matrix's determinant computed directly is :

```math
\det(Q^n) = F(n+1) F(n-1) - F(n)^2
```

Setting the two expressions for $\det(Q^n)$ equal :

```math
F(n+1) F(n-1) - F(n)^2 = (-1)^n
```

This is **Cassini's identity**, first proven by [Giovanni Cassini](https://en.wikipedia.org/wiki/Giovanni_Domenico_Cassini) in 1680 - predating most of modern linear algebra by nearly two centuries.  It says every consecutive triple of Fibonacci numbers satisfies this "near-square" relationship : the product of the outer two differs from the square of the middle one by exactly $\pm 1$, with the sign alternating.  For example, $F(4) \cdot F(6) - F(5)^2 = 3 \cdot 8 - 25 = -1 = (-1)^5$.

The original proof was by direct [induction](https://en.wikipedia.org/wiki/Mathematical_induction) on $n$, which verifies the identity but does not explain *why* it is true.  The matrix derivation shows the underlying reason : it is just the determinant being multiplicative, applied to a matrix whose entries happen to be Fibonacci numbers.

**Is Cassini's identity practically useful?**  Not really - it is not used to compute anything faster, and it is not a stepping stone to deeper theorems the way Binet is.  What makes it worth mentioning is that it illustrates a recurring pattern in mathematics : when a structure can be expressed in terms of a well-understood algebraic object (here, matrices), properties of that algebraic object (here, determinants being multiplicative) automatically translate into statements about the original structure (here, Fibonacci numbers).  The matrix formulation is not just a different *way* to compute Fibonacci numbers; it is a different *perspective*, and switching perspectives can reveal relationships that were invisible from the original viewpoint.

As a fun aside, there is a famous visual "proof" called the **Fibonacci square paradox** or the **[missing square puzzle](https://en.wikipedia.org/wiki/Missing_square_puzzle)** : an 8×8 square is cut into pieces and rearranged to form what looks like a 5×13 rectangle, apparently creating an extra unit of area out of nowhere.  The apparent paradox works precisely because the two areas differ by exactly 1 - which is Cassini's identity with $n = 6$ : $F(7) \cdot F(5) - F(6)^2 = 13 \cdot 5 - 64 = 1 = (-1)^6$.

### Generalization

Everything above extends cleanly to any linear recurrence with constant coefficients.

For an order-$k$ linear recurrence $a_{n+1} = c_1 a_n + c_2 a_{n-1} + \ldots + c_k a_{n-k+1}$, the companion matrix is $k \times k$ :

```math
C = \begin{bmatrix} c_1 & c_2 & \cdots & c_{k-1} & c_k \\ 1 & 0 & \cdots & 0 & 0 \\ 0 & 1 & \cdots & 0 & 0 \\ \vdots & & \ddots & & \vdots \\ 0 & 0 & \cdots & 1 & 0 \end{bmatrix}
```

Its characteristic polynomial is :

```math
\lambda^k - c_1 \lambda^{k-1} - c_2 \lambda^{k-2} - \ldots - c_k = 0
```

which is exactly the equation you would get by substituting $a_n = \lambda^n$ into the recurrence.  When the $k$ roots are distinct, diagonalization gives a closed form :

```math
a_n = \alpha_1 \lambda_1^n + \alpha_2 \lambda_2^n + \ldots + \alpha_k \lambda_k^n
```

where the constants $\alpha_1, \ldots, \alpha_k$ are determined by the initial conditions.  Fibonacci is the $k = 2$ case, [Tribonacci](https://en.wikipedia.org/wiki/Generalizations_of_Fibonacci_numbers) ($T_{n+1} = T_n + T_{n-1} + T_{n-2}$) is the $k = 3$ case, and so on.

When roots are repeated, the formula picks up polynomial factors in $n$ (so eigenvalue $\lambda$ with multiplicity $m$ contributes terms of the form $\lambda^n, n \lambda^n, n^2 \lambda^n, \ldots, n^{m-1} \lambda^n$).  This parallels how solutions to [linear ODEs](https://en.wikipedia.org/wiki/Linear_differential_equation) gain polynomial factors at repeated roots - the mechanism is the same.

An important related theorem worth knowing the name of : the **[Cayley-Hamilton theorem](https://en.wikipedia.org/wiki/Cayley%E2%80%93Hamilton_theorem)** states that every matrix satisfies its own characteristic polynomial.  That is, if we plug $M$ itself into the characteristic polynomial (treating matrix powers instead of scalar powers), we get the zero matrix.  For our Fibonacci $Q$, Cayley-Hamilton says $Q^2 - Q - I = 0$, or equivalently $Q^2 = Q + I$.  Expanding the entries of both sides recovers the Fibonacci recurrence for each entry of $Q^n$.  The theorem is more useful for abstract arguments than for explicit calculation, but it is the formal statement of why "the companion matrix inherits the recurrence from the polynomial that defines it".

Future problems in this series that involve other linear recurrences may revisit this framework with different companion matrices, but the mechanics are the same.

### Further Reading

The core of this page is one construction - [eigendecomposition](https://en.wikipedia.org/wiki/Eigendecomposition_of_a_matrix) - applied to one family of matrices - [companion matrices](https://en.wikipedia.org/wiki/Companion_matrix).  Those two pages between them cover most of what is above, in more generality and with the proofs written out.

The linear algebra, roughly in the order this page uses it :

- [Matrix (mathematics)](https://en.wikipedia.org/wiki/Matrix_%28mathematics%29) and [linear maps](https://en.wikipedia.org/wiki/Linear_map) - what a matrix *is*, as against what it looks like.
- [Eigenvalues and eigenvectors](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors) - the central article, and a good one; the derivation above uses only its first few sections.
- [Characteristic polynomial](https://en.wikipedia.org/wiki/Characteristic_polynomial) - the tool for finding eigenvalues, and the object this page's key insight is about.
- [Diagonalizable matrix](https://en.wikipedia.org/wiki/Diagonalizable_matrix) - when $M = P D P^{-1}$ is available, and what to do when it is not.
- [Cayley-Hamilton theorem](https://en.wikipedia.org/wiki/Cayley%E2%80%93Hamilton_theorem) - the formal statement of why the companion matrix inherits the recurrence.

The recurrences :

- [Linear recurrence with constant coefficients](https://en.wikipedia.org/wiki/Linear_recurrence_with_constant_coefficients) - the general theory, including the repeated-root case this page only gestures at.
- [Fibonacci sequence](https://en.wikipedia.org/wiki/Fibonacci_sequence) - and specifically its [closed-form expression](https://en.wikipedia.org/wiki/Fibonacci_sequence#Closed-form_expression) and [Binet formula proofs](https://en.wikipedia.org/wiki/Fibonacci_sequence#Binet_formula_proofs), which derive the same result by generating functions and by induction rather than by eigendecomposition.
- [Generalizations of Fibonacci numbers](https://en.wikipedia.org/wiki/Generalizations_of_Fibonacci_numbers) - Tribonacci and the rest of the $k > 2$ cases.
- [Cassini and Catalan identities](https://en.wikipedia.org/wiki/Cassini_and_Catalan_identities) - Cassini generalizes, and the sidebar above only covers the first of the family.
- [Linear differential equations](https://en.wikipedia.org/wiki/Linear_differential_equation) - the continuous analogue, where the same characteristic polynomial appears and repeated roots produce the same polynomial factors.

One point of terminology worth flagging, because the names are nearly identical and the objects are not : this page is about **matrix exponentiation**, meaning $M^n$ for integer $n$.  That is a different thing from the [matrix exponential](https://en.wikipedia.org/wiki/Matrix_exponential) $e^{M}$, which is defined by a power series and is the tool for *continuous* systems rather than discrete recurrences.  They are related - both are made easy by diagonalization, and for the same reason - but searching for one will turn up the other.

### References

Pages that link to this one :

- [Prob 0002 - Even Fibonacci Numbers](Prob-0002-‐-Even-Fibonacci-Numbers) - sections 10 and 11 introduce the matrix exponentiation approach; this page provides the mathematical foundation.
