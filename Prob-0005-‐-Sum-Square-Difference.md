### 01
The naive direct approach is super easy in Python.  It's pretty fast, and scales linear - so it's good up to a point (somewhere in the range of 1 million to 100 million).

<img src="https://github.com/maccergit/Euler/assets/16789458/6540128b-e492-4475-886c-7cdeeed4ae80" height="400" />

### 02
We can use closed forms for both sums - the discussion paper on the problem site includes the derivation of the closed form for the sum of the squares, and we get : 

```math
\displaystyle \left(\sum_{i=1}^{limit} i\right)^2 = \left(\frac{limit(limit + 1)}{2}\right)^2
```

to get the square of the sum, and we also get : 

```math
\displaystyle \sum_{i=1}^{limit} i^2 = \frac{limit(limit + 1)(2limit + 1)}{6}
```

<img src="https://github.com/maccergit/Euler/assets/16789458/4134713b-32fa-4455-851b-485278d35b35" height="400" />

This gives us the result in about 325 nanoseconds - at this resolution, we see a lot of noise, even when averaging a million runs for each data point.  Investigating further shows an increase of a couple hundred nanoseconds when limit approaches $10^{15}$, which I attribute to the overhead of exact processing of very large numbers.

### 03
Expanding the square term and subtracting the sum of squares term can then be simplified to a single simplified closed form for the complete value : 

```math
\displaystyle \left(\sum_{i=1}^{limit} i\right)^2 - \sum_{i=1}^{limit} i^2 = \frac{limit(limit + 1)(3limit + 2)(limit - 1)}{12}
```

This runs slightly faster than the unsimplified version : 

<img src="https://github.com/maccergit/Euler/assets/16789458/3bf55de7-d939-4d24-a084-0777c28944a3" height="400" />
