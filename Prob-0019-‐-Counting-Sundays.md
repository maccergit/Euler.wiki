Note that the problem needs to be carefully read - we are not looking for the number of Sundays in each year (typically 52), but instead we want the number times a month starts on a Sunday for each year (typically only couple times each year).

Not a heavy math problem, unless we try to get sophisticated.  Direct approach will involve modulo math for leap years (remember the 4-year/100-year/400-year rules), and will benefit from standard software engineering approach (divide and conquer, test driven development, etc...).

Investigate to see if Python includes useful libraries for date processing.
### 01 - WORK IN PROGRESS
Direct approach with "roll your own" date processing