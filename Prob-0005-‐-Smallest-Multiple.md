This problem describes finding the Lowest Common Multiple (LCM) of the natural numbers 1..N.  Finding the LCM is well known in math, and there are many approaches to this.

### 01
This can be solved easily by hand.  Since the problem tells us LCM(1..10) is 2520, we just need to add any missing prime factors for the numbers 11..20, and we get 11, 13, 2, 17, and 19.  Noe that 2 is included because the powers of 2 in 1..10 are $2^1$, $2^2$, and $2^3$ - but 16 is $2^4$.  The answer is then $2520 \times 2 \times 11 \times 13 \times 17 \times 19$, However, we would like an automated approach that is also general for any limit.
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

This allows us to scale to much large limits : 

<img src="https://github.com/maccergit/Euler/assets/16789458/9e3190a8-e879-4b98-b6ed-4ed5b36a940d" height="400" />

At this point, you may be asking why we would need to scale to such large limits.  Consider adding fractions with unequal denominators - the first step is to find the lowest common denominator, which is the LCM of the denominators.  Now consider adding elements of a series (such as a Taylor series or a Maclaurin series expansion of a function).  These are often fractions, and computing the series to desired accuracy may require adding a large number of fractions with different denominators - thus the need to compute the LCM of a large set of numbers.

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
TODO
### 09
TODO