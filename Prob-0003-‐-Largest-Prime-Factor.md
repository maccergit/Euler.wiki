A classic "hard" CS problem - the difficulty of factoring large numbers is the root of modern cryptographic methods (although once quantum computing becomes common, new cryptographic algorithms will be needed, as factoring is much easier with quantum algorithms).  Since factoring (and prime generation) is so well studied, this is a rich area to explore with several alternative solutions.

### 01
The naive approach is to find a bunch of primes, and then use trial division to determine which primes are factors.  Some immediate optimizations are : 
* Use a [Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes) approach to generate primes.  We can quickly find the next element in the sequence by returning entries as we build the sieve, rather than building the entire sieve at once.
* Note that no factor will be larger than $\sqrt{limit}$, so use that as an internal limit on searches, building the sieve, etc...
Even though the resulting implementation is fast enough to get the example result in 50 µsec, it's not really fast enough for the actual problem.  The timing graph shows 1 billion factors in 400 msec, but the problem is 2 orders of magnitude larger.  Since the graph appears to have a linear trend, extrapolating by 2 orders of magnitude give about 400 sec for the result - which is almost 7 minutes.  While there is no time limit on problems in Project Euler (this is different from the Rosalind problems), we are looking for implementations that run under 1 min (preferably, in a few seconds or less).

<img src="https://github.com/maccergit/Euler/assets/16789458/95753245-4190-45f8-a733-fd9d4559147f" height="400" />

### 02
This version does not worry about computing primes, but simply finds factors from smallest to largest using pure trial division.  This means it won't skip over composite numbers - but it also does not take any time trying to compute primes.  We know the results are primes, as it returns the smallest factor available and then divides by the found number and factors the result.  Without the overhead of generating primes (so we can skip composites), the end result is much faster.  In fact, it's so much faster that I put it in my "utils" module to be used by later problems.

NOTE : The values used for the timing plot may seem unusual.  The algorithm is sensitive to the value being factored, and it takes much longer to factor a large prime (which is just itself as the factor) than composite value of the same magnitude.  I thus provided values that I knew would be composed of 2's and 5's (aka "10's") by ending the values with 0's.  To add variety, once the 0's are removed, the remaining digits are a multiple of 5 (because they end with 5) - but once that 5 is factored out, then they end with 1.  At this point, all bets are off - they may be a multiple of 3, or they may even be prime.  I note the value provided for the problem was also carefully chosen to be a composite of much smaller factors.

<img src="https://github.com/maccergit/Euler/assets/16789458/3b4248ca-f6c0-42bf-b4c5-84a52f847726" height="400" />

### 03
SymPy includes its own sieve.  Using a standard library instead of rolling your own has several benefits : 
* Code can be cleaner.  A well written library will abstract out much of the problem space, hiding the details of the implementation.  However, a poorly written library can leak details - but this is also likely to be an issue with "roll your own", leading to undesired code coupling.
* Libraries like SymPy can include implementations that use techniques beyond what I know.  These implementations may be faster, or more robust, or better tested - and I get the benefit of this by simply replacing my code with the library call.  Ideally, one is a drop in replacement for the other, and avoids the need to write code to address any "impedance mismatch".
* As libraries are improved, I may gain the benefits of the updates without writing any new code by simply updating the library.
Thus, we return to the original algorithm, but use the sieve from SymPy - and it turns out SymPy's sieve is about 1000x faster (note the scale is µsec, not msec) : 

<img src="https://github.com/maccergit/Euler/assets/16789458/243f983b-c7c6-42ef-914a-909d0813d74f" height="400" />

### 04
Of course, why use the library to implement a factoring algorithm when the library provides one?  SymPy also includes its own factoring algorithm, which I expect takes advantage of advanced factoring techniques : 

<img src="https://github.com/maccergit/Euler/assets/16789458/6c71fc27-09b8-4516-97be-f95bba730f50" height="400" />

### 05
The [primesieve](https://pypi.org/project/primesieve/) library is a Python wrapper around [primesieve](https://github.com/kimwalisch/primesieve), a very fast C++ prime number generator.  `primesieve` (the Python package, plain name) is actively maintained and wraps a current version of the C++ library (12.x at time of writing).  On macOS, install the C++ library first (`brew install primesieve`), then the Python package (`pip install primesieve`).  The Python package builds from source and links against the system primesieve library, so a working C++ toolchain is required.

`primesieve` is a pure prime-*generator* - `primes(n)`, `nth_prime(n)`, `count_primes(n)`, and `Iterator` for lazy iteration.  Factoring is not provided; we build it ourselves on top.

The key design choice for factoring is whether to bulk-generate all primes up to $\sqrt{limit}$ up front (via `primes(isqrt(limit) + 1)`), or stream them lazily via `Iterator`, stopping as soon as the remaining residue is fully factored.  The lazy approach is much faster on composites where small factors peel off quickly : after a few early divisions the residue drops below where bulk generation would stop, so we never need most of the primes bulk generation would have created.  For example, $1000000050000 = 2^4 \cdot 3 \cdot 5^5 \cdot 7 \cdot 952381$ - after peeling off the small factors, we only need primes up to $\sqrt{952381} \approx 976$, not up to $\sqrt{10^{12}} = 10^6$.  On this input the iterator approach was measured around 250x faster than the bulk approach on this machine.  So `05.py` uses the iterator.

<img src="images/prob0003-05.png" height="400" />

Correctness : `solution(13195) == 29`, `solution(36) == 3`, and `solution(600851475143) == 6857` all hold.  Timing : ~1.2 µs for the sample input and ~29 µs for the problem's 600851475143.  This is the fastest of any variant in this problem.

Minor note : primesieve is built for much larger scales than this problem exercises.  Counting all primes up to $10^9$ (i.e., $\pi(10^9) = 50847534$) takes about 16 ms - a reference-class number for the prime counting function.  If future problems need bulk prime generation beyond $10^8$, primesieve is the right tool to reach for.

**History note.**  This section originally used **pyprimesieve**, an older Python wrapper around the same underlying primesieve C++ library.  pyprimesieve's last PyPI release was 0.1.6 in 2015, and it has not been updated since - making it effectively abandoned, and no longer able to benefit from primesieve's continued development.  The section was reworked to use the modern primesieve package (plain name, no "py-" prefix), which is actively maintained and wraps a current version of the C++ library.  The biggest user-visible change : pyprimesieve shipped a convenience `factorize()` function that bundled prime generation and trial division; primesieve is a pure prime-generator with no factoring function.  So the factoring loop - trial-divide limit by each prime up to $\sqrt{limit}$, collecting factors until nothing remains - is now written explicitly in Python, composed on top of primesieve's `Iterator`.  A philosophically cleaner split, and arguably easier to follow.

### NOTES

Update : AI review found an edge case that was incorrectly handled in section 03.  The original loop condition was `while current_prime * current_prime < limit:` - a strict less-than rather than less-than-or-equal.  This means if the remaining value after divisions is *exactly* the square of a prime (for example 4, 9, 25, or more interesting cases like 36 = 2² · 3² after factoring out the two 2s), the loop exits one iteration too early and yields the remaining value directly instead of factoring it.  For the problem's 600851475143 = 71 · 839 · 1471 · 6857 the bug never surfaces (no repeated squares in the factorization chain), and the original sample 13195 = 5 · 7 · 13 · 29 also avoids it - so every test that was in place still passed, despite the bug.  Adding `assert solution(36) == 3` exposes the problem : the buggy version returns 9.  Fix : change `<` to `<=`.  Once fixed, the new assertion was added to every variant (01 - 05), and all pass.  Moral : when writing an assertion-based test, include inputs that probe the boundaries of the algorithm (here, "what if a residue is exactly a prime square?"), not just inputs that look representative of the problem.  A single well-chosen test case can surface a bug that a dozen representative-looking tests miss.