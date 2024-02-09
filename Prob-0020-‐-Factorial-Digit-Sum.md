Another quick one made super easy by Python.
### 01
Direct approach - compute $100!$, then convert to string, then iterate through string, convert each character back to a number, and sum them all up.  The factorial is simply the product of the numbers 1..limit.  This is so fast, we can go well beyond the stated problem : 

<img src="https://github.com/maccergit/Euler/assets/16789458/10e09b21-a617-49fb-a6ba-52e319ca721e" height="400" />

### 02
The standard Python math library includes a factorial function that turns out to be a bit faster than rolling our own : 

<img src="https://github.com/maccergit/Euler/assets/16789458/54f5c714-7fc3-4d88-b243-76be7f07afe3" height="400" />
