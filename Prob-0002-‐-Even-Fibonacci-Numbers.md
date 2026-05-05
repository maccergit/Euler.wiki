Another easy problem, but one where a bit of research reveals some interesting solutions, including the use of a provided library.

### 01
Brute force : compute all the Fibonacci numbers up to the limit, and then filter out the odd ones.

A slightly deeper investigation into Python, as this results in a Fibonacci sequence "generator", using the "yield" keyword.  Using a generator allows the function to maintain state across function calls, so we don't need to do that ourselves.  Also, since generators are iterable, we can use them in comprehensions to build lists, sets, other generators, etc...

Modern machines are so fast that again, the sample and the problem do not push the machine very hard - even with a naive approach : around 1.5 and 4 µsec for each case.  Again, we plot out the values way past the original range to see how performance trends - while it's pretty noisy (even when taking the average of 100k runs for each point), it appears to grow logarithmically.  I believe this is because the Fibonacci numbers get sparser as they get larger, but the computation for the next number is fixed time.  Examining the curve for thousands of data points as the limit moves into the quadrillions shows that the curve never stops growing, but the rate of growth decreases.  For many cases, the direct approach is probably "good enough".  Note that in the graph, the range of results only spans about 700 nanoseconds - at this level of resolution, noise becomes significant.

<img src="https://github.com/maccergit/Euler/assets/16789458/95aca998-b787-4f48-93e6-7854a48fa20b" height="400" />

### 02
Optimize the previous approach by taking advantage of the fact that Fibonacci numbers have a repeating pattern of odd-odd-even.  By computing them all, but only returning every 3rd result, we avoid the need for trial division to get the even numbers.  As a result, we get similar results, but about 2x faster : 

<img src="https://github.com/maccergit/Euler/assets/16789458/1d1d41d8-5373-4677-9ff2-d209edec3ed1" height="400" />

### 03
Optimize the previous approach by avoiding generating the odd values altogether - substitute the values for the odd values into the formulas, and then simplify to get : 

```math
\displaystyle E_n = 4E_{n - 1} + E_{n - 2}
```

This is a bit faster, but we still are generating all the previous even values to get to the one we want, and we are seeing diminishing returns by optimizing the current approach : 

<img src="https://github.com/maccergit/Euler/assets/16789458/17109cd8-167c-4a2b-845f-fbfc1f4739c1" height="400" />

### 04
There is a closed form for computing a Fibonacci number without having to compute all the previous ones.  In our case, since we are computing sums, we need all those previous numbers - but it's worth seeing if using the closed form does any better.  So, we use Binet's Formula for computing a Fibonacci number : 

```math
\displaystyle \frac{\phi^n - \upsilon^n}{\sqrt{5}}
```

where : 

```math
\displaystyle \phi = \frac{1 + \sqrt{5}}{2}
```
```math
\displaystyle \upsilon = 1 - \phi
```

However, this assumes we know when to stop.  We can check the result to see if we have hit the limit, or we can derive the index from the formula to get : 

```math
\displaystyle n = \frac{log_e{(limit)} + \frac{log_e{(5)}}{2}}{log_e{(\phi)}}
```

Even though computing the index is complicated, we only need to do it once, instead of running a comparison on every result to see if we have reached the limit.

While this is a much faster approach to generating a single Fibonacci number, building a sum by traversing the ones we need turns out to be a bit slower due to the extra work done to compute each item in the series.  It would be better to get a closed form for the sum of the elements, but that is beyond me (but see below for an update) - the best I was able to do was to compute the sum of the numerators, and then finally divide by $\sqrt{5}$ - the goal being to reduce the number of operations done for each element.  Even pulling as much out of the repeating loop as possible, the end result is still slower than the optimized direct approach.

<img src="https://github.com/maccergit/Euler/assets/16789458/167aee99-6a7d-4367-9dd5-f781e6051466" height="400" />

### 05
The SymPy library includes a function to compute Fibonacci numbers - so let's see if the library has a better way to do things.  Turns out this is a case where "rolling your own" has much better performance - I'm not sure why the library is so slow, unless it is because it is incurring the overhead of doing the math symbolically instead of numerically.

<img src="https://github.com/maccergit/Euler/assets/16789458/30d650f5-3a16-4c12-a6b6-d75c56a44db7" height="400" />

Update : AI analysis says the "symbolic math" theory is mostly wrong.  When called with a concrete integer, `sympy.fibonacci(n)` computes numerically using the fast-doubling identities ($F_{2k} = F_k(2F_{k+1} - F_k)$ and $F_{2k+1} = F_k^2 + F_{k+1}^2$) - that's $O(\log n)$ big-integer multiplications to produce a single $F_n$, a genuinely fast numeric algorithm.  The real slowdown comes from three other sources :

1. **SymPy framework overhead.**  `fibonacci` is a subclass of `sympy.Function`, so every invocation passes through `Function.__new__`, which sympifies the argument, canonicalizes it, checks an internal cache, dispatches to `eval`, and wraps the result as a `sympy.Integer` - tens of microseconds of pure-Python dispatch before any arithmetic happens.  This *is* related to it being a symbolic-math library, but indirectly : the framework is designed to handle general symbolic expressions, so concrete integers pay the same dispatch cost as an expression tree would.

2. **No state reuse between calls** (the biggest factor).  Versions 01 - 03 carry two variables across iterations and do a single addition per step.  Version 05 calls `fibonacci(3)`, then `fibonacci(6)`, then `fibonacci(9)`, and each call starts from scratch and fast-doubles its way up - redoing all the work the previous call already did.  The iterative versions have $O(k)$ total work to reach the first $k$ even terms; version 05 has roughly $O(k \log k)$ big-integer multiplications, on operands that grow with every step.

3. **`sympy.Integer` arithmetic.**  The returned values are `sympy.Integer`, not Python `int`, so even a comparison like `f < limit` goes through `Integer.__lt__` and sympifies `limit` - a small per-operation overhead that adds up across the loop.

The more accurate framing is that SymPy's `Function` dispatch makes every call expensive, and calling `fibonacci(n)` repeatedly for $n = 3, 6, 9, \ldots$ throws away the state reuse that makes the iterative approach cheap.  Libraries built for symbolic manipulation pay a real cost even on purely numeric inputs - a pattern worth remembering when `sympy.isprime`, `sympy.factorint`, and friends show up in later problems.

### 06
Using Google Gemini AI, I was able to prompt it to determine the closed form for the solution.  It would not do it directly - I had to tell it to combine the various formulas, and even then it was not happy about the results until I told it to include the "floor" function. 

```math
Sum = \frac{\phi^{3 \left\lfloor \frac{\ln(\text{limit}) + \frac{1}{2}\ln(5)}{3 \ln(\phi)} \right\rfloor + 2} - \psi^{3 \left\lfloor \frac{\ln(\text{limit}) + \frac{1}{2}\ln(5)}{3 \ln(\phi)} \right\rfloor + 2} - \sqrt{5}}{2\sqrt{5}}
```

Refactoring the resulting code to reduce the number of duplicated operations then results in the fastest solution : 

<img src="https://github.com/user-attachments/assets/fca18071-df0b-4881-91f7-c8303f40a998" height="400" />

### Investigation Into Issues With "float"

While Python has built-in support for arbitrarily large integers, it uses the normal IEEE-754 floating point standard for floats.  This has limited precision (11 bits in the exponent, 52 bits in the mantissa, and a sign bit - total of 64 bits).  This means that when floats are raised to large powers, or very large float values are needed, problems can occur.  We'll discuss the issue of very large float in a later problem - but the loss of precision when raising float to large powers can become an issue when using Binet's formula.

For example, using the limit of "10**17" (note we don't use "1e17" here - that will be a float, and not an integer), the first approach produces an answer of 49597426547377748, but the closed form approach produces 49597426547377888.  They are close, but not the same.

#### 07 decimal.Decimal

One approach to handling floating-point issues is to use the "decimal" package that comes with Python.  While it's convenient and written in "pure python", it does not provide arbitrary precision.  Instead, you tell it the precision you want, and it uses that as its fixed precision.  The default precision is 28 digits, while float has about 16 decimal digits of precision - but the precision is configurable.

It's important to realize that Decimal is not simply an extension of float with more bits.  It's implemented using base-10, and not binary.  Also, it gives great control over how the precision is used.  While calculations can silently truncate if the precision is exceeded, other operations will throw an exception if they require more precision than is available.  Also, "traps" are available to change the behavior of calculations so that they throw exceptions if precision is exceeded, instead of silently returning the wrong result.

For example, changing the closed form to use Decimal allows it to return the correct result when the limit is $10^{17}$.  However, while the correct solution for $10^{30}$ is 727244555616386341839153320976, the Decimal solution returns 727244555616386341839153296895, because the calculations exceeded the default precision.  Also, to display this result, I had to temporarily increase the precision when calling "quantize()" to round the result, as "quantize()" is one of the operations that will throw an exception if the precision is exceeded.  This also means that if I increase the limit even further (until it exceeds the local precision used for quantize), then an exception will be thrown.  However, using traps can make Decimal very picky, to the point where you spend a lot of time dealing with adjusting significant figures to make the calculations run.

<img src="https://github.com/user-attachments/assets/40a0b0a4-24d2-48de-b019-e761fb97f4e6" height="400" />

Using the same algorithm, but using Decimal, we turn the fastest version into the slowest - it runs over 100x slower!

#### 08 mpmath

Another high-precision library is "mpmath".  It also uses fixed precision that can be configured dynamically, and it's also "pure python.  While it does not come with Python, it is what SymPy uses for floats - so it's worth investigating.  Any features or issues with mpmath will also carry through to SymPy.  Its default precision is 15 decimal digits - so a proper comparison requires setting the precision to 28.  It also tends to not throw exceptions when there is a loss of precision (it behaves more like floats in this regard), and will silently produce wrong values when precision is exceeded.  Converting the Decimal version to use mpmath is simply a case of using a slightly different set of API calls, changing the precision of the global context, and removing the local context.  The resulting code is a little bit cleaner - but does not have the same safety as with Decimal.

<img src="https://github.com/user-attachments/assets/c1e3bc46-5046-420a-a5f2-96eb92da50d4" height="400" />

This is almost twice as fast as Decimal.  It still has the problem of returning the wrong answer when the limit is $10^{30}$ - but a simple increase of the precision to 100 allows it to return the correct answer, at the cost of a few extra microseconds.  With the limit of $10^{100}$, the integer version returns an exact value of 12065007678944807420403981310014175239608005638595098371630805388439212255831420630608529497465143520, while the mpmath version with 100 digits of precision returns 1.206500767894480742040398131001417523960800563859509837163080538843921225583142063060852949746514355e+100.  However, changing the precision to 200 gives the correct result and adds about 10 microseconds.

#### 09 gmpy2

So you want arbitrary precision floats AND performance?  The "gmpy2" library is a Python wrapper around the GMP (GNU Multiple Precision) library.  GMP is written in C, and is specially coded to leverage hardware optimizations to be very fast.  Like Decimal and mpmath, it uses a fixed precision that is dynamically configurable.  Like before, this means converting the code just involves coding to a new set of API calls.  Other items to note are that it sets precision in "bits", not "digits" - and it's important to wrap constants with multiple-precision float types to make sure everything is done using the full precision of the library (this trick was suggested by the AI).

In the end, we see similar functionality as before - but more than 3x as fast:

<img src="https://github.com/user-attachments/assets/89fc31f5-65dc-4900-81fc-ce99f62cb13a" height="400" />

### 10

My initial research into Fibonacci solutions did not turn up this approach - it was only after the AI asked "have you tried matrix exponentiation?" that this line of investigation opened up.  Although the technique turns out to be well-known textbook material once you know to look for it, it's a good example of the AI surfacing an entire direction I would not have found on my own.

It's well known that linear recurrence sequences can be represented using a matrix and repeated multiplication.  The matrix is constructed so that each multiplication shifts the current term down into the "previous" slot of a state vector, and uses the recurrence to compute the new term into the top slot — so the state vector always carries the most recent $k$ terms, with the newest on top.  This matrix is called the **companion matrix** of the recurrence.

For Fibonacci, the companion matrix is :

```math
Q = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}
```

and the update step is :

```math
\begin{bmatrix} F(n+1) \\ F(n) \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} F(n) \\ F(n-1) \end{bmatrix}
```

The top row computes $F(n+1) = 1 \cdot F(n) + 1 \cdot F(n-1)$ — the recurrence itself — and the bottom row just carries $F(n)$ down to the "previous" slot for the next step.  Starting from $[F(1), F(0)] = [1, 0]$ and applying $Q$ repeatedly walks us along the Fibonacci sequence one term at a time.  Since each step uses the same $Q$, after $n$ applications we have :

```math
\begin{bmatrix} F(n+1) \\ F(n) \end{bmatrix} = Q^n \begin{bmatrix} 1 \\ 0 \end{bmatrix}
```

Computing the Fibonacci sequence has become matrix exponentiation.  And it turns out $Q^n$ itself has a very clean form — its entries *are* Fibonacci numbers :

```math
Q^1 = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} \quad Q^2 = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix} \quad Q^3 = \begin{bmatrix} 3 & 2 \\ 2 & 1 \end{bmatrix} \quad Q^4 = \begin{bmatrix} 5 & 3 \\ 3 & 2 \end{bmatrix} \quad Q^5 = \begin{bmatrix} 8 & 5 \\ 5 & 3 \end{bmatrix}
```

In general :

```math
Q^n = \begin{bmatrix} F(n+1) & F(n) \\ F(n) & F(n-1) \end{bmatrix}
```

so $F(n)$ can be read directly off the top-right (or bottom-left) entry of $Q^n$.

#### Fast exponentiation

Once we have $Q^n$ as the goal, computing it naively takes $n-1$ matrix multiplications — no better than the iterative approach.  However, it has been known since ancient times that there is a much faster way to compute powers : **exponentiation by squaring**.

The idea is that instead of computing $x^n$ as $x \cdot x \cdot x \cdots x$ with $n-1$ multiplications, we use $x^{2k} = (x^k)^2$ to repeatedly square.  For example, to compute $3^{13}$ :

```
13 in binary = 1101 = 8 + 4 + 1

3^1  = 3                   (given)
3^2  = 3 * 3     =    9    (square the previous)
3^4  = 9 * 9     =   81    (square the previous)
3^8  = 81 * 81   = 6561    (square the previous)

3^13 = 3^8 * 3^4 * 3^1 = 6561 * 81 * 3 = 1,594,323
```

That is 3 squarings plus 2 multiplications to combine the pieces — 5 operations instead of the 12 multiplications the naive approach would need.  The binary representation of the exponent tells us exactly which precomputed powers to combine : a 1 in bit position $k$ means we include $x^{2^k}$ in the product.  The savings grow very quickly as $n$ grows — computing $3^{1000000}$ this way takes about 20 squarings plus up to 20 multiplications (roughly 40 ops total), instead of a million.

Exponentiation by squaring works for anything with an associative multiplication : integers, floats, polynomials, modular residues (this is the core of RSA), and — crucially for us — matrices.

#### Combining them

Matrix multiplication is associative, so exponentiation by squaring applies directly to $Q$.  To compute $Q^n$, we repeatedly square to build up $Q^1, Q^2, Q^4, Q^8, \ldots, Q^{2^k}$, and then multiply the appropriate pieces together based on the binary representation of $n$.

The number of matrix multiplications is $O(\log n)$ — roughly the number of bits in $n$.  Each 2×2 matrix multiplication is a fixed number of integer operations (8 multiplications and 4 additions in the general case, though the symmetric structure of $Q^n$ allows a version that tracks only two independent values and saves a few ops).  So the overall algorithm performs $O(\log n)$ integer multiplications, working on integers that grow with $n$ — but that growth is something we pay for no matter which approach we use, since $F(n)$ has roughly $0.209 \cdot n$ decimal digits.

The observation that lets us skip computing a sum at all is that $F(3) + F(6) + F(9) + \ldots + F(3k) = \frac{F(3k+2) - 1}{2}$ — a standard Fibonacci identity.  So the entire "sum of even Fibonacci numbers up to the limit" reduces to : find the largest $k$ such that $F(3k) \le \text{limit}$, compute $F(3k+2)$ via matrix exponentiation, subtract 1, and divide by 2.  Since the quotient is always exact (the numerator is always even), this stays in pure Python `int` arithmetic throughout — no float, no `Decimal`, no `mpmath`, no precision knobs.

Benchmarks at the problem's scale (same machine, run in a single session for a fair comparison) :

```
Version   limit=100    limit=4,000,000   Notes
01        1.21 µs      3.09 µs           brute-force generator + filter
02        0.65 µs      1.48 µs           skip-by-3 generator
03        0.58 µs      1.29 µs           E_n = 4 E_{n-1} + E_{n-2}
04        1.39 µs      2.51 µs           Binet (float), sum each 3rd term
06        0.58 µs      0.58 µs           closed-form sum (float)
10        3.52 µs      4.71 µs           matrix exp + exp-by-squaring (int)
```

So at the problem's scale, matrix exponentiation is *fast, but not fastest*.  Version 06's closed-form-of-the-sum wins - it's evaluating a single algebraic expression in C-backed float math, while version 10 is doing ~10 Python-level 2×2 matrix multiplies (~80 integer multiplies + tuple allocations).  Python's per-operation overhead dominates the $O(\log n)$ advantage at limits this small.

The story changes dramatically at very large limits :

```
Limit         03 iterative    10 matrix-exp    ratio
10^100        29.8 µs         11.8 µs          2.5x
10^1000       470.7 µs        51.1 µs          9.2x
10^10000      28,741 µs       2,502 µs         11.5x
```

Past roughly $10^{100}$, the $O(\log n)$ character of matrix exponentiation takes over.  And unlike versions 04, 06, 07, 08, and 09, version 10 is exact at every limit - there is nothing to tune, no precision to configure, no silent-wrong-answer surprise.  The assertions for $10^{17}$, $10^{30}$, and $10^{100}$ all pass without any setup.

So the real case for this approach is not "faster than 06" - at the problem's scale, it isn't.  The case is :

1. **Correct at any scale, without configuration.**  No precision knobs to set, no silent wrong answers.
2. **$O(\log n)$ scaling.**  Handles limits that make iterative approaches impractical.
3. **Pure integer arithmetic.**  Composes cleanly with Python's unbounded-integer support - no "how much precision do I need?" question ever has to be asked.

<img src="images/prob0002-10.png" height="400" />

### 11

Also AI-driven : while discussing section 10's implementation, the AI pointed out that $Q^n$ is symmetric - the top-right and bottom-left entries are always equal (both are $F(n)$) - and suggested rewriting the 2×2 matrix multiply to track only the two independent values.  Like section 10, this is textbook material once you know to look (the resulting formulas are the standard "Fibonacci fast doubling identities"), but was not something I had on my radar until the AI surfaced it.

Concretely : the optimization replaces the matrix multiply (8 integer multiplies + 4 additions + tuple construction per step) with three multiplies and a few additions, no allocations.  The algorithmic shape stays identical - it's still exponentiation-by-squaring, still $O(\log n)$ - only the constant factor shrinks.

Expanding $Q^{2k} = (Q^k)^2$ term-by-term and simplifying using the symmetry gives the standard **Fibonacci doubling identities** :

```math
F(2k) = F(k) \cdot (2 F(k+1) - F(k))
```

```math
F(2k+1) = F(k)^2 + F(k+1)^2
```

The implementation walks the bits of $n$ from high to low, carrying a pair $(a, b) = (F(m), F(m+1))$ where $m$ is the integer formed by the bits seen so far.  For each new bit, both $F(2m)$ and $F(2m+1)$ are computed from $(a, b)$ using the identities above, then the new bit decides whether the state becomes $(F(2m), F(2m+1))$ (bit 0) or $(F(2m+1), F(2m+2))$ (bit 1).  The loop runs $O(\log n)$ times — same as matrix exponentiation — but each iteration does far less work.

At the problem's scale (same machine, same session, 100k iterations) :

```
Version   limit=100    limit=4,000,000   Notes
03        0.59 µs      1.28 µs           E_n = 4 E_{n-1} + E_{n-2}  (iterative)
06        0.61 µs      0.58 µs           closed-form sum (float)
10        3.48 µs      4.57 µs           2x2 matrix exp (int)
11        0.83 µs      1.10 µs           two-value fast doubling (int)
```

11 is now in the same league as 03 and 06 - only about 2x slower than the closed-form 06, and actually *faster than* the iterative 03.  The ~4x speedup over 10 matches the expected reduction in constant factor (fewer multiplies, no tuple allocations).

At very large limits :

```
Limit         03            10            11            11 vs 03      11 vs 10
10^100        26.5 µs       18.5 µs       2.5 µs        11x faster    7x faster
10^1000       467 µs        65 µs         15 µs         31x faster    4x faster
10^10000      28,327 µs     2,684 µs      571 µs        50x faster    5x faster
```

At $10^{10000}$, 11 is 50x faster than iterative 03 and 5x faster than 10.  It retains all of 10's advantages - pure integer arithmetic, exact at every limit, no precision tuning - and now beats every other version past roughly $10^{17}$ (the point where float-based closed forms start silently returning wrong answers).

The takeaway : for limits inside what float can handle, version 06's single-expression closed form is still unbeatable.  For anything past that - and especially for truly large limits like $10^{1000}$ or $10^{10000}$ - version 11 is the right tool.  It's the first version that is *both* asymptotically optimal ($O(\log n)$) *and* has a small enough constant factor to be competitive at the problem's 4-million scale.

<img src="images/prob0002-11.png" height="400" />

### 12

Re-implement the matrix exponentiation approach using `numpy`.  This is the first problem in the series to introduce `numpy`, so the section will include a short preface : what `numpy` is (a C-backed library for array and matrix operations, the workhorse of scientific computing in Python), when its vectorized operations pay off, and what trade-offs it carries (fixed-width numeric dtypes, overhead per call, no native big-integer support).  We'll then compare the `numpy` version against the roll-our-own versions from sections 10 and 11, which will let us see whether the C-backed matrix multiply beats pure-Python implementations at these sizes — or whether Python's native big-integer arithmetic keeps us ahead (similar dynamic to the SymPy result in section 05).

_TODO : preface, numpy implementation, benchmark, comparison with sections 10 and 11, graph, analysis._

### 13

Derive Binet's formula from the matrix form.  This closes the loop between section 04 (where Binet's formula appeared as a separate closed-form construction) and section 10 (where matrix exponentiation gave an $O(\log n)$ iterative algorithm).  The bridge is **diagonalization** : finding the eigenvalues and eigenvectors of $Q$, writing $Q = P D P^{-1}$ where $D$ is diagonal, and observing that $Q^n = P D^n P^{-1}$ — and raising a diagonal matrix to a power is trivial (just raise each diagonal entry).

The characteristic equation of $Q$ is $\lambda^2 - \lambda - 1 = 0$ — which *is* the Fibonacci recurrence with $\lambda^n$ substituted in.  Its roots are $\varphi$ and $\psi$, the same constants that appeared in Binet's formula.  Reading off the top-right entry of $Q^n$ after diagonalization produces Binet's formula directly :

```math
F(n) = \frac{\varphi^n - \psi^n}{\sqrt{5}}
```

So the matrix-exponentiation approach and Binet's closed form aren't two different techniques — they're the same underlying structure viewed through two lenses (iteration vs. diagonalization).  The section will walk through finding eigenvalues via the characteristic polynomial, the connection between the characteristic polynomial and the recurrence itself, and the diagonalization step in enough detail that the derivation is followable without a prior linear-algebra course.

_TODO : eigenvalue / eigenvector derivation, diagonalization of $Q$, derivation of Binet's formula, discussion of the Cassini identity as a side benefit of $\det(Q^n) = (-1)^n$._

NOTES

If future problems include a need to compute Fibonacci numbers, then the optimized code should be refactored out to the "utils" project.

The O(log n) behavior of the iterative approach is nearly horizontally flat for very large limits (such as $10^{10000}$) - so that such limits still produce a result in under a second - whereas the closed form approach was very difficult to get right.  While still faster than iterative (mpmath version with precision of 15000 was able to produce result for $10^{10000}$ in 31 msec), it might not be worth the effort unless the limits are staggeringly large.
