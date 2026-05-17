Typical approaches here involve converting between strings and numbers, taking substrings, and reversing strings.  It is possible to deal with the digits directly as numbers, but being able to convert the number to a string of digits makes it much easier to determine if it is a palindrome by simply seeing if the string and its reversal are equivalent.

Research into palindromic numbers on the web turns up a detailed wikipedia page that states that all palindromic numbers with an even number of digits are divisible by 11.  Since the problem states the palindrome should be the product of two numbers with the same number of digits, the resulting product will have an even number of digits (he product of two 3-digit numbers will be either 5 or 6 digits, and we are looking for the largest palindrome, which we can expect to be in the partition with 6 digits).  The PDF of notes provides a quick proof of why the resulting number will be a multiple of 11.

This is a *strong* assumption baked into the rest of the discussion : the answer is always the largest even-digit palindrome in the product space, and the divisibility-by-11 optimization depends on it.  The problem itself only asks about products of equal-digit-count numbers (which guarantees the largest product has an even digit count), so this holds throughout - but it is worth being explicit, because it shapes both the algorithms and the optimizations we apply.

With multiplication being commutative ($ab=ba$), we can cut the number of tests in half by avoiding duplicates : if we have tested $ab$, then we don't need to test $ba$.

### 01
This is a direct implementation that uses the optimizations listed above.  Again, Python's generator comprehension and string slice syntax make this easy to implement, even with the optimizations.  This approach scales so poorly with larger limits that it's not feasible to build a graph with many data points, so we just include the tabular output : 

|limit|time (msec)|
|-----|----|
|2|0.8716074000000074|
|3|75.1177406|
|4|7658.885900200001|

With each additional digit adding 2 orders of magnitude to the time, I would expect 5 digits to take more than 10 minutes.

### NOTES

Update : AI code review suggested two minor simplifications to `01.py` :

1. The original `is_palindrome` extracted both the string and its reversal into local names before comparing.  Python comparisons evaluate operands left-to-right and don't require named bindings, so the function collapses to a single expression :

   ```python
   def is_palindrome(x):
       return str(x) == str(x)[::-1]
   ```

   The reduction is purely cosmetic - both versions allocate the two strings, do the same comparison, and produce the same result.  The simpler form just removes the named intermediates that weren't being used for anything else.

2. The original computed the lower bound of the value range as `int('1' + '0' * (digits - 1))` - a string-building trick that produces "1" followed by `digits - 1` zeros, then parses it as an integer.  The arithmetic-native form is `10 ** (digits - 1)`, which is equivalent and idiomatic Python.  For `digits = 3`, both produce 100; for `digits = 4`, both produce 1000; and so on.  The string trick works (Python integer parsing handles arbitrary digit counts cleanly), but `10 ** (digits - 1)` is more direct, faster (skips the string formatting and parsing), and makes the intent obvious.