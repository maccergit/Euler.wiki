The first thing is to determine an approach to counting the paths that can be automated.  A lattice with a single square shows a few important features : 
* From any vertex, there are only 2 choices - right or down.
* Vertices on the right or bottom edges of the lattice have only a single choice.
* Moving right or down from a vertex means you now have the same problem, but with a smaller lattice, as you cannot move up or left to expand the new lattice.
* Because there are two moves from a vertex, the total paths from that vertex are the total paths from moving down and the paths from moving right.  This is the sum of the paths from each possible next vertex.  This is also true for vertices on the edges - although the possible vertices here are reduced to a single possible vertex, since the edge cuts off the other path.

From this, we come up with a recursive function : 

```math
\displaystyle paths(\text{vertex}) = \begin{dcases}
                                       1 & \text{vertex is lower, right corner} \\
                                       paths(\text{vertex\downarrow}) & \text{vertex is right edge} \\
                                       paths(\text{vertex}\rightarrow) & \text{vertex is bottom edge} \\
                                       paths(\text{vertex\downarrow}) + paths(\text{vertex}\rightarrow) &
                                     \end{dcases}
```
### 01
A direct implementation of the recursive function works, but is very slow - so slow we can't realistically get the answer to the problem : 

<img src="https://github.com/maccergit/Euler/assets/16789458/fdbca5d8-9c6a-4ded-aa83-b44be086ca92" height="400" />

A conservative estimate is the execution time triples for each additional cell in the lattice, which yields a run time of over 2.5 hours for the answer to the problem.

### 02
Some observation on the execution of the recursive algorithm reveals that it recomputes the path for the same vertices over and over again, which makes this a strong candidate for memoization.  Fortunately, the previous problem shows that we don't need to roll own own memoization approach in Python - we can simply add the "@functools.cache" decorator to the recursive function.  Not only is this fast enough to get our answer, but it's fast enough to go far beyond the limit specified in the problem : 

<img src="https://github.com/maccergit/Euler/assets/16789458/903150d2-acda-4dda-89cf-330e2d81cd18" height="400" />

The biggest issue with this approach is that we can only go a bit beyond the original limit - even though it appears we have the CPU to explore further, Python runs out of stack space.  While we could alter the stack size allocation, let's try other approaches.
### 03
We can take what we learned from the recursive approach to develop an iterative approach.  Since each cell depends on the values below and to the right, if we start at the bottom right corner of the grid, and then move upwards and leftwards, then the cells we visit will use values we have already calculated - and there is no need to recurse.  This results in iterating through the grid once to get the final result, and if we store the results in a grid as we calculate them, we don't need to keep intermediate results on the stack.  Since Python does not have a native 2-D array type, we will start by using a NumPy array.

Unfortunately, the obvious approach is not very satisfying - while this approach is fast enough to solve the original problem, we discover that using datatype "int" overflows long before the stack size limit, and it also runs a lot slower than the memoized approach : 

<img src="https://github.com/maccergit/Euler/assets/16789458/42f35207-b93a-48ef-953a-6d90be550f01" height="400" />

We can address the overflow by telling NumPy to use a Python integer object, instead of a NumPy integer - the Python version will automatically promote to a big integer as needed.  This works - although the speed is slow compared to the memoized approach, it is fast enough to show that we no longer blow away the stack with large limits (in my environment, the recursive approach cannot get to a limit of 210) : 

<img src="https://github.com/maccergit/Euler/assets/16789458/1e4d6f6a-b52a-4f6b-bd9f-6e17f2f94039" height="400" />

### 04
Another way to implement the iterative approach is to use a list of lists to hold the grid.  While still slower than the memoized approach, it's almost 2x faster than using NumPy : 

<img src="https://github.com/maccergit/Euler/assets/16789458/6dd5e52e-402f-47f8-99a4-949ec20a6082" height="400" />

### 05
Yet another iterative way involves using a dictionary to hold the computed values in a "virtual grid".  For a key, we use the column and row value into the grid.  The idea here is that a hash lookup is very fast compared to walking a list, although there is overhead in computing the hash value.  Unfortunately, the result is about the same as the NumPy result : 

<img src="https://github.com/maccergit/Euler/assets/16789458/3776ba05-317b-4d1a-8739-7e0563b2d69a" height="400" />

### 06
Before leaving the iterative approach, let's see if we can get vectorize what we can - NumPy includes ways to speed up vector operations.  The tricky part is that, while we can add a row to a row, we need to repeatedly add a rolling sum of the already calculated values across the row.  If we did this in a loop, we would not gain any benefit - but NumPy includes the "cumsum()" function that returns an array of cumulative sums from summing the items of an array.  Since the result is computed "left to right", and we are using the array "right to left", we need to flip the cumulative sum to use it.  The end result is the fastest iterative result so far (by a small amount), but it's still a far cry from the memoized recursive call.

<img src="https://github.com/maccergit/Euler/assets/16789458/1813470d-ff8e-4935-b6c2-b98b1cfea7d7" height="400" />

