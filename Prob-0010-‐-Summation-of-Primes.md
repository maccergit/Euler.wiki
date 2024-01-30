While in theory, this can be done using brute force methods (such as trial division), even fast machines are too slow for this approach - they are fine to about 100K, but not 1M.  Thus, we will concentrate on various [Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes) approaches.  From the Wikipedia article, there has been a lot of research into various sieve implementations.
### 01
A simple implementation of the sieve, optimized to use the last found prime as the next filter in the sieve - this gives us $\mathcal{O}(n)$ behavior : 

<img src="https://github.com/maccergit/Euler/assets/16789458/16e5c4e8-e926-411b-8b5b-832d34d354b1" height="400" />

### 02
The previous implementation does a lot of repeated filtering of entries in the sieve - "2" filtered out all even values, but then subsequent primes also filter out even multiples of those primes, so 6, 10, 14, 22, ... are filtered again.  Likewise, "3" filtered out all multiples of 3, but subsequent primes also filter out multiples of those primes, including 15, 21, 33, ...  Thus, composites that have multiple unique prime factors get filtered multiple times (once for each unique prime factor) - "8" is filtered only once (it is a power of 2, so 2 is it's only unique prime factor), while "66" is filtered 3 times (2, 3, and 11).
### 03
TODO
### 04
TODO
### 05
TODO
### 06
TODO