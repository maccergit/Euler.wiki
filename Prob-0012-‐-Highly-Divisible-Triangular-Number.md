Yet another problem that builds upon factorization of numbers.
### 01
We immediately realize that triangular numbers are formed from Gauss's formula, so we don't need to loop to compute triangular numbers : 
```math
T_n = \frac{n(n + 1)}{2}
```

We've already investigated approaches to doing prime factorization and have some fast ways to do that.  However, we want a count of all the divisors, not the prime factors.  Since we know all the prime factors, the divisors are all the ways the prime factors can be combined - if we include $p^0 = 1$ as a power of each prime factor, then when the prime factors are expressed as powers of primes ($p^n$), then the number of possible combinations for each prime factor is $n + 1$; and the total number of combinations is the product of all the possible combinations for each prime factor : 
```math
T = p_1^{n_1} \times p_2^{n_2} \times \cdots \times p_z^{n_z}
```
```math
\displaystyle \text{number of divisors of }T = (n_1 + 1) \times (n_2 + 1) \times \cdots \times (n_z + 1) = \prod_{i = 1}^{z}{(n_i + 1)}
```

Putting this all together with our home grown factorization library produces the answer in a few seconds : 

<img src="https://github.com/maccergit/Euler/assets/16789458/99dd2077-2c93-475a-9fe2-80ad4a6543c4" height="400" />

### 02
TODO
### 03
TODO
### 04
TODO
### 05
TODO
### 06
TODO
### 07
TODO
### 08
TODO
### 09
TODO