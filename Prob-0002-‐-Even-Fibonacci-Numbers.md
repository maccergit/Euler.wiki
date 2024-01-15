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
TODO
### 05
TODO