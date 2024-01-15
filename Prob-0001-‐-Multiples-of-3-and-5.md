This is the first step in a very long journey and is pretty easy - it provides small taste of what is to come.

### Implementation 01
Simply loop through the numbers 1..limit, capture those that are divisible by 3 or 5, and sum them up.

Python's modulo operator and generator comprehension syntax make this super easy, and we don't care if the numbers get large in Python - it has built in automatic support for large numbers.  This is almost too easy in Python...

The sample limit of 10 and problem limit of 1000 are not a stretch for modern machines - the table timing output shows 1.4 µsec and 88.4 µsec on my current machine.  For the plot, I try to do what I can to show any broad trends I can while still running in only a few seconds (good for demos).  To stretch the machine and see if there is a larger trend, the plot data covers a much larger range of limits than asked for.  With the resulting times in milliseconds, the count is set to 100, so each plot point is the average of 100 runs for each limit point.  This helps reduce noise in the plot, but is still small enough to run the plot in a few seconds (millisec * 100 * 10 tick marks = seconds).  Appears to scale linearly (which matches my expectation) : 

<img src="https://github.com/maccergit/Euler/assets/16789458/61a7f921-a55e-4fd7-afaa-4b62cf76482e" height="400" />

### Implementation 02

Another brute force method, but smarter - because we count by 3's or 5's to skip the trial division.  However, we need to be careful to avoid double counting values that are multiples of both 3 and 5 (such as 15).  These will all be multiples of 15, so we can do the same approach to compute the sum of 15's and remove the extra value at the end : 
```math
```
