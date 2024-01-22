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

<img src="https://github.com/maccergit/Euler/assets/16789458/f1e3df83-4db8-4c42-82a9-3af7ac48492e" height="400" />

The biggest issue with this approach is that we can only go a bit beyond the original limit - even though it appears we have the CPU to explore further, Python runs out of stack space.  While we could alter the stack size allocation, there is a better approach.

### 03
TODO
### 04
TODO