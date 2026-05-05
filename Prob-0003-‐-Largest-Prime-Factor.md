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
The [pyprimesieve](https://github.com/jaredks/pyprimesieve) library is a wrapper around [primesieve](https://github.com/kimwalisch/primesieve), which is a very fast sieve implementation.  Unfortunately, pyprimesieve does not appear to have any recent updates, so we may not be getting the benefits of the latest primesieve.  However, the suggested primesieve-python package did not want to install, while pyprimesieve installed fine. pyprimesieve gives the best results so far, and will be my preferred prime number library.

<img src="https://github.com/maccergit/Euler/assets/16789458/4552a856-fb47-42e8-86de-9f2d8f2e33c9" height="400" />

### NOTES

Update : AI review found an edge case that was incorrectly handled in section 03.  The original loop condition was `while current_prime * current_prime < limit:` - a strict less-than rather than less-than-or-equal.  This means if the remaining value after divisions is *exactly* the square of a prime (for example 4, 9, 25, or more interesting cases like 36 = 2² · 3² after factoring out the two 2s), the loop exits one iteration too early and yields the remaining value directly instead of factoring it.  For the problem's 600851475143 = 71 · 839 · 1471 · 6857 the bug never surfaces (no repeated squares in the factorization chain), and the original sample 13195 = 5 · 7 · 13 · 29 also avoids it - so every test that was in place still passed, despite the bug.  Adding `assert solution(36) == 3` exposes the problem : the buggy version returns 9.  Fix : change `<` to `<=`.  Once fixed, the new assertion was added to every variant (01 - 05), and all pass.  Moral : when writing an assertion-based test, include inputs that probe the boundaries of the algorithm (here, "what if a residue is exactly a prime square?"), not just inputs that look representative of the problem.  A single well-chosen test case can surface a bug that a dozen representative-looking tests miss.