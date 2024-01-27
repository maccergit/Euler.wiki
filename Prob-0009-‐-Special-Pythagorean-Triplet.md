This is a rich area for researching possible approaches, as there are many possible ways to solve this other than the direct approach.  Even the direct approach has optimizations based on geometry.  Among the various approaches, none are obviously better than the others, so will be interesting to see how things turn out - almost all of them require some sort of trial and error approach, and the optimizations involve reducing the number of trials.
### 01
For the direct approach, we can still do some optimizations.
* We know that the limit is the sum of the three sides of the triangle, which means it is the perimeter of the triangle.  As a result, we also know that $c = limit - a - b$.  We also know that $c < a + b$, because no side of a triangle can be longer than the sum of the other two sides (visualize a triangle where two sides are almost in line with each other - the other side is also almost in line with them, and is almost as long as the the first two sides laid end to end).  Of course, $a, b, c > 0$, and $c > \frac{limit}{3}$ because it's the longest side, and the shortest it can be while still being larger than the other sides is an equilateral triangle.  These then provide another constraint : 

```math
\displaystyle \begin{align}
  c &< a + b \tag{1} \\
  limit - a - b &< a + b, \text{ (add $a$ and $b$ to each side)} \tag{2} \\
  limit &< 2a + 2b \tag{3} \\
  \frac{limit}{2} &< a + b \tag{4}
\end{align}
```

We also know that $a < b < c$, as none of the sides can be equal - if $a = b$, and they are integers, then $c$ will be irrational, and thus a non-integer.

We can then let the longest side "c" range in the integer values from $\frac{limit}{3}..limit$, and then let the next longest side "b" range in the integer values from $\frac{limit - c}{2}..(limit - c)$.  Given two sides, we automatically know the third, and thus have a trial triplet - but it may not be a Pythagorean triplet, so we then test to see if $a^2 + b^2 = c^2$ - once we have one, we can stop : 

<img src="https://github.com/maccergit/Euler/assets/16789458/df8f664d-18a2-44ca-baf0-ce32bf8924a5" height="400" />

While this is in the millisecond range, and is plenty fast to solve the problem, it also appears to have approximately quadratic behavior - so this would not scale well to much larger limits.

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