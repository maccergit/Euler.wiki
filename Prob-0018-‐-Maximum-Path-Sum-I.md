### 01
One approach is to try and find all paths through the tree - but we already know that will be slow (the problem tells us that it does not scale), and implementing it appears to be a bit of trouble.  However, if we realize that the problem can be broken into pieces, we can try a recursive approach.  Note that from the root of the tree, there are only two paths that can be taken - each forming a sub-tree of the original tree, and the final result will be the larger of the largest path from each sub-tree plus the value for the root.  However, finding the largest path from a sub-tree is the same as the original problem, just with a smaller tree (the sub-tree).  The exit condition for the recursion is the trivial case of getting a tree that is just a single element - it's the value of the that element.  Note that memoization is probably not much gain here, as we are unlikely to get the same tree multiple times.

As the problem states, this is a small enough data set that we can solve this using brute force - but if we run this repeatedly using larger and larger subsets of the problem data, we can see that the execution time will rapidly grow beyond any reasonable value.  Since the number of paths doubles with each increase, it looks like we are looking at $\mathcal{O}({2^{limit}})$ execution time : 

<img src="https://github.com/maccergit/Euler/assets/16789458/ebb794f4-dc3c-4e6e-a7af-aee894ec3c26" height="400" />


