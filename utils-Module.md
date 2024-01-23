This is a Python module that provides utility functions imported by the other projects.
### To Use
1. Make sure the "utils" project is also checked out, in addition to the project being worked on.  For example, if working on prob011, both "prob011" and "utils" will need to be checked out into the workspace - here is what they looked like when fully expanded in Eclipse (use the "twisties" on the left of the entries to expand the tree) - the name on the right of the project entries will be the name of your GitHub repo holding the project : 

<img src="https://github.com/maccergit/Euler/assets/16789458/1a8a5d42-218b-4996-9279-07c5c7ceb6b9" height="400" />

2. The project that will import the utilities needs to "reference" the "utils" project.  Thus, the "prob011" project will need to reference the "utils" project.  Do this right-clicking on the "prob011" project, select "Properties" to bring up the project properties, and then select "Project References" to show the projects that can be referenced.  Check "utils", and then "Apply and Close" : 

<img src="https://github.com/maccergit/Euler/assets/16789458/01aa1251-138b-467b-9b5b-0b667507ca08" height="400" />

3. The project needing to use functionality from the "utils" module can now import the "utils" module call code from the module : 

```python
import utils.timing
utils.timing.table_timing([1, 4], count, scale)
utils.timing.plot_timing([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], count, scale, "prob0011.01")
```
### utils.factor.gen_factors(limit)
This generator will return the prime factors one at a time for a provided value.  Once the last factor is returned, the generator exits.  To get all of the factors in a single unit, use a Python comprehension to repeatedly call the generator : 

```python
print([x for x in utils.factor.gen_factors(120)])
```
produces
```
[2, 2, 2, 3, 5]
```
However, the SymPy and pyprimesieve libraries have much faster factoring calls, and should be used instead.
### utils.prod.prod(iterable)
This simply returns the product of multiplying each element of "iterable" : 

```math
\displaystyle {\prod{elem}}, elem \in iterable
```
However, as of Python 3.8, "math.prod()" is available - it's faster, and should be used instead.
### utils.timing
Used to provide a wrapper around the Python "timeit" module to produce tabular or graphical display of performance of solutions.  Each of the projects uses these to provide timing info so we can compare algorithms and implementations.  Values for "count" and "scale" are typically chosen by hand using trial and error to come up with reasonable values that provide good timing information while still running in a reasonable amount of time (typically a couple seconds).  For example, if a solution tends to run in the milliseconds range, and I want to plot 10 points, then I will pick a count size of 100 : 100 count * 10 plot points * msec yields a total time in the seconds range.  Depending on how noisy the data is, the average of 100 runs / plot point may be good enough.

There are three functions defined : 
#### timing(parm, count, scale)
Wraps "timeit" to call the "solution()" method defined in each problem.  Assumes "solution()" takes a parameter, which is passed through from the provided arguments.  "timeit" is set up to run "solution()" multiple times, as specified by "count", and then an average time is computed.  The resulting time is then multiplied by "scale" to allow for return values in scales other than seconds.
#### table_timing(parms, count, scale, title = '')
Steps through the provided "parms" to run several timing runs.  "count" and "scale" are passed to the timing call above, along with the current part, to get a timing result for that parm.  The results are printed out in tabular format with an optional "title" string (default is no title).
#### plot_timing(parms, count, scale, title = '', ticks = True)
Similar to "table_timing()" above, but the results are graphed using PyPlot.  "scale" is also used to determine a scale key on the time axis of the plot (sec, msec, µsec, or nsec), along with an optional "title" string (defaults to no title).  Default behavior is to use every provided parm as a tick on the x-axis, but when there are more than 10-20 points, the ticks overlap and are messy - setting "ticks" to "False" allows PyPlot to automatically determine what ticks to use for the x-axis.