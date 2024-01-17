A classic "hard" CS problem - the difficulty of factoring large numbers is the root of modern cryptographic methods (although once quantum computing becomes common, new cryptographic algorithms will be needed, as factoring is much easier with quantum algorithms).  Since factoring (and prime generation) is so well studied, this is a rich area to explore with several alternative solutions.

### 01
The naive approach is to find a bunch of primes, and then use trial division to determine which primes are factors.  Some immediate optimizations are : 
* Use a Sieve of Eratosthenes approach to generate primes.  We can quickly find the next element in the sequence by returning entries as we build the sieve, rather than building the entire sieve at once.
* Note that no factor will be larger than $\sqrt{limit}$, so use that as an internal limit on searches, building the sieve, etc...
Even though the resulting implementation is fast enough to get the example result in 50 µsec, it's not really fast enough for the actual problem.  The timing graph shows 1 billion factors in 400 msec, but the problem is 2 orders of magnitude larger.  Since the graph appears to have a linear trend, extrapolating by 2 orders of magnitude give about 400 sec for the result - which is almost 7 minutes.  While there is no time limit on problems in Project Euler (this is different from the Rosalind problems), we are looking for implementations that run under 1 min (preferably, in a few seconds or less).

<img src="https://github.com/maccergit/Euler/assets/16789458/95753245-4190-45f8-a733-fd9d4559147f" height="400" />

### 02
TODO
### 03
TODO
### 04
TODO
### 05
TODO