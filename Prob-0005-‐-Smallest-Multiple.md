This problem describes finding the [Least Common Multiple](https://en.wikipedia.org/wiki/Least_common_multiple) (LCM) of the natural numbers 1..N.  Finding the LCM is well known in math, and there are many approaches to this.

### 01
This can be solved easily by hand.  Since the problem tells us LCM(1..10) is 2520, we just need to add any missing prime factors for the numbers 11..20, and we get 11, 13, 2, 17, and 19.  Note that 2 is included because the powers of 2 in 1..10 are $2^1$, $2^2$, and $2^3$ - but 16 is $2^4$.  The answer is then $2520 \times 2 \times 11 \times 13 \times 17 \times 19$, However, we would like an automated approach that is also general for any limit.
### 02
The direct trial division approach can still be optimized by realizing that the result will need to be a multiple of 2520, allowing us to skip the intervening 2519 numbers for each trial : 

<img src="https://github.com/maccergit/Euler/assets/16789458/b69b643d-66ef-49f0-bd31-ed243be4d162" height="400" />

### 03
We can use the same approach as before, but take the optimization even further by using the LCM found so far, instead of just using 2520 : 

<img src="https://github.com/maccergit/Euler/assets/16789458/504f6140-80dc-4f90-b9ed-2e7b89646e5f" height="400" />

While this is much faster than the previous approach, it still does not take long before it is too slow to provide results for larger limits : 

<img src="https://github.com/maccergit/Euler/assets/16789458/50e8fc12-8dcf-4edb-8fcf-a44eaa2564a0" height="400" />

### 04
A more efficient approach is to factor the numbers 1..limit, and then use these to compute the LCM.  While factoring is more difficult (aka "slower") than trial division, we only need to factor a much smaller range of numbers.  By using a Python dictionary keyed by prime factors found, we can also keep track of the exponent needed for that prime - and then do the necessary multiplication at the end.  This ends up being much faster than the most optimized trial division approach : 

<img src="https://github.com/maccergit/Euler/assets/16789458/b162f68d-08b7-46c7-8c84-69d3b95e6931" height="400" />

This allows us to scale to much larger limits : 

<img src="https://github.com/maccergit/Euler/assets/16789458/a1d08aec-bf8b-4376-8556-94d9216644ef" height="400" />

At this point, you may be asking why we would need to scale to such large limits.  Consider adding fractions with unequal denominators - the first step is to find the lowest common denominator, which is the LCM of the denominators.  Now consider adding elements of a series (such as a [Taylor series](https://en.wikipedia.org/wiki/Taylor_series) or a Maclaurin series expansion of a function).  These are often fractions, and computing the series to desired accuracy may require adding a large number of fractions with different denominators - thus the need to compute the LCM of a large set of numbers.

### 05
SymPy includes an integer LCM function for an arbitrary number of arguments, so we don't need to roll our own.  It's also pretty fast : 

<img src="https://github.com/maccergit/Euler/assets/16789458/7a145305-4f63-493e-9c96-e81c0731d004" height="400" />

### 06
NumPy also includes an LCM function.  However, it only operates on 2 arguments at a time (although being an array processing library, the arguments can be more than just scalars).  Numpy also includes the "reduce()" ufunc that allows reduction of an array or iterable along an axis, repeatedly applying the indicated function to each element.  This turns out to be even faster than the SymPy version :  

<img src="https://github.com/maccergit/Euler/assets/16789458/211bbb63-56e5-4b1d-b0db-c2974ecf5696" height="400" />

### 07
Returning to factoring to find the LCM, but using the fastest factoring we have found so far (pyprimesieve), we do much better than the brute force factoring - but not as good as the libraries :  

<img src="https://github.com/maccergit/Euler/assets/16789458/505d63e7-84e6-4117-b6f2-429b494aa9e6" height="400" />

### 08
Some research reveals that another way to find the LCM is to use the [greatest common divisor](https://en.wikipedia.org/wiki/Greatest_common_divisor) (GCD) : 

```math
\displaystyle lcd(a,b) = \frac{ab}{gcd(a,b)}
```

This works because the GCD is the product of the common set of prime factors in both arguments.  The product of both arguments provides two copies of the factors in the GCD, along with one copy each of the prime factor unique to each argument.  Dividing by the GCD cancels out one of the copies of the GCD in the numerator, leaving the product of the GCD and the unique prime factor for each argument - which is the LCM.  This turns the problem into how to find the GCD, which is another well studied problem.

One of the earliest computational algorithms was recorded by Euclid at ~300BC and is called [Euclid's Method](https://en.wikipedia.org/wiki/Euclidean_algorithm), although it's believed the algorithm was well known before that time.  This algorithm is the center of many areas of mathematics, and the original version has been improved upon - the improved version using modulo arithmetic is the version shown here : 

```math
\displaystyle gcd(a,b) = \begin{dcases}
                           a & b = 0 \\
                           gcd(b,a \bmod b) &
                         \end{dcases}
```

This results in better times than the best factoring approach, but is still slower than the library versions : 

<img src="https://github.com/maccergit/Euler/assets/16789458/37d3cad1-0dc7-4bc5-8ac3-5fe49821c922" height="400" />

### 09
The standard libraries include a GCD function - perhaps that can be used to improve the GCD version of the code...and it does, but still slower than NumPy : 

<img src="https://github.com/maccergit/Euler/assets/16789458/90d26b18-5a2d-4e19-b4c0-dca73f8ea579" height="400" />

### 10
Since Python 3.9, the standard libraries also include their own LCM function that almost as fast as NumPy : 

<img src="https://github.com/maccergit/Euler/assets/16789458/b97f82ae-fef8-4e3c-b835-3f408b2bd836" height="400" />

The big question is how does the NumPy version scale on larger limits compared to the math library version : 

<img src="https://github.com/maccergit/Euler/assets/16789458/e3502750-d05f-42dc-89a6-8ae1c21b377c" height="400" />
<img src="https://github.com/maccergit/Euler/assets/16789458/c70c6dbd-2767-47bc-8928-76592c798aaf" height="400" />

NumPy is the clear winner - and further exploration shows what appears to be linear scale even up to a limit of 10 million, running in under 2 seconds.

### Investigation Into NumPy and Large Integers

The conclusion above should raise an eyebrow, because we have met it before.  In [Prob 0002](Prob-0002-‐-Even-Fibonacci-Numbers), sections 12a and 12b used NumPy for matrix exponentiation and looked perfectly correct at the problem's scale - right up to the point where they silently returned a *negative* answer, because NumPy had been doing the whole computation in `int64` and the Fibonacci entries had outgrown it.  Sections 12c and 12d fixed the correctness by switching to `dtype = object`, at the cost of every bit of the performance that made NumPy attractive in the first place.

That is exactly the shape of the situation here.  Section 06 calls `numpy.lcm.reduce()`, and LCM(1..n) is a function that grows *very* fast - so the suspicion is that section 06 has the same defect, and that the "clear winner" verdict was measured on wrong answers.  It is worth checking rather than assuming, so we scan upward and compare NumPy against `math.lcm` at every limit.

The suspicion is correct.  The first wrong answer appears at a limit of **43** :

```
limit = 42 : 219060189739591200     (correct)
limit = 43 : -9027155914907130016   (NumPy)
             9419588158802421600    (correct)
```

The negative sign is the giveaway, and the arithmetic is worth doing explicitly.  43 is prime, so LCM(1..43) is just $43 \times \text{LCM}(1..42)$.  LCM(1..42) occupies 58 bits, and multiplying by 43 adds $\log_2{43} \approx 5.43$ bits, landing the result at 64 bits - which is one bit too many.  A signed `int64` tops out at $2^{63} - 1 = 9223372036854775807$, and the true answer 9419588158802421600 exceeds that by only about 2% :

```math
\displaystyle 9419588158802421600 - 2^{64} = -9027155914907130016
```

which is precisely what NumPy reported.  Textbook two's-complement wraparound, and it happens with **no warning of any kind** - the value is simply wrong from limit 43 onward.  Section 06's assertion only tests `solution(10) == 2520`, so nothing in the existing test caught it.  This is the same lesson as the `solution(36)` edge case in [Prob 0003](Prob-0003-‐-Largest-Prime-Factor) : an assertion that only exercises the sample value tells you very little.

The escape hatch from Prob 0002 does work here.  Feeding `lcm.reduce()` an `object`-dtype array holds Python `int` objects instead of machine integers, so there is no overflow, and the results are correct at 43, 100, and 1000 :

```python
a = np.array(range(2, limit + 1), dtype = object)
np.lcm.reduce(a)        # correct at any limit
```

But now compare the three against each other, and the real story appears (µsec) :

|limit|NumPy `int64`|NumPy `object`|`math.lcm`|`int64` correct?|
|---|---|---|---|---|
|20|1.47|1.18|0.48|yes|
|42|2.78|2.41|1.38|yes|
|100|5.41|6.65|5.15|**no**|
|1000|61.44|230.26|220.35|**no**|
|10000|717.93|20427.11|20374.37|**no**|

Two things fall out of this table, and both of them dismantle section 10's verdict.

First, **NumPy was never actually the fastest.**  In the only rows where its answer is correct - limits 20 and 42 - `math.lcm` beats it by roughly 2 - 3x.  The original comparison had it winning because it was being timed against `math.lcm` at limits where NumPy had stopped computing the right thing.

Second, and more interesting : **once NumPy is forced to be correct, its speed advantage vanishes entirely.**  At limit 10000 the `object` version takes 20427 µsec against `math.lcm`'s 20374 - a dead heat, and if anything slightly slower.  That is not a coincidence.  An `object`-dtype array is a block of pointers to Python integers, so every multiply dispatches into exactly the same CPython bignum routines `math.lcm` uses, with NumPy's per-call overhead stacked on top.  There is nothing left of the C-level array processing that makes NumPy fast; we are paying its dispatch cost for none of its benefit.

Which means the `int64` column was never measuring the problem we posed.  It was fast *because* it was wrong.  Wrapping around inside a 64-bit register costs the same whether the true answer needs 64 bits or 64 million, so the fixed-width version was quietly skipping all the work that makes this problem hard.  The claim about the limit of 10 million makes the point vividly - NumPy does return an answer in about 1.1 seconds :

```
np.lcm.reduce(range(2, 10_000_001)) = 1106056739033186304
```

That is a 19-digit number.  The true value of LCM(1..10⁷) has **14,424,844 bits - 4,342,311 decimal digits**.  No amount of clever scaling was ever going to fit that into a 64-bit register in 1.1 seconds; the "linear scale to 10 million" was a measurement of how long it takes to do the wrong arithmetic 10 million times.

So section 10's conclusion has to be withdrawn : **NumPy is not the right tool for this problem at all.**  For any limit at or above 43 it is wrong, and the one configuration that makes it right is no faster than the standard library.  This is the same fast-fixed-width versus slow-arbitrary-precision axis that ran through all of Prob 0002 - and once again, every approach here sits somewhere on it.

That, however, is the useful part.  Forcing NumPy to be correct tells us where the cost of this problem actually lives : not in the loop, not in the library dispatch, but in **bignum multiplication on a result with $\Theta(n)$ bits**.  Every approach from section 04 onward has been some variation on "do $n$ operations, each on a number that keeps growing", and they all converge to the same wall because they are all paying that same bill.

So the way to go faster is not a faster library or a tighter loop.  It is to *do less bignum arithmetic* - and that means asking what the answer is actually made of, rather than grinding toward it one value at a time.  That is where the next sections go.

### 11
Every approach from section 04 onward walks the range 2..limit performing one operation per value, against a running result that keeps growing.  Section 04 got as far as noticing that only the prime factors matter, and tracked the highest exponent of each - but it still factored every value in the range to find them.  The sections after it abandoned factoring entirely in favour of GCD, which is faster per step but is back to one step per value.

Step back and ask what the answer is actually made of.  A number divisible by everything in 1..limit must contain each prime that appears anywhere in the range, raised to the highest power that appears.  Nothing more is needed, and nothing less will do - so the answer *is* that product, and can be written down directly :

```math
\displaystyle \text{LCM}(1..n) = \prod_{p \le n \text{ prime}} p^{\lfloor \log_p{n} \rfloor}
```

The exponent is simply how many times $p$ fits into $n$ multiplicatively.  For a limit of 10 :

```math
\displaystyle 2^3 \times 3^2 \times 5 \times 7 = 8 \times 9 \times 5 \times 7 = 2520
```

Note that the exponent has to be the largest power in range, not just any power - $2^3$ divides 8 but not 16, so a limit of 16 needs the full $2^4$.  This is the same observation section 01 made by hand when it noticed 2520 was short a factor of 2, now stated generally.

The saving is that we no longer touch composites at all.  Sieving the primes is cheap - it is $O(n \log \log n)$ on small machine integers, well away from the bignum arithmetic - and the number of expensive multiplies drops from the limit to $\pi(\text{limit})$, the count of primes below it.  That count thins out as the limit grows, so the saving widens :

|limit|values walked before|primes to multiply now|
|---|---|---|
|20|19|8|
|100|99|25|
|1000|999|168|
|10000|9999|1229|
|100000|99999|9592|

Timed against section 10, which was the best of the previous approaches :

|limit|10 `math.lcm`|11 prime powers|speedup|result bits|
|---|---|---|---|---|
|20|0.49 µsec|0.64 µsec|**0.8x**|28|
|100|5.21 µsec|2.47 µsec|2.1x|136|
|1000|221.14 µsec|28.36 µsec|7.8x|1,438|
|10000|20.5 msec|438.28 µsec|46.9x|14,447|
|100000|2.01 sec|13.7 msec|146.7x|144,344|

The first row is the one to notice : **at the limit the problem actually asks about, this is slower.**  Allocating and sieving a 21-element list to save eleven multiplies on numbers that fit in a machine word is a bad trade, and the 0.8x is the price of setting up machinery the problem is too small to need.  Section 01 remains unbeaten at answering the literal question.

From a limit of 100 onward the trade reverses and then runs away, because the two approaches are paying for different things.  Section 10 does $n$ bignum operations on a result that grows the whole way; section 11 does $\pi(n)$ of them after a cheap machine-integer sieve.  At a limit of 100000 that is the difference between two seconds and fourteen milliseconds - and the previous sections would need considerably longer than that to get an answer at all.

<img src="images/prob0005-11.png" height="400" />

Correctness is not in question at any limit, since everything stays in Python `int`.  The assertions include a limit of 43 - the value where section 06's NumPy version first wraps around - and a limit of 100, which needs 136 bits.  Both pass, which is the point : this is the first approach in the problem that is both faster than the standard library *and* right at scales where the fixed-width version has quietly stopped being.

### 12
Section 11 split the work into two halves that could not be more different.  The sieve is a lot of trivial operations on small machine integers.  The product is a handful of operations on numbers with hundreds of thousands of bits.  Having just spent an entire investigation concluding that NumPy is the wrong tool for the second half, it is worth asking whether it is the right tool for the first.

It should be.  Crossing off the multiples of a prime is a strided write over a flat array - the canonical vectorizable operation - so the inner Python loop collapses into a single slice assignment :

```python
for j in range(i * i, limit + 1, i):    # 11.py
    is_prime[j] = False

sieve[i * i :: i] = False               # 12.py
```

and the primes come back out with `np.flatnonzero()` instead of a Python walk looking for `True`.  The body of the product loop is unchanged from section 11, so the difference should come down to how the primes are found.

It works, and on the sieve it works dramatically (µsec) :

|limit|sieve, Python list|sieve, NumPy|ratio|
|---|---|---|---|
|20|0.32|1.22|**0.3x**|
|100|1.07|1.84|**0.6x**|
|1000|13.55|4.32|3.1x|
|10000|168.24|12.49|13.5x|
|100000|1864.09|78.58|23.7x|
|1000000|21375.08|836.02|**25.6x**|

This is the first time in the entire problem that NumPy has done something genuinely useful.  Twenty-five times faster at a limit of a million, and unlike section 06 it is not cheating - the sieve was never in danger of overflowing, because a boolean array of flags carries no magnitude at all.  The dtype that wrecked section 06 is exactly the right dtype here.

The trouble is what that buys on the whole solution :

|limit|11 prime powers|12 NumPy sieve|speedup|sieve share of 11|
|---|---|---|---|---|
|20|0.69 µsec|3.09 µsec|**0.22x**|46%|
|100|2.55 µsec|4.95 µsec|**0.52x**|42%|
|1000|32.01 µsec|20.29 µsec|1.58x|43%|
|10000|488.12 µsec|260.31 µsec|**1.88x**|34%|
|100000|15.47 msec|12.20 msec|1.27x|12%|
|1000000|1.050 sec|1.002 sec|**1.05x**|2%|

The speedup rises to about 1.9x and then falls back to nothing, and the last column explains both ends of that curve.  This is [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law) with the numbers filled in : speeding up a part that takes fraction $f$ of the runtime by a factor $s$ can never gain more than

```math
\displaystyle \frac{1}{(1 - f) + f/s}
```

At a limit of a million the sieve is **2%** of the runtime, so even an infinitely fast sieve caps the whole gain at 1.02x - which is about what a 25x sieve delivers.  The sieve is $O(n \log \log n)$ on machine words while the product is $\Theta(n)$ bignum operations against a $\Theta(n)$-bit accumulator, so the second term grows faster : the half NumPy can help with is the half on its way to becoming irrelevant.

Timing the two halves separately confirms the arithmetic, and turns up a second small effect worth naming (µsec, section 11 → section 12) :

|limit|sieve|rest|sieve speedup|rest speedup|
|---|---|---|---|---|
|1000|13.57 → 4.46|18.02 → 15.36|3.0x|1.17x|
|10000|164.63 → 13.00|320.49 → 250.45|12.7x|1.28x|
|100000|1843.02 → 85.15|12978.39 → 12373.78|21.6x|1.05x|
|1000000|22307.06 → 873.44|1007384.98 → 996897.16|25.5x|1.01x|

The "rest" column is not supposed to move at all - it is the same product loop in both versions - and at a limit of a million it doesn't, which is the honest control on this measurement.  But at 1000 and 10000 it is 1.2 - 1.3x faster, and that is `np.flatnonzero()` rather than the product : section 11 walks all $n$ indices testing a flag to find the $\pi(n)$ primes among them, while section 12 is handed the primes directly.  Skipping the walk over composites is worth a quarter while the multiplies are still small, and is lost in the noise once they are not.

So the 1.88x peak at a limit of 10000 is two effects multiplied : a 12.7x sieve against a 34% share, which Amdahl caps at $1/(0.66 + 0.34/12.7) = 1.46$x, times the 1.28x from not scanning the composites.  Neither of them survives contact with a $\Theta(n)$-bit accumulator.

And at the small end the familiar penalty is back.  At a limit of 20 the NumPy version is **more than 4x slower**, because allocating an array and dispatching six ufunc calls to cross off the multiples of 2 and 3 costs far more than the Python loop it replaced.  This is the same overhead that made Prob 0002's sections 12a - 12d lose on $2 \times 2$ matrices.  Section 01 is still the fastest way to answer the actual question.

There is one more trap worth recording, because it is the overflow from section 06 wearing a different hat.  `np.flatnonzero()` returns an array of `int64`, so the loop variable is an `np.int64`, and [NEP 50](https://numpy.org/neps/nep-0050-scalar-promotion.html) says `int * np.int64` is an `np.int64` - which means the running product would be done in 64-bit registers even though every value in it is a Python object by intent :

```python
for p in np.flatnonzero(sieve):
    p = int(p)          # not optional
```

Drop that cast and the result is wrong from a limit of **43** onward - the identical threshold, for the identical reason, arrived at through a completely different NumPy call :

```
limit = 42 :  219060189739591200   (correct)
limit = 43 : -9027155914907130016
```

The one improvement over section 06 is that this path does complain :

```
RuntimeWarning: overflow encountered in scalar multiply
```

The scalar multiply checks for wraparound and warns; `np.lcm.reduce()` in section 06 did not, which is why that failure was completely silent.  Worth knowing that the difference exists, and worth not relying on it.

<img src="images/prob0005-12.png" height="400" />

So NumPy's place in this problem turns out to be a narrow one : real and worthwhile on the cheap half, irrelevant on the expensive half, and a net loss at the scale the problem actually asks about.  More usefully, the last column of that table says where to look next.  At a limit of a million, 98% of the time is in the product - so the sieve is finished as a target, no matter how fast it gets.

### 13
That last claim deserves to be tested rather than asserted, because "no matter how fast it gets" is a strong statement to make on the strength of one alternative sieve.  The way to test it is to stop writing sieves and use the best one available.

`primesieve` is the C library already used in [Prob 0003](Prob-0003-‐-Largest-Prime-Factor) section 05 - a segmented wheel sieve tuned to keep its working set inside L1 cache, which is the state of the art for this job.  It also removes the sieve from the Python code entirely, because it returns the primes rather than a table of flags to be searched :

```python
for p in primesieve.primes(limit):
```

which is the whole of the change from section 11.  Measured against the two hand-written sieves (µsec, generating the primes only) :

|limit|Python list|NumPy|primesieve|vs list|vs NumPy|
|---|---|---|---|---|---|
|20|0.32|1.22|0.27|1.2x|4.5x|
|100|1.07|1.84|0.27|4.0x|6.8x|
|1000|13.55|4.32|0.56|24x|7.7x|
|10000|168.24|12.49|1.02|**165x**|12.2x|
|100000|1864.09|78.58|36.66|51x|2.1x|
|1000000|21375.08|836.02|419.57|51x|2.0x|

Two things in that table are worth a moment.  Against the Python loop it is 51 - 165x, which is unsurprising for C against interpreted code.  Against **NumPy** it is only about 2x at the large end, which is more interesting : the NumPy sieve is also doing bulk strided writes over a flat buffer, so it is already playing the same game, and what is left is cache blocking and the wheel.  Vectorized Python gets most of the way to a specialist C library on this particular workload.

The other is the jump between limits 10000 and 100000 - 1.02 µsec to 36.66 µsec, 36x the time for 10x the work, while the trend on either side of it is linear.  That is the point where the output array stops fitting comfortably in cache; the sieve itself is still segmented and happy, but the several-hundred-kilobyte `array('Q', ...)` of results is not.  It is the same wall the NumPy sieve is up against, arriving later.

Also note that `primes()` is single-threaded - forcing `set_num_threads(1)` changes nothing measurable - so this is one core against one core, not a parallelism trick.

Now the whole solution (µsec) :

|limit|11 list sieve|12 NumPy sieve|13 primesieve|13 vs 11|sieve share of 13|
|---|---|---|---|---|---|
|20|0.69|3.09|**0.59**|1.17x|46%|
|100|2.55|4.95|**1.39**|1.83x|19%|
|1000|32.01|20.29|**9.71**|**3.30x**|5.8%|
|10000|488.12|260.31|**213.85**|2.28x|0.5%|
|100000|15474.84|12199.61|**11810.97**|1.31x|0.3%|
|1000000|1049831|1002142|**998613**|1.05x|**0.04%**|

This is the fastest version so far at every limit, and unlike section 12 it wins at a limit of 20 as well - a C call with no setup beats allocating a 21-element Python list, where allocating a NumPy array did not.  The prime-power family now has no small-limit penalty left at all.

But look at the last two columns together, because that is the actual result of this section.  The sieve is down to **0.04%** of the runtime at a limit of a million - it has been removed as a cost in any meaningful sense - and the reward for that is 1.05x, essentially identical to what section 12's far cruder sieve already achieved (1.05x versus 1.05x; the two differ by 0.4% at that limit, which is within the noise).  Two orders of magnitude of sieve improvement, converging on the same number.

That is the sieve question closed, and closed the useful way - not by reasoning that it ought not to matter, but by making it as small as it can be made and watching the total refuse to move.  Everything from section 11 onward has been optimizing the cheap half of the work; sections 12 and 13 between them have taken that half from 43% of the runtime to nothing, and the whole solution is 1.05x faster for it.

The remaining 99.96% is $\pi(n)$ bignum multiplies into a single accumulator.  Nothing about the *number* of those multiplies can be improved - the formula needs every prime exactly once, so $\pi(n)$ is a floor.  What can be questioned is the *order* they are done in, which is what the next section looks at.

<img src="images/prob0005-13.png" height="400" />

### 14
Every version since section 11 has finished the same way :

```python
result = 1
for p in primes:
    result *= power
```

That loop looks like it does $\pi(n)$ units of work, but it does not, because those multiplies are not the same size as each other.  The accumulator grows all the way through, so the last multiply is against a number with the full bit-length of the answer while the first is against almost nothing.  If the answer has $N$ bits, the accumulator passes through every size from 0 to $N$, and each multiply has to build a fresh result of the current size - so the total is

```math
\displaystyle \sum_{i} B_i \cdot b_i \approx \Theta(N^2)
```

where $B_i$ is the accumulator's size at step $i$ and $b_i$ the handful of bits in the prime being folded in.  $N$ is $\Theta(n)$ here, so the whole solution is quadratic in the limit - which is exactly what section 13 measures.  From a limit of $10^5$ to $10^6$ it goes from 11.45 msec to 980 msec, a factor of **85.6**, and from $10^6$ to $10^7$ a factor of **90.2**.  Those are $n^{1.93}$ and $n^{1.96}$.

The lopsidedness is the whole problem.  Python does not multiply big numbers the slow way when it has a choice : above a threshold it switches from the pencil-and-paper method to **Karatsuba**, a divide-and-conquer scheme that splits both operands in half and costs $\Theta(N^{1.585})$ instead of $\Theta(N^2)$.  See [Bignum Multiplication](Bignum-Multiplication) for how that works and what else is out there.

The operative word is "both".  Karatsuba has to split *two* large operands to have anything to recurse on, so multiplying 14 million bits by 20 bits cannot use it no matter how large the first operand is - there is nothing to divide on the small side.  Every one of these multiplies is therefore the slow kind, and this loop never once supplies the shape the fast algorithm needs.

So keep the same $\pi(n)$ multiplies and change only their *order* : multiply adjacent pairs, then adjacent pairs of the results, and so on up a balanced binary tree.

```
      2^4  3^2   5    7    11   13
        \  /      \  /       \  /
         144       35        143
            \     /            |
              5040            143
                  \          /
                   720720          =  LCM(1..16)
```

Every multiply now has two operands of roughly equal size, which is the case the fast algorithms were written for.  Nothing has been saved on paper - the same primes are multiplied, and each of the $\log_2{\pi(n)}$ levels still moves $N$ bits - but the cost per bit is no longer the same.

It works, and the effect is much larger than the sieve ever offered :

|limit|13 running product|14 product tree|speedup|
|---|---|---|---|
|20|0.54 µsec|1.57 µsec|**0.34x**|
|100|1.21 µsec|3.20 µsec|**0.38x**|
|1000|8.75 µsec|13.84 µsec|**0.63x**|
|10000|199.86 µsec|137.76 µsec|1.45x|
|100000|11.45 msec|3.47 msec|3.30x|
|1000000|980.0 msec|120.0 msec|8.16x|
|10000000|88.36 sec|4.49 sec|**19.7x**|

And the scaling has genuinely changed, not just the constant.  Section 14 grows by 34.6x and 37.4x across those last two decades against section 13's 85.6x and 90.2x - $n^{1.54}$ and $n^{1.57}$ against $n^{1.93}$ and $n^{1.96}$.  The second pair is quadratic; the first is remarkably close to

```math
\displaystyle \log_2{3} = 1.58496\ldots
```

which is the Karatsuba exponent.  The tree has not made the multiplication faster - it has made the accumulation shaped so that Python's existing fast multiplication can actually be used.  All of the machinery was already there; the running product was simply never handing it two large operands.

That also explains the losses at the top of the table, and pins them to a specific number.  CPython stores integers in 30-bit digits and switches to Karatsuba only when the smaller operand reaches 70 of them.  The cutoff is visible in the timings as a discontinuity - a balanced multiply of two 69-digit numbers takes 2881 nsec, and *adding a digit to each makes it faster*, at 2799 nsec (the same measurement appears on the [Bignum Multiplication](Bignum-Multiplication) page, alongside the fitted exponents on either side of the boundary - 2.003 below it, 1.600 above) :

|digits each|bits|time|
|---|---|---|
|68|2035|2667 nsec|
|69|2065|2881 nsec|
|**70**|**2095**|**2799 nsec**|
|71|2125|2849 nsec|

So there is no benefit to be had until the tree is building partial products of at least $70 \times 30 = 2100$ bits - about 630 decimal digits.  Below that, the tree is pure overhead : list slicing, temporary lists, and $\log_2{\pi(n)}$ passes of Python-level iteration, all to arrange schoolbook multiplies that would have been schoolbook anyway.  Hence 0.34x at a limit of 20, where the entire answer is 28 bits.

The crossover follows directly :

|limit|13|14|speedup|answer bits|
|---|---|---|---|---|
|1000|8.47 µsec|13.42 µsec|0.63x|1,438|
|2000|18.72 µsec|22.62 µsec|0.83x|2,878|
|3000|31.99 µsec|35.63 µsec|0.90x|4,330|
|5000|66.70 µsec|55.88 µsec|1.19x|7,211|
|7000|114.06 µsec|79.48 µsec|1.44x|10,140|
|10000|202.88 µsec|131.21 µsec|1.55x|14,447|
|20000|626.82 µsec|325.14 µsec|1.93x|28,821|

It turns over between limits 3000 and 5000, where the answer passes about 5800 bits - which is where the top two or three levels of the tree start producing operands past the 2100-bit cutoff.  Only the top of the tree is ever in Karatsuba territory, but the top of the tree is where nearly all the bits are, so that is enough.

The best demonstration is the claim from the investigation section further up this page.  Establishing that LCM(1..$10^7$) really has 14,424,844 bits took 88 seconds by the running product.  The product tree returns the same 14,424,844 bits in **4.49 seconds** - against NumPy's 1.1 seconds for a 19-digit wrong answer, which now looks a good deal less impressive than it did.

<img src="images/prob0005-14.png" height="400" />

Worth being clear about what the ceiling is now.  CPython implements schoolbook and Karatsuba and nothing beyond - measurably so; its exponent stays at 1.600 out to operands of four million bits and never drops toward anything faster.  So $N^{1.585}$ is the floor for this problem in pure Python.  GMP does have Toom-Cook and FFT, and measures at 1.489 and then 1.095 over the same range, so there is another order of magnitude available through `gmpy2` - see [Bignum Multiplication](Bignum-Multiplication) for the full ladder and the measurements, and sections 15 and 16 below for collecting it.  The sieve, meanwhile, is still 0.04% of the runtime at a limit of $10^6$ and was never worth the attention sections 12 and 13 gave it.

### 15
There are two ways to reach for GMP, and it is worth trying the lazy one first, because it is the one that everything before section 11 would have reached for.

`gmpy2.lcm()` is variadic, so the entire problem is one call :

```python
gmpy2.lcm(*range(2, limit + 1))
```

This is the same move sections 05, 06 and 10 made with SymPy, NumPy and the standard library, now with the fastest bignum library available underneath.  If a faster library were the answer, this is where it would show up.

Within its own family it is a resounding success.  Compared against section 10's `math.lcm` - the previous best at folding across the whole range - it is about **20x faster** at a limit of $10^5$ (99.8 msec against 2.01 sec), and unlike section 06's NumPy it is correct at every limit, because `mpz` is an arbitrary-precision type with no fixed width to overflow.

It is also, and this is worth savouring, effectively **the fastest code on this page at the limit the problem actually asks about**.  At a limit of 20 it runs in 0.62 µsec, which ties section 13 (0.58 µsec) within measurement noise and beats both product-tree versions by about 3x.  One C call over nineteen small values is very hard to improve on.

Then the limit grows :

|limit|10 `math.lcm`|15 `gmpy2.lcm`|14 product tree|15 vs 14|
|---|---|---|---|---|
|20|0.49 µsec|0.62 µsec|1.70 µsec|**2.7x faster**|
|100|5.21 µsec|2.83 µsec|3.35 µsec|1.2x faster|
|1000|221.14 µsec|45.57 µsec|14.49 µsec|3.1x slower|
|10000|20.5 msec|1.46 msec|142.00 µsec|10.3x slower|
|100000|2.01 sec|99.81 msec|3.67 msec|27.2x slower|
|1000000|208.33 sec|9.45 sec|125.85 msec|**75.1x slower**|

So the lazy approach is 20x faster than the standard library and 75x slower than section 14, at the same limit, computing the same number.

That is the cleanest statement of this problem's lesson so far.  Section 06's NumPy failure was confounded - it was fast *because* it was wrong, so the comparison was never fair.  Section 15 has no such excuse : it is correct, it is backed by the best multiplication code in existence, and it still loses by nearly two orders of magnitude to pure CPython running a better algorithm.  The reason is the one from section 14, unchanged : folding across the range does $n$ multiplies instead of $\pi(n)$, and every one of them pairs a growing accumulator against one small value, which is the shape no multiplication algorithm can help with.  GMP's Toom-Cook and FFT are never reached, because they are never *offered* two large operands - so all that library buys is a better constant on the wrong asymptotic.

**A faster library cannot rescue a worse algorithm.**  Which leaves the obvious thing to try instead.

<img src="images/prob0005-15.png" height="400" />

### 16
Keep section 14 exactly - prime powers from a `primesieve` sieve, multiplied up a balanced binary tree - and change only which multiplication routine runs at each node.  The algorithm that made the operands big and balanced is precisely the one that lets GMP's better algorithms engage, so the two changes should compound rather than overlap.

The complication is that `mpz` conversion is not free, and at the bottom of the tree it is not worth it.  Measuring balanced multiplies at small sizes alongside the cost of the conversion itself :

|operand size|`int` multiply|`mpz` multiply|saving|`mpz()` conversion|
|---|---|---|---|---|
|32 bits|30.0 nsec|28.3 nsec|1.7 nsec|**40.0 nsec**|
|128 bits|44.8 nsec|29.6 nsec|15.2 nsec||
|256 bits|86.5 nsec|34.8 nsec|51.7 nsec|**61.3 nsec**|
|512 bits|186.8 nsec|50.1 nsec|136.7 nsec||
|1024 bits|801.7 nsec|116.6 nsec|685.1 nsec||
|2048 bits|2613.7 nsec|327.7 nsec|2286.0 nsec|227.2 nsec|

GMP is ahead at *every* size here, even 32 bits - but at the size of the tree's leaves the margin is 1.7 nsec against a 40 nsec conversion, so converting them is a guaranteed loss of more than 20x what it saves.  By a few hundred bits the arithmetic has flipped, and more importantly a converted value is reused by every level above it, so the one-time conversion is amortized over the entire remaining climb while the per-multiply saving keeps growing.

So run the cheap bottom levels as Python ints and hand over once the operands are worth converting.  Sweeping that threshold (µsec) :

|switch at|limit 10000|limit 100000|limit 1000000|
|---|---|---|---|
|0 bits (all `mpz`)|160.9|1491.7|20720.0|
|64 bits|92.7|1019.9|15224.2|
|**256 bits**|**82.6**|**978.2**|**13765.1**|
|1024 bits|85.3|1009.4|14662.8|
|2100 bits|98.2|1098.7|14598.1|
|8192 bits|119.8|1281.7|20675.1|
|65536 bits|125.2|2730.4|37450.3|

The optimum is around 256 bits and the curve is shallow from there to 2100, so anything in that range is within about 10% of best.  Converting everything up front costs nearly 2x at a limit of 10000, which is the $\pi(n)$ wasted conversions being paid for.

It is worth being clear that this threshold is a **different phenomenon** from the 2100-bit Karatsuba cutoff in section 14, despite both being measured on the same page.  2100 bits is where CPython stops being naive.  256 bits is where GMP starts being worth the handover.  The first is a property of CPython's implementation; the second is a property of the boundary between two libraries, and it arrives much earlier.

The result, against every prime-power version :

|limit|13 int, running|14 int, tree|15 `gmpy2.lcm`|16 `mpz`, tree|16 vs 14|
|---|---|---|---|---|---|
|20|**0.58 µsec**|1.70 µsec|0.62 µsec|1.61 µsec|1.1x|
|100|**1.30 µsec**|3.35 µsec|2.83 µsec|3.25 µsec|1.0x|
|1000|**9.75 µsec**|14.49 µsec|45.57 µsec|15.55 µsec|0.9x|
|10000|211.62 µsec|142.00 µsec|1.46 msec|**90.21 µsec**|1.6x|
|100000|12.66 msec|3.67 msec|99.81 msec|**1.16 msec**|3.2x|
|1000000|1.041 sec|125.85 msec|9.45 sec|**16.49 msec**|**7.6x**|
|10000000|88.36 sec|4.76 sec|~15 min (est)|**0.228 sec**|**20.9x**|

LCM(1..$10^7$) - all 14,424,844 bits of it - in **228 milliseconds**.  The investigation section above needed 88 seconds to establish that bit count; this is **388x** faster than that, and it is 41x faster than the 9.45 seconds section 15's one-liner needs for a limit ten times smaller.

Two things about that table deserve attention.

The first is that sections 14 and 16 **compound**, exactly as hoped.  Section 14's reordering was worth 19.7x at a limit of $10^7$; swapping in GMP on top is worth a further 20.9x.  Neither would have delivered much without the other - section 15 is the proof, since it had GMP and no reordering and gained nothing.  The tree makes the operands large and balanced; large and balanced operands are the only thing that reaches Toom-Cook and FFT.

The second is the familiar reversal at the top of the table.  Below a limit of about 3000 this is *slower* than section 13's plain running product, for the same reason section 14 was : the tree's list slicing and extra passes buy nothing when the answer is a few thousand bits, and now there is `mpz` conversion overhead on top. Section 13 remains the version to reach for at modest limits, and section 01 - by hand, no code - is still the right answer to the question as posed.

Finally, having driven the multiplication down by three orders of magnitude, it is worth asking what is left.  Profiling a limit of $10^7$ :

|stage|time|share|
|---|---|---|
|`primesieve.primes()`|5.7 msec|2.5%|
|the exponent loop, in Python|27.7 msec|**12.0%**|
|tree, conversions and multiplication|197.4 msec|85.5%|

The multiplication is still the bulk of it, but the **Python-level exponent loop is now 12%** - a plain `for` loop over 664,579 primes doing a couple of comparisons each, which was invisible when the multiplies took 88 seconds and is now the second-largest line item.  The sieve, which sections 12 and 13 spent all that effort on, is back down to 2.5%.  That is the shape of an optimization that has essentially run its course : the remaining costs are interpreter overhead and a multiplication that is already using the best algorithm available.

<img src="images/prob0005-16.png" height="400" />

### Conclusion

The arc of this problem is a case study in measuring the right thing.

Sections 01 - 03 answered the question by inspection and by brute force.  Sections 04 - 10 worked through the standard toolbox - factoring, SymPy, NumPy, GCD, and finally `math.lcm` - and concluded that NumPy was the clear winner, scaling linearly to a limit of 10 million.  That conclusion was wrong in the most instructive way available : NumPy was fast *because* it was computing the wrong answer, silently, from a limit of 43 onward.

Correcting it located the real cost.  This problem is not about loops or library dispatch; it is about arithmetic on a number with $\Theta(n)$ bits, and every approach up to section 10 was paying $n$ bignum operations for it.  Section 11's prime-power formula cut the operation count from $n$ to $\pi(n)$ and bought 147x at a limit of $10^5$.  Sections 12 and 13 then spent considerable effort making the sieve 25x and then 50x faster, for a total gain of 1.05x - a useful reminder that a large speedup on a small fraction is a small speedup.  Section 14 changed nothing about how many multiplies are done, only their order, and got 19.7x at a limit of $10^7$ by giving CPython's Karatsuba implementation operands it could actually use.  Section 16 then swapped CPython's multiplication for GMP's inside that same tree, for a further 20.9x.

The whole journey, on the two largest limits tried :

|approach|limit $10^6$|limit $10^7$|
|---|---|---|
|10 - `math.lcm` across the range|208.33 sec|~6 hours (projected)|
|15 - `gmpy2.lcm` across the range|9.45 sec|~15 minutes (projected)|
|13 - prime powers, running product|1.041 sec|88.36 sec|
|14 - prime powers, product tree|125.85 msec|4.76 sec|
|16 - prime powers, product tree, GMP|**16.49 msec**|**0.228 sec**|

Both projections are one decade's extrapolation from the measured $10^6$ figure, on a measured exponent of 2.013 - these two approaches are cleanly quadratic, which is the entire problem with them.  Everything else in that table was run.

Three things are worth carrying away.

The first is that the fastest answer to the question actually asked is still **section 01** - reasoning it out by hand, with no code at all.  Every section since has been slower at a limit of 20 than something simpler was, and the two fastest at that limit are section 13 and the one-line `gmpy2.lcm()` of section 15, which is also the slowest thing on this page at scale.  There is no single winner, only a set of answers to different questions.

The second is that **the library and the algorithm are not interchangeable, and the algorithm comes first**.  Section 15 had the best multiplication code in existence and no algorithmic insight, and lost to pure CPython by 75x.  Section 16 had both and won by 388x over the running product.  The reason they compound rather than overlap is specific and mechanical : the fast multiplication algorithms only engage on two large, similarly-sized operands, so the reordering is what *creates the conditions* for the better library to matter at all.  A faster library cannot rescue a worse algorithm, but a better algorithm can unlock a faster library.

The third is that the measurements that mattered most were mostly of things that *didn't* work : NumPy's wrong answers, the 25x sieve that bought nothing, the 50x sieve that bought the same nothing, the product tree's 0.34x at the problem's own limit, and the one-liner that was 20x faster than the standard library while being 75x slower than the section before it.  Each one narrowed down where the cost actually lived, which none of the successes did on their own.

