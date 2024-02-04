This is an exercise in moving around an array.  One of the first things to figure out is how to store the data, as this can have a significant impact on performance.
### 01
A direct approach in Python is to store the data as a list of lists.  Since lists can be accessed via indices, and we can also use slices to access pieces of lists, this is an easy approach.  Also, since lists are commonly used in Python, list access is highly optimized.  As a result, we see good performance with this direct approach : 

<img src="https://github.com/maccergit/Euler/assets/16789458/ac43836c-ff64-40b2-b18d-a81fc6ea2cce" height="400" />

The curve is interesting.  Apparently, short lists are fast enough that the other logic is dominated by the fast list processing.  As the lists get larger, performance degrades as we travers the lists.  Then, as the lists get even larger, there are fewer and fewer of them to process (because we don't go beyond the edges of the array), and this overwhelms the extra processing of the larger lists.
### 02
Since this the data is a large numeric array, it would seem to be a good candidate for NumPy, which provides special support for array processing.  However, experience has shown that with taking advantage of the vectorization provided by NumPy, simply replacing Python lists with NumPy arrays will actually decrease performance - any performance improvement is offset by the overhead of using NumPy.  This is shown here, where the list of lists is replaced with a NumPy array, but only the minimum changes to the code to use NumPy have been made.  Note the use of the same "list of lists" indexing into the NumPy array, as if it were still a list of lists : 

<img src="https://github.com/maccergit/Euler/assets/16789458/b25eba07-c2fc-4dad-bf13-e95ef086c045" height="400" />

### 03
As first step to improving the NumPy version is to replace the Python "list of lists" indexing with NumPy's array indexing - it's a small syntax change, but it appears to impact performance.  The change is to turn : 
```python
[index1][index2]
```
to : 
```python
[index1, index2]
```

<img src="https://github.com/maccergit/Euler/assets/16789458/aecee4e3-3469-4b07-8d26-2b0a0e086ba9" height="400" />

### 04
NumPy has built in support for finding diagonals of an array.  Replacing the code that finds the indices for the diagonals with NumPy's built in support results in an interesting change in the performance characteristics.  Note that since we don't want the full diagonal of the array, we use NumPy's ability to return a smaller array by using slices along each axis before finding the diagonal : 

<img src="https://github.com/maccergit/Euler/assets/16789458/42bfeb49-0e48-47b8-bf63-71f0cb3ccb74" height="400" />

TODO : Consider using taking full diagonals from the data array (the interface allows specifying which diagonal to use), and the slicing the result to the correct length.

### 05
TODO
### 06
TODO