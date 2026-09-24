*A reference for how large-integer multiplication actually works : what a Python `int` is underneath, the algorithms used to multiply them, and why the cost is not what the pencil-and-paper method suggests.  Everything here is measured on this machine rather than quoted.*

This page collects the material behind a result in [Prob 0005](Prob-0005-‐-Smallest-Multiple) section 14, where reordering the *same* set of multiplications - not removing a single one of them - made the solution 19.7x faster.  That is a strange thing to be true, and explaining it needs more background about Python's integers than belongs in a problem writeup.  See the [References](#references) section at the bottom for the list of problem pages that link here.

The starting point was the observation that Python's `int` "just works" at any size, which is true, and which turns out to be hiding three different [multiplication algorithms](https://en.wikipedia.org/wiki/Multiplication_algorithm) and a specific threshold between two of them.  That Wikipedia page is the hub for this whole topic and is worth reading alongside this one - everything below is a walk through its ladder of algorithms, with measurements from this machine attached.

### The question this page answers

Python lets you write this and get the right answer :

```python
>>> 2**10000 * 3**10000
```

No declarations, no overflow, no library import.  That convenience is doing a lot of work, and the cost of it is invisible until a problem gets big enough for the cost to be the whole problem.  Three questions, in order :

1. What *is* a Python `int`, physically, when it has ten thousand digits?
2. What algorithm does `*` use on it - and is there more than one?
3. Why would the *order* in which a set of numbers is multiplied change the total time, when the set of multiplications is identical?

The third is the one that matters in practice, and it is the last to make sense, so it comes last.

### Background : what "[arbitrary precision](https://en.wikipedia.org/wiki/Arbitrary-precision_arithmetic)" actually means

A C `long` is a fixed number of bits in a register - 64 of them, and if a result needs a 65th bit, that bit is silently discarded.  A Python `int` is a heap-allocated object holding a *variable-length array of digits*, plus a count of how many there are and a sign.  Growing a Python `int` means allocating a longer array, so there is no size at which it silently wraps; it stops only when the machine runs out of memory.

Python will tell you the layout :

```python
>>> import sys
>>> sys.int_info
sys.int_info(bits_per_digit=30, sizeof_digit=4, default_max_str_digits=4300,
             str_digits_check_threshold=640)
```

So the digits are **30 bits each**, stored in 4-byte slots.  Two things about that are worth pausing on.

First, 30 and not 32 or 64.  The reason is that the multiplication algorithm needs to multiply two digits together and hold the result without losing anything.  Two 30-bit digits multiply to at most 60 bits, which fits in a 64-bit machine word with room left over to accumulate carries.  Two 32-bit digits would multiply to 64 bits with no room for the carry, and two 64-bit digits would need a 128-bit product that C does not portably provide.  30 bits is the largest size that keeps every intermediate value inside one ordinary machine word.

Second, and this is the important part : the digits are 30 bits, **not 1 bit**.  A number with a million bits is not a million things to CPython, it is about 33,000 digits.  Everything below is counted in those 30-bit digits, because that is the unit the algorithms actually work in.

### Schoolbook : the pencil-and-paper method is the real algorithm

Here is the method everyone learns in primary school, applied to $5678 \times 1234$ :

```
        5678
      × 1234
      ------
       22712      <- 5678 × 4
      17034       <- 5678 × 3, shifted one place
     11356        <- 5678 × 2, shifted two places
    5678          <- 5678 × 1, shifted three places
    -------
     7006652
```

For every digit of the second number, multiply the whole first number by that digit, shift it into position, and add the rows up.  That is not merely *like* what a computer does - it is precisely what CPython does, with two differences: the base is $2^{30}$ instead of 10, and the shift is by 30 bits instead of one decimal place.

The binary shift-and-add method is the same algorithm again, with base 2.  For each 1-bit in the second number, shift the first number left by that bit position and add.  It is correct, and it is what you would build out of logic gates, but in software it is a poor choice: it does one pass per *bit* rather than one per 30-bit digit, so it does roughly 30 times as many steps to accomplish the same thing.  The point of the large base is to hand each digit-by-digit multiply to the CPU's hardware multiplier, which does a 30×30-bit product in a single instruction.  Using base 2 would throw that hardware away.

The cost is the same in any base.  An $n$-digit number times an $m$-digit number needs $n \times m$ digit multiplies, so multiplying two numbers of the same size $n$ costs

```math
\displaystyle \Theta(n^2)
```

Doubling the size of both operands quadruples the work.  That is the exponent to beat, and it is worth confirming that it is really there before trying to beat it.  Timing balanced multiplies from 20 to 69 digits, with the interpreter's fixed dispatch cost (measured at 15.3 nsec) subtracted out :

|digits each|bits|time|
|---|---|---|
|20|595|238 nsec|
|25|745|352 nsec|
|30|895|482 nsec|
|35|1045|833 nsec|
|40|1195|1045 nsec|
|50|1495|1507 nsec|
|60|1795|2076 nsec|
|69|2065|2709 nsec|

A least-squares fit of $\log t$ against $\log(\text{digits})$ over those points gives an exponent of **2.003**.  That is schoolbook multiplication, doing exactly what the analysis says, with no surprises.

Note the deliberate stopping point of 69 digits.  That is not arbitrary, and the reason arrives shortly.

### Sidebar : the slide rule, and why it doesn't work

There is an old and genuinely appealing idea for avoiding all of this : since

```math
\displaystyle \log(xy) = \log x + \log y
```

take the logarithm of both numbers, *add* them - addition being linear-time and trivially cheap - and take the antilog of the sum.  Multiplication reduced to addition.  This is exactly how a [slide rule](https://en.wikipedia.org/wiki/Slide_rule) works, and how multiplication was done with printed [log tables](https://en.wikipedia.org/wiki/Mathematical_table) for three hundred years.

It is worth taking seriously, because the objection that it is fiddly to find logs and antilogs turns out to be the entire problem, and quantifying it is instructive.

Try it in floating point on two 200-bit numbers :

```python
exact = a * b
approx = math.exp(math.log(a) + math.log(b))
```

```
exact : 1416208149413472816044607245851102500763052225908859799810492132216651320973...
log   : 1416208149413477497137554082885513844879710211395110959268148039225629006176...
                      ^
121 digits in the answer, the first 15 agree, the remaining 106 are wrong
```

Fifteen digits, which is exactly what an [IEEE-754 double](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)'s 53-bit mantissa can hold.  The logarithm threw away everything past that before the addition even happened.  The trick does not *approximately* work on big integers - it fails immediately and completely, because a multiplication's answer has as many digits as both inputs combined, and a fixed-size float cannot hold them.

The obvious fix is to compute the logarithms to enough precision.  This is where the idea dies properly, because a logarithm to $N$ digits of precision is far more expensive than an $N$-digit multiplication.  Measured against a plain integer multiply of the same size :

|size|log/antilog route|plain multiply|ratio|
|---|---|---|---|
|100 digits|181.7 µsec|0.22 µsec|**815x**|
|1000 digits|407.4 µsec|5.64 µsec|**72x**|
|10000 digits|9384.3 µsec|274.97 µsec|**34x**|

Always slower, and *still* not exact - you would additionally have to prove the final rounding lands on the right integer.  The ratio shrinks with size because high-precision logarithm routines are themselves built on fast multiplication internally, which tells you the shape of the problem: computing a log costs about $\log N$ multiplications, so the route is permanently a logarithmic factor *worse* than the thing it was trying to replace.  You cannot use multiplication to avoid multiplication.

Hold on to the underlying instinct, though - **transform into a domain where the hard operation becomes an easy one, then transform back** - because it is not wrong.  It is the right idea attached to the wrong transform, and the correct version of it is the fastest known multiplication algorithm.  That is the last section of this page.

### [Karatsuba](https://en.wikipedia.org/wiki/Karatsuba_algorithm) : buying a multiplication with additions

The first improvement on schoolbook waited until 1960, when [Anatoly Karatsuba](https://en.wikipedia.org/wiki/Anatoly_Karatsuba) found it as a 23-year-old student, disproving a conjecture of [Kolmogorov](https://en.wikipedia.org/wiki/Andrey_Kolmogorov)'s that $\Theta(n^2)$ was optimal.  It is elementary enough to do by hand.

Split both numbers in half, in some base $B$ :

```math
\displaystyle x = x_h B + x_l \qquad y = y_h B + y_l
```

Multiplying out gives three coefficients, which look like they need four half-size multiplications :

```math
\displaystyle xy = \underbrace{x_h y_h}_{a} B^2 + \underbrace{(x_h y_l + x_l y_h)}_{\text{middle}} B + \underbrace{x_l y_l}_{b}
```

The trick is that the middle coefficient can be had from $a$ and $b$ plus **one** more multiplication instead of two, because

```math
\displaystyle (x_h + x_l)(y_h + y_l) = x_h y_h + (x_h y_l + x_l y_h) + x_l y_l
```

so subtracting $a$ and $b$ from that single product leaves exactly the middle term.  Three half-size multiplications, not four - at the cost of a few extra additions and subtractions, which are linear-time and therefore nearly free.

Worked through on $5678 \times 1234$ with $B = 100$, so $x_h = 56$, $x_l = 78$, $y_h = 12$, $y_l = 34$ :

```
a      = 56 × 12                 = 672
b      = 78 × 34                 = 2652
middle = (56+78) × (12+34) - a - b
       = 134 × 46 - 672 - 2652
       = 6164 - 3324             = 2840

xy     = 672·10000 + 2840·100 + 2652
       = 6720000 + 284000 + 2652 = 7006652
```

Three two-digit multiplies where the schoolbook method used four, and the same answer.

Applied recursively, the recurrence is $T(n) = 3T(n/2) + \Theta(n)$, which by the [master theorem](https://en.wikipedia.org/wiki/Master_theorem_%28analysis_of_algorithms%29) gives

```math
\displaystyle T(n) = \Theta\left(n^{\log_2 3}\right) = \Theta\left(n^{1.58496\ldots}\right)
```

A reference implementation, which agrees with CPython's own `*` at every size tested :

```python
def karatsuba(x, y, cutoff = 64):
    if x.bit_length() <= cutoff or y.bit_length() <= cutoff:
        return x * y                      # small enough - schoolbook
    n = max(x.bit_length(), y.bit_length()) // 2
    mask = (1 << n) - 1
    xh, xl = x >> n, x & mask
    yh, yl = y >> n, y & mask
    a = karatsuba(xh, yh, cutoff)
    b = karatsuba(xl, yl, cutoff)
    c = karatsuba(xh + xl, yh + yl, cutoff) - a - b
    return (a << (2 * n)) + (c << n) + b
```

Two things about the structure are worth noting.  The `cutoff` is not optional - below some size the bookkeeping costs more than the multiplication it saves, and every real implementation has such a threshold.  And the [divide-and-conquer](https://en.wikipedia.org/wiki/Divide-and-conquer_algorithm) shape is the same shape as [fast exponentiation](https://en.wikipedia.org/wiki/Exponentiation_by_squaring), which is a reasonable thing to have guessed at: both halve the problem and recombine.  The difference is *what* gets halved.  Fast exponentiation halves the **exponent**, turning $n$ multiplications into $\log n$ of them.  Karatsuba halves the **digits** of a single multiplication.  They compose rather than compete - fast exponentiation calls multiplication, and whichever multiplication algorithm is underneath is what it gets.

### [Toom-Cook](https://en.wikipedia.org/wiki/Toom%E2%80%93Cook_multiplication) : the same trick, generalised

Karatsuba splits into 2 parts and uses 3 multiplications. The obvious question is whether splitting into 3 parts does better, and it does : **Toom-Cook**, splitting into 3, needs 5 multiplications instead of the naive 9, for

```math
\displaystyle \Theta\left(n^{\log_3 5}\right) = \Theta\left(n^{1.46497\ldots}\right)
```

The clean way to see why - and the way that makes the next section inevitable - is to stop thinking about numbers and think about **polynomials**.  A number written in base $B$ *is* a polynomial evaluated at $B$ :

```math
\displaystyle 5678 = 5 \cdot 10^3 + 6 \cdot 10^2 + 7 \cdot 10 + 8 \quad\longleftrightarrow\quad p(t) = 5t^3 + 6t^2 + 7t + 8
```

Multiplying two numbers is multiplying their polynomials and then evaluating at $B$ (the carries are just the evaluation tidying up).  And a polynomial of degree $d$ is completely determined by its values at $d+1$ points.  So the whole family of algorithms is one strategy :

1. **Evaluate** both input polynomials at a handful of cheap points.
2. **Multiply** the values pointwise - these are small multiplications of numbers, not polynomials.
3. **[Interpolate](https://en.wikipedia.org/wiki/Polynomial_interpolation)** the product polynomial back from those values.

Karatsuba is this with three points ($t = 0$, $t = 1$, and $t = \infty$, meaning the leading coefficient) - which is why it needs exactly three multiplications for a product of degree 2.  Toom-3 uses five points.  Toom-$k$ uses $2k-1$ points and gives $\Theta(n^{\log_k (2k-1)})$, an exponent that keeps falling as $k$ rises: 1.585, 1.465, 1.404, 1.365, ...

That looks like a free lunch, but it is not, because the interpolation step gets rapidly worse.  Recovering the coefficients means solving a linear system whose constants grow with $k$, and the additions, divisions by small constants, and cancellations eventually swamp the multiplications saved.  In practice implementations stop around Toom-3 or Toom-4 and then switch to something else entirely.

### [Fast Fourier transform](https://en.wikipedia.org/wiki/Fast_Fourier_transform) : the slide rule, done right

The exponent falls as more evaluation points are used, and the cost is that evaluation and interpolation get harder.  So: is there a set of points at which evaluating a polynomial is *cheap*?

There is, and that is the Fast Fourier Transform.  Evaluating a degree-$N$ polynomial at the $N$ complex roots of unity can be done in $\Theta(N \log N)$ operations for all $N$ points *together* - because those points have a recursive structure the FFT exploits - and interpolating back is the same transform run in reverse.  The middle step is $N$ pointwise multiplications of single values.  Total :

```math
\displaystyle \Theta(N \log N) + \Theta(N) + \Theta(N \log N) = \Theta(N \log N)
```

which is very nearly linear, and far below any Toom-Cook exponent.

Now notice what this actually is.  Evaluation at the roots of unity is a *transform* into a domain where the expensive operation - [convolution](https://en.wikipedia.org/wiki/Convolution_theorem), which is what polynomial multiplication is - becomes the cheap operation of pointwise multiplication; then a transform back.  That is precisely the slide-rule instinct from the sidebar above: change domain, do something easy, change back.  The reason it works here and fails with logarithms is that this transform is **cheap** ($N \log N$, less than the multiplication it replaces, rather than more) and can be made **exact** - practical implementations use a [Number Theoretic Transform](https://en.wikipedia.org/wiki/Discrete_Fourier_transform_over_a_ring), which is the same FFT structure carried out in modular integer arithmetic rather than with floating-point complex numbers, so there is no rounding to reason about at all.

The classical integer version is **[Schönhage-Strassen](https://en.wikipedia.org/wiki/Sch%C3%B6nhage%E2%80%93Strassen_algorithm)** (1971), at $O(n \log n \log\log n)$.  This one is genuinely used - it is the top rung of GMP's ladder, and the measurements further down this page catch it running.

The theoretical state of the art is Harvey and van der Hoeven's $O(n \log n)$ from 2019 (see [computational complexity of mathematical operations](https://en.wikipedia.org/wiki/Computational_complexity_of_mathematical_operations) for where this sits against everything else), which is optimal if a long-standing conjecture holds.  It is also never used, and there is a name for that.

So the ladder, end to end :

|algorithm|year|exponent|used in practice?|
|---|---|---|---|
|schoolbook|antiquity|2|yes - below the cutoffs|
|Karatsuba|1960|1.585|yes|
|Toom-3|1963|1.465|yes|
|Schönhage-Strassen|1971|$\sim n \log n \log\log n$|yes - very large operands|
|Harvey - van der Hoeven|2019|$n \log n$|**no - galactic**|

### Sidebar : galactic algorithms

A **[galactic algorithm](https://en.wikipedia.org/wiki/Galactic_algorithm)** is one with record-breaking asymptotic performance that is never actually used, because the constants hidden inside the big-O are so large that the size at which it wins is a size nobody will ever compute with.  The term is due to Richard Lipton and Ken Regan, on the grounds that such algorithms "will never be used on any data sets on Earth."

Integer multiplication is the canonical example - it is the *first* one Wikipedia's article on the subject reaches for.  Harvey and van der Hoeven's $O(n \log n)$ algorithm is built on a **1729-dimensional Fourier transform**, and the dimension count alone should tell you where this is going : the overhead of setting that up dwarfs any saving until the operands are astronomically large.  (That 1729 is also the [Hardy-Ramanujan number](https://en.wikipedia.org/wiki/1729_%28number%29), the famous smallest sum of two cubes in two different ways - being the dimension of this Fourier transform is now listed among its properties, one mathematical in-joke layered on another.)  The authors are refreshingly direct about it, writing that they "are hopeful that with further refinements, the algorithm might become practical for numbers with merely billions or trillions of digits."

That word *merely* is worth sitting with, because this wiki has a number to compare it against.  The largest value computed anywhere in [Prob 0005](Prob-0005-‐-Smallest-Multiple) is LCM(1..$10^7$), which has **4,342,311 decimal digits** - and that already needs a specialized approach, takes 228 milliseconds with GMP behind it, and is far larger than anything the problem actually asks for.  The fastest known multiplication algorithm does not become useful until the numbers are somewhere between *two and five orders of magnitude bigger than that* - 230x larger at the optimistic end of the authors' estimate, 230,000x at the other.  It is, for every purpose on this wiki and almost certainly for every purpose you will ever have, a theoretical object.

Which is not the same as worthless.  The article makes the fair point that galactic algorithms establish what is possible, and the techniques they introduce often get refined into practical ones later - Schönhage-Strassen itself was once regarded as impractical and is now the top rung of GMP's ladder.  But it is a useful category to have a name for, because "asymptotically fastest" and "fastest" are different claims, and the gap between them can be the width of the observable universe.

The concept turns up elsewhere in these problems.  The [AKS primality test](https://en.wikipedia.org/wiki/AKS_primality_test) is galactic - it is the only known test that is simultaneously polynomial-time, deterministic and unconditionally correct, and nobody uses it, because Miller-Rabin is far faster and its error probability can be driven as low as you like.  And in matrix multiplication, [Strassen's algorithm](https://en.wikipedia.org/wiki/Strassen_algorithm) is practical and genuinely used, but the $O(n^{2.37})$ descendants that hold the asymptotic record are not - which is worth bearing in mind alongside [Matrix Form of Linear Recurrences](Matrix-Form-of-Linear-Recurrences), where the matrices in question are $2 \times 2$ and none of this machinery is remotely relevant.

### What CPython actually implements

CPython implements the first two of those and nothing else : schoolbook, and Karatsuba above a threshold.  No Toom-Cook, no FFT.

The threshold is a compile-time constant, `KARATSUBA_CUTOFF`, set to **70 digits** - and since those digits are 30 bits, that is 2100 bits, or about 632 decimal digits.  Both operands must clear it; the smaller one governs.

That constant is directly observable, and the observation is a pleasing one.  Timing balanced multiplies digit by digit across the boundary, the cost *drops* as the numbers get bigger :

|digits each|bits|time|
|---|---|---|
|68|2035|2667 nsec|
|69|2065|**2881 nsec**|
|**70**|**2095**|**2799 nsec**|
|71|2125|2849 nsec|

Two 70-digit numbers multiply faster than two 69-digit numbers.  Adding a digit to each operand makes the operation cheaper, because it crosses the threshold and a better algorithm takes over.  There is no clearer confirmation that the constant is exactly 70 and that both algorithms are really present.

Above the cutoff the exponent changes to match.  Timing balanced multiplies over a wide range :

|bits each|time|exponent vs previous row|
|---|---|---|
|1024|0.81 µsec||
|2048|2.59 µsec|1.68|
|4096|9.36 µsec|1.85|
|8192|25.15 µsec|1.43|
|16384|77.01 µsec|1.61|
|32768|233.23 µsec|1.60|
|65536|714.18 µsec|1.61|
|131072|2154.40 µsec|1.59|
|262144|6527.79 µsec|1.60|
|524288|19640.83 µsec|1.59|
|1048576|63347.12 µsec|1.69|
|2097152|177429.43 µsec|1.49|
|4194304|596691.03 µsec|1.75|

The individual rows scatter at both ends - the small sizes still carry interpreter overhead and the large ones are long enough to catch scheduler noise - but the middle of the range is remarkably steady at 1.59 - 1.61, and a least-squares fit over the whole table gives **1.600** against Karatsuba's predicted 1.58496.  More usefully, it *stays* at 1.60 all the way out to four million bits - it never drops toward a Toom-Cook or FFT exponent, which is the measurement that confirms CPython has nothing faster to switch to.  For pure Python, $N^{1.585}$ is the floor.

### What GMP implements, measured against it

`gmpy2` wraps [GMP](https://en.wikipedia.org/wiki/GNU_Multiple_Precision_Arithmetic_Library), the GNU Multiple Precision library, which implements the whole ladder - schoolbook, Karatsuba, Toom-3, Toom-4, higher Toom variants, and Schönhage-Strassen - and picks between them on tuned per-architecture thresholds.  Running the same sweep on `gmpy2.mpz` against CPython's `int` (GMP 6.3.0, gmpy2 2.2.1) :

|bits each|CPython `int`|exp|`gmpy2.mpz`|exp|int / mpz|
|---|---|---|---|---|---|
|1024|0.81 µsec||0.12 µsec||6.8x|
|2048|2.59 µsec|1.68|0.33 µsec|1.46|7.8x|
|4096|9.36 µsec|1.85|0.97 µsec|1.56|9.6x|
|8192|25.15 µsec|1.43|3.21 µsec|1.73|7.8x|
|16384|77.01 µsec|1.61|8.66 µsec|1.43|8.9x|
|32768|233.23 µsec|1.60|24.49 µsec|1.50|9.5x|
|65536|714.18 µsec|1.61|66.87 µsec|1.45|10.7x|
|131072|2154.40 µsec|1.59|174.63 µsec|1.38|12.3x|
|262144|6527.79 µsec|1.60|451.74 µsec|1.37|14.5x|
|524288|19640.83 µsec|1.59|1211.40 µsec|1.42|16.2x|
|1048576|63347.12 µsec|1.69|2229.04 µsec|**0.88**|28.4x|
|2097152|177429.43 µsec|1.49|5190.50 µsec|1.22|34.2x|
|4194304|596691.03 µsec|1.75|11465.14 µsec|1.14|**52.0x**|

Three algorithms are visible in that table as plainly as if they were labelled.

Fitted over the middle band, 2048 to 262144 bits, GMP's exponent is **1.489** - which is Toom-Cook's 1.465, not Karatsuba's 1.585.  Fitted over the top band, 524288 to 4194304 bits, it is **1.095** - no polynomial exponent at all; that is the near-linear behaviour of an FFT, and the single row at 1048576 bits where the local exponent drops to **0.88** is the switch happening.  CPython sits at 1.60 across the whole range because it has one algorithm up there and GMP has three.

That is also why the last column grows.  A library that is merely better-optimised gives a constant speedup; 6.8x would stay 6.8x.  Going from 6.8x to 52x across the range is the signature of a *different asymptotic class*, and it will keep widening indefinitely.  This is worth contrasting with the framing in [Prob 0002](Prob-0002-‐-Even-Fibonacci-Numbers) section 09, which attributes GMP's speed to being "written in C" and "specially coded to leverage hardware optimizations".  Both true, and both worth perhaps a 5-10x constant - but the 52x, and everything beyond it, is algorithmic.

### Sidebar : squaring is cheaper than multiplying

CPython special-cases $x \times x$.  In the schoolbook method the digit products $x_i x_j$ and $x_j x_i$ are equal, so half of them can be computed once and doubled; the Karatsuba path has an equivalent shortcut.  Measured, on identically-sized operands :

|bits|`x * x`|`x * y`|ratio|
|---|---|---|---|
|4096|5.11 µsec|8.26 µsec|1.62x|
|32768|152.96 µsec|237.23 µsec|1.55x|
|262144|4273.61 µsec|6697.82 µsec|1.57x|

A consistent ~1.57x, free of charge.  This matters more than it looks, because exponentiation by squaring is mostly *squarings* - so that algorithm collects this discount on nearly every step, on top of reducing the number of multiplications from $n$ to $\log n$.

### Sidebar : the same idea turns up in `str()`

Converting a big integer to decimal is also not free, and for the same reason - decimal conversion is repeated division by powers of 10, which is as size-dependent as multiplication.  CPython guards against it with a default cap :

```python
>>> str(10**5000)
ValueError: Exceeds the limit (4300 digits) for integer string conversion
```

That limit exists because the conversion used to be quadratic, which made `print()` on a large integer a denial-of-service vector.  It is defeatable with `sys.set_int_max_str_digits(0)`, and modern CPython also uses a recursive divide-and-conquer conversion built on top of the fast multiplication described above.  Measured, it now scales at about $N^{1.56}$ - it has inherited the multiplication exponent, which is what you would expect of an algorithm whose inner loop is multiplication.

The practical note for these problems : [Prob 0005](Prob-0005-‐-Smallest-Multiple)'s LCM(1..$10^7$) has 4,342,311 decimal digits, which is three orders of magnitude past the default cap.  It can be computed in a few seconds and cannot be printed without raising the limit first - and `bit_length()` is the cheap way to describe it, since that is a property of the stored representation and needs no conversion at all.

### Why this matters : the shape of the accumulation

All of which brings us back to the result this page exists to explain.

Every algorithm above Karatsuba is a divide-and-conquer scheme that splits **both** operands.  That is a requirement, not a detail.  If one operand is 20 bits, there is nothing to split - no recursion can help, the cutoff is not met, and the multiplication is schoolbook regardless of how enormous the other operand is.  The fast algorithms need two large operands, and a program that never supplies two large operands will never reach them, no matter how large its numbers get.

That is measurable in both directions.  Multiplying a growing number by a *fixed* 20-bit value scales dead linearly - fitted exponents of 0.99 to 1.05 across sixteen-fold growth, which is exactly $\Theta(N \times 1)$ and no better :

|large operand|× 20 bits|exponent|
|---|---|---|
|65536 bits|1.02 µsec||
|131072 bits|2.01 µsec|0.99|
|262144 bits|4.15 µsec|1.05|
|524288 bits|8.49 µsec|1.03|
|1048576 bits|17.18 µsec|1.02|

And holding the large operand fixed at $2^{20}$ bits while growing the small one shows how far from balanced you are allowed to be before anything helps :

|small operand|time|vs the 1-digit case|
|---|---|---|
|1 digit|16.81 µsec|1.0x|
|10 digits|157.21 µsec|9.4x|
|35 digits|559.01 µsec|33.2x|
|69 digits|1120.73 µsec|66.7x|
|70 digits|1145.78 µsec|68.2x|
|140 digits|2128.11 µsec|126.6x|
|1000 digits|7056.31 µsec|**419.7x**|

Up to 140 digits the cost is simply proportional to the small operand's digit count - strictly $n \times m$ schoolbook, with **no discontinuity at 70 digits at all**.  That is worth noticing against the crisp 69-to-70 jump measured earlier: the cutoff applies to *balanced* multiplies.  For a lopsided pair, CPython slices the larger operand into chunks the size of the smaller one (`k_lopsided_mul()`), and that only starts to repay the bookkeeping when the small side is itself several hundred digits - by 1000 digits the cost is 420x rather than the ~1000x schoolbook would demand, a 2.4x saving.

So the requirement is stronger than "both operands past 70 digits".  A running product is not merely failing to reach Karatsuba - it is in the one regime where nothing at all is available to it.

Which makes this loop pathological :

```python
result = 1
for value in values:
    result *= value          # huge × tiny, every time
```

It pairs a growing accumulator with a small value on every iteration.  Every multiplication is lopsided, so every one is schoolbook, and the accumulator is rebuilt at its full current length each time - so if the final answer has $N$ bits, the total work is $\Theta(N^2)$ however good the library underneath happens to be.

A **product tree** fixes it by changing nothing except the order :

```python
while len(values) > 1:
    values = [a * b for a, b in zip(values[::2], values[1::2])] + values[len(values) - len(values) % 2:]
```

Multiply adjacent pairs, then adjacent pairs of the results, and so on up.  The same values are multiplied and the same number of multiplications is performed, but now both operands at every step are about the same size, and the sizes double on each level up the tree.  The upper levels therefore clear the 70-digit cutoff and reach Karatsuba - and the upper levels are where nearly all the bits are.

In [Prob 0005](Prob-0005-‐-Smallest-Multiple) section 14 this takes the measured exponent from $n^{1.95}$ to $n^{1.56}$ and computes LCM(1..$10^7$) in 4.49 seconds instead of 88.  Nothing was removed; the multiplications were merely arranged so that the algorithm CPython already had could be used.

The general rule, which applies to factorials, binomial coefficients, primorials, and any other large product these problems throw up :

> Whenever a large product or sum of products is accumulated into a single variable, ask what the operand sizes look like at each step.  If one side is always small, the fast algorithm is being locked out, and a balanced tree will recover it for free.

And the corollary about ceilings.  A product tree gets you to CPython's floor of $N^{1.585}$.  Getting below that is not a matter of writing better Python - it requires an implementation that *has* Toom-Cook and FFT, which means `gmpy2`, and on the evidence of the table above that is worth another order of magnitude and growing.

### Further Reading

The single best starting point is Wikipedia's [Multiplication algorithm](https://en.wikipedia.org/wiki/Multiplication_algorithm), which covers the whole ladder in one place and goes further into each rung than this page does - long multiplication, the lattice and peasant methods, all of the Toom-Cook variants, and the complexity history.  The individual algorithm pages :

- [Karatsuba algorithm](https://en.wikipedia.org/wiki/Karatsuba_algorithm) - including the proof of the $\log_2 3$ exponent and the recursion in full generality.
- [Toom-Cook multiplication](https://en.wikipedia.org/wiki/Toom%E2%80%93Cook_multiplication) - the evaluate / multiply / interpolate framing used above, with the interpolation matrices written out.
- [Schönhage-Strassen algorithm](https://en.wikipedia.org/wiki/Sch%C3%B6nhage%E2%80%93Strassen_algorithm) - the FFT-based integer multiplication.
- [Fast Fourier transform](https://en.wikipedia.org/wiki/Fast_Fourier_transform) and the [convolution theorem](https://en.wikipedia.org/wiki/Convolution_theorem) - why the transform makes convolution cheap, which is the whole mechanism.
- [Discrete Fourier transform over a ring](https://en.wikipedia.org/wiki/Discrete_Fourier_transform_over_a_ring) - the Number Theoretic Transform, i.e. the FFT done in modular integer arithmetic so that it is exact.
- [Computational complexity of mathematical operations](https://en.wikipedia.org/wiki/Computational_complexity_of_mathematical_operations) - a table putting multiplication next to division, GCD, square root and the rest.
- [Galactic algorithm](https://en.wikipedia.org/wiki/Galactic_algorithm) - why the top of that table is not the top of this page's ladder, and a good short read in its own right.

Background and context :

- [Arbitrary-precision arithmetic](https://en.wikipedia.org/wiki/Arbitrary-precision_arithmetic) - the general topic of which Python's `int` is one implementation.
- [GNU Multiple Precision Arithmetic Library](https://en.wikipedia.org/wiki/GNU_Multiple_Precision_Arithmetic_Library) - what `gmpy2` is wrapping.
- [Exponentiation by squaring](https://en.wikipedia.org/wiki/Exponentiation_by_squaring) - the other divide-and-conquer trick, on the exponent instead of the digits.
- [Slide rule](https://en.wikipedia.org/wiki/Slide_rule) and [mathematical tables](https://en.wikipedia.org/wiki/Mathematical_table) - three centuries of doing it by logarithms, and the sidebar above on why that does not carry over.
- [Anatoly Karatsuba](https://en.wikipedia.org/wiki/Anatoly_Karatsuba) - worth a look for the story: he found this within a week of [Kolmogorov](https://en.wikipedia.org/wiki/Andrey_Kolmogorov) conjecturing at a seminar that $n^2$ could not be beaten, and Kolmogorov wrote it up and published it under Karatsuba's name.

And in CPython itself, `Objects/longobject.c` is readable if you want the ground truth - `x_mul()` is the schoolbook routine, `k_mul()` is Karatsuba, `k_lopsided_mul()` is the unbalanced case discussed in the last section below, and `KARATSUBA_CUTOFF` is declared near the top.

### References

Pages that link to this one :

- [Prob 0005 - Smallest Multiple](Prob-0005-‐-Smallest-Multiple) - section 14 reorders the prime-power product into a balanced tree; this page explains why the reordering is worth 19.7x.
- [Prob 0002 - Even Fibonacci Numbers](Prob-0002-‐-Even-Fibonacci-Numbers) - section 09 introduces `gmpy2` and GMP; this page measures where GMP's advantage actually comes from.  Section 12's "fast fixed-width vs. slow arbitrary-precision" axis is the theme this page puts a number on.
