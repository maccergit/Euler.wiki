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

### 06
Using Google Gemini AI, I was able to prompt it to determine the closed form for the solution.  It would not do it directly - I had to tell it to combine the various formulas, and even then it was not happy about the results until I told it to include the "floor" function. 

```math
Sum = \frac{\Phi^{3 \left\lfloor \frac{\ln(\text{limit}) + \frac{1}{2}\ln(5)}{3 \ln(\Phi)} \right\rfloor + 2} - \Psi^{3 \left\lfloor \frac{\ln(\text{limit}) + \frac{1}{2}\ln(5)}{3 \ln(\Phi)} \right\rfloor + 2} - \sqrt{5}}{2\sqrt{5}}
```

Refactoring the resulting code to reduce the number of duplicated operations then results in the fastest solution : 

<img src="https://github.com/user-attachments/assets/fca18071-df0b-4881-91f7-c8303f40a998" height="400" />

[the following was cleaned up by ChatGPT - you can tell, because it has that "ChatGPT tone"]

When presenting this solution to several AI engines (Gemini, ChatGPT, CoPilot), they complained that Python's default floating point format will start producing incorrect results when the limit gets large (around 14 quadrillion). This is because the formula raises a floating point value to a large power — and when floating point precision truncates that value, the result used in the formula becomes slightly wrong. Python's floats are not arbitrary precision by default. While Python *does* support arbitrary precision arithmetic via libraries, using them is generally slower. This is an easy issue to fix when identified, but can be a big surprise when code that was correct at smaller limits suddenly fails at scale.

Often, the incorrect value is *very close* to the correct one — making the bug subtle and hard to spot unless you're comparing against known-good outputs. This kind of behavior is a good reminder to be cautious with floating point math as input sizes grow.


NOTES

If future problems include a need to compute Fibonacci numbers, then the optimized code should be refactored out to the "utils" project.
