Note that the problem needs to be carefully read - we are not looking for the number of Sundays in each year (typically 52), but instead we want the number times a month starts on a Sunday for each year (typically only couple times each year).

Not a heavy math problem, unless we try to get sophisticated.  Direct approach will involve modulo math for leap years (remember the 4-year/100-year/400-year rules) and will benefit from standard software engineering approach (divide and conquer, test driven development, etc...).

Investigate to see if Python includes useful libraries for date processing.
### 01
A direct approach uses the fact that we can compute the day of the week for the start of the next "partition" given the day of the week of the current partition and the number of days in the next partition, using $nextStart = (currentStart + partitionSize) \mod 7$, assuming the start of the week is day 0.  Conventional partitions sizes are : 1 for "days" and 7 for "week".  For "month", the size varies by the month, and whether or not it is a leap year.  Setting "Sunday" to be day 0 is convenient.  We can then start knowing that 1 Jan 1900 is a Monday, and iterate through the months until we get to the current year.  We keep iterating through the months, keeping track of those that start on day 0.  Note that as the year moves farther away from 1900, the more months we need to walk to get to the current year : 

<img src="https://github.com/maccergit/Euler/assets/16789458/be57295f-589b-46de-a13d-de82bb96b743" height="400" />

### 02
One optimization we can make is to realize that we can use the partition of a "year" to get from 1900 to the current year.  The partitions size will be 365, or 366 on leap years.  Once we at the current year, we can then iterate through the months as before :  

<img src="https://github.com/maccergit/Euler/assets/16789458/81d1f2ca-6e70-47f1-9fda-77ebef18a885" height="400" />


