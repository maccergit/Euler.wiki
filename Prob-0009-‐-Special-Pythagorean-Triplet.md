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

While this is in the millisecond range, and is plenty fast to solve the problem, it also appears to have approximately quadratic behavior - so this would not scale well to much larger limits : 10000 runs in 3.5 seconds, and I extrapolate that 100000 would take almost 6 minutes, and 1 million would take almost 10 hours.
### 02
Another easy optimization is the realization that of "a" and "b", one must be odd and the other must be even.  Also, we can iterate over the allowed ranges for "a" and "b", which are smaller than the allowed ranges for "c".  Finally, the filtered generator comprehension syntax used in the solution above does not stop when the solution is found, but instead runs the loops to completion and then returns the first good result.  However, including the trial check in the loops allows for short-circuiting the loops once a solution is found.  This runs much faster : 

<img src="https://github.com/maccergit/Euler/assets/16789458/f88fe4e3-ab4f-459a-ab31-b5e215a075ae" height="400" />

However, we only changed the multiplier of the quadratic behavior, and I predict it would still take a couple hours to process with a limit of a million.
### 03
If we use the perimeter formula of $c = limit - a - b$, plug it into the Pythagorean formula to eliminate "c", and then solve for "b", we get an equation for "b" in terms of "a" and the limit : 

```math
\displaystyle b = limit + \frac{limit^2}{2(a - limit)}
```

This allows us to iterate only over the range for "a", and then compute "b" and "c".  If we use integer division, we can then run the same trial to verify the result is a Pythagorean triplet, and stop once we find the solution.  This is orders of magnitude faster : 

<img src="https://github.com/maccergit/Euler/assets/16789458/c2b81d63-0ebf-4c99-a82d-74f33aa988c5" height="400" />

Further investigation reveals that not only does this run the original problem in µsec times, but it appears to scale in a linear fashion - so even a limit of 1 million runs in 70 milliseconds.  However, we are still generating triplets that are not Pythagorean triplets, and thus need to test for this.
### 04
What if we could generate all primitive Pythagorean triplets?  Then, we would just need to see which ones have the correct perimeter to get the solution.  A little research revels that there are many ways to generate Pythagorean triplets.  Once way uses "p" and "q", natural numbers that cannot both be odd.  Given this, then : 

```math
\displaystyle \begin{align}
  a &= 2pq \\
  b &= p^2 - q^2 \\
  c &= p^2 + q^2
\end{align}
```

<img src="https://github.com/maccergit/Euler/assets/16789458/8cce3e94-dbf0-4f2c-976f-13ea86bb2f95" height="400" />

While fairly fast, it's not as fast the the fastest solution we have see so far - and the scale is quadratic (as expected, since we have nested loops), so the time rapidly grows - again, it would take a couple hours for a 1 million limit.

### 05
TODO
### 06
TODO
### 07
TODO