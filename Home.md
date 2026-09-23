This GitHub project contains my work on the first 100 problems at ProjectEuler.net (Note that there are many more than 100 problems, but they request that no solutions beyond the first 100 problems be published outside their site.  I expect it will be a while before I have to worry about this limitation.  Anything beyond that will need to be in a private repo).

### General information about ProjectEuler.net
Project Euler is a free website that promotes exploration into computational mathematics by providing a series of problems to solve, each of which requires the writing of code to solve the problem in a reasonable amount of time.  Often, a smaller version of the problem is provided as an example, and then the problem requests the answer for a much larger version of the problem.  Often, the small version of the problem can be easily solved with a naive "brute force" approach - but the problems scale up so quickly that the same approach fails on the larger problem.  In most case, a better algorithm can be used that solves the larger problem much faster (usually orders of magnitude faster).  A classic example would be sorting a random list of numbers - a small list can be easily sorted with a simple shell sort, but shell sort execution time rapidly grows with the number of elements to sort, and a better sort algorithm (such as a quick sort) can produce much faster sorts on large numbers of elements.

The general goal is provide motivation to examine the backgrounds of the various problems, resulting in a deeper understanding of the mathematics behind these problems.  Also, the problem spaces cover a range of areas in mathematics not typically covered outside advanced mathematics studies, and these problems can provide an introduction into these areas.

To learn more, follow this link to [ProjectEuler.net](https://projecteuler.net)

### About these files
This repository contains my working files as I explore the Project Euler problems.  My original intent was to get a deeper understanding of the Python programming language, and I figured these problems would be a good way to explore the numerical processing capabilities of Python - I have a strong professional background in C/C++, Java, COBOL and other languages, and wanted to add Python to the mix.  As a result, Python is now my preferred scripting language - and I have picked up knowledge in various areas of mathematics as well.

Each problem has its own wiki page for notes and discussion about the problem, various solutions I have developed, and any other items I found interesting.  However, there are some standards I have developed across all the problems:
* My IDE of choice is Eclipse, and Python development in Eclipse is done via PyDev - follow the link to see more : [PyDev.org](https://www.pydev.org)
  * UPDATE : as I use Claude Code CLI more and more, I find that I use PyDev (and Eclipse) less and less - Claude types way faster and better than I do, and tends to generate fairly good code (sometimes with a few nudges required - rarely, requiring a huge kick to get the desired code - these occasions will be noted as they come up).
* While I like the fact that PyDev supports CPython, Jython, and PyPy, I am currently restricting myself to CPython.  All the libraries work with CPython, as it is the reference implementation of Python.  The version I am using is Python3 - as distinct from Python2, which is different enough syntactically that the distinction is worth stating.  The specific point release and the machine have both moved over the life of the project - it started on Mac OS X and currently runs on Linux under WSL2 on Windows 11 - which matters when comparing timings between older and newer pages, since the current machine is roughly 2.5x faster than the one the older plots were made on.  See [Timing Environment](https://github.com/maccergit/Euler/wiki/utils-Module#timing-environment) for the details.
* I have refactored some common code to its own "utils" project.  Projects that import this common code need to include the project in their "Project References" settings.  Importing the PyDev project from the repository will automatically set this.
* Projects are named "probNNNN", as I expect problem numbers to reach 1000 soon.  Each project includes a text description of the problem (copied from the problem description at Project Euler).  I may also include some timing information for each solution (was in the text description, but should be pulled into its own file).  Many problems have multiple implementations of the solution - often, an initial naive "brute force" implementation, along with alternative implementations using better algorithms or Python libraries.  These other implementations are the "exploration" part of the problem.
* Each of the implementations follows a standard template - headers (note the explicit use of UTF-8 to allow characters beyond ANSI), the code for the solution, some assertion testing (usually confirming the small example in the problem description), the display of the actual answer, and then timing information in two formats : a table showing the timing of the sample and actual problem, and a graphical plot showing how the implementation scales over a range of problem sizes.  For more timing details, see the wiki page for the [utils project](https://github.com/maccergit/Euler/wiki/utils-Module).
### A Note on AI Assistance
This project has gone through three eras, and it is worth being straight about them - though the honest summary is that the boundaries between them have stopped meaning anything.

The early problems were worked entirely by hand : my own research, my own code, and whatever I could dig out of Wikipedia and the Python documentation.  The middle era brought in Google's Gemini chatbot, used conversationally in a browser with results copied back and forth by hand - [Prob 0002](https://github.com/maccergit/Euler/wiki/Prob-0002-%E2%80%90-Even-Fibonacci-Numbers) section 06 is a fair example, where it took some pushing to get it to combine the standard formulas into a closed form, and it needed checking afterward.  The current era is Claude Code CLI, running directly against the repository, which is a different proposition again - it reads the code, runs the timings, generates the plots, and drafts the wiki prose.

Earlier versions of these pages carried a marker reading "*everything beyond this point has been built using AI assistance*".  Those markers have been removed, because they are no longer true in any useful sense.  I have gone back and reworked older pages, re-run old measurements, corrected conclusions I had thought settled, and extended problems I had considered finished.  The AI fingerprints are everywhere by now, and there is no clean line left to draw.

What is worth calling out is the division of labour, because it is not what I expected going in.  The code is the least of it - I can write the code.  Where this has genuinely changed the project is in **suggesting the more advanced topics and then researching them in depth**.  The matrix-exponentiation approach in Prob 0002 arrived as the question "have you tried matrix exponentiation?", and ran all the way to a [reference page](https://github.com/maccergit/Euler/wiki/Matrix-Form-of-Linear-Recurrences) on eigenvalue decomposition.  Prob 0005 had ten solutions and a settled conclusion; it now has fourteen, a withdrawn conclusion, and a [second reference page](https://github.com/maccergit/Euler/wiki/Bignum-Multiplication) on how CPython multiplies large integers.  Those are directions I would not have found on my own, and the depth of the writeups on them is mostly AI research rather than mine.

Two things I have insisted on throughout.  Every performance claim is **measured on the machine in front of me** rather than quoted from documentation or recalled from training data - and more than once the measurement has contradicted the confident explanation that preceded it.  And approaches that turn out *worse* get written up too, with the reason they lost, because a wiki that only records the winners is not a record of an exploration.

Where a specific idea came from a prompt or from an AI code review, I still say so in place.  Those notes are about where the *idea* came from, which is worth knowing; they are no longer a disclaimer about the tooling.

### Project Pages
* [Prob 0001 ‐ Multiples of 3 and 5](https://github.com/maccergit/Euler/wiki/Prob-0001-%E2%80%90-Multiples-of-3-and-5)
* [Prob 0002 - Even Fibonacci Numbers](https://github.com/maccergit/Euler/wiki/Prob-0002-%E2%80%90-Even-Fibonacci-Numbers)
* [Prob 0003 - Largest Prime Factor](https://github.com/maccergit/Euler/wiki/Prob-0003-%E2%80%90-Largest-Prime-Factor)
* [Prob 0004 - Largest Palindrome Product](https://github.com/maccergit/Euler/wiki/Prob-0004-%E2%80%90-Largest-Palindrome-Product)
* [Prob 0005 - Smallest Multiple](https://github.com/maccergit/Euler/wiki/Prob-0005-%E2%80%90-Smallest-Multiple)
* [Prob 0006 - Sum Square Difference](https://github.com/maccergit/Euler/wiki/Prob-0006-%E2%80%90-Sum-Square-Difference)
* [Prob 0007 - 10001st Prime](https://github.com/maccergit/Euler/wiki/Prob-0007-%E2%80%90-10001st-Prime)
* [Prob 0008 - Largest Product in a Series](https://github.com/maccergit/Euler/wiki/Prob-0008-%E2%80%90-Largest-Product-in-a-Series)
* [Prob 0009 - Special Pythagorean Triplet](https://github.com/maccergit/Euler/wiki/Prob-0009-%E2%80%90-Special-Pythagorean-Triplet)
* [Prob 0010 - Summation of Primes](https://github.com/maccergit/Euler/wiki/Prob-0010-%E2%80%90-Summation-of-Primes)
* [Prob 0011 - Largest Product in a Grid](https://github.com/maccergit/Euler/wiki/Prob-0011-%E2%80%90-Largest-Product-in-a-Grid)
* [Prob 0012 - Highly Divisible Triangular Number](https://github.com/maccergit/Euler/wiki/Prob-0012-%E2%80%90-Highly-Divisible-Triangular-Number)
* [Prob 0013 - Large Sum](https://github.com/maccergit/Euler/wiki/Prob-0013-%E2%80%90-Large-Sum)
* [Prob 0014 - Longest Collatz Sequence](https://github.com/maccergit/Euler/wiki/Prob-0014-%E2%80%90-Longest-Collatz-Sequence)
* [Prob 0015 - Lattice Paths](https://github.com/maccergit/Euler/wiki/Prob-0015-%E2%80%90-Lattice-Paths)
* [Prob 0016 - Power Digit Sum](https://github.com/maccergit/Euler/wiki/Prob-0016-%E2%80%90-Power-Digit-Sum)
* [Prob 0017 - Number Letter Counts](https://github.com/maccergit/Euler/wiki/Prob-0017-%E2%80%90-Number-Letter-Counts)
* [Prob 0018 - Maximum Path Sum I](https://github.com/maccergit/Euler/wiki/Prob-0018-%E2%80%90-Maximum-Path-Sum-I)
* [Prob 0019 - Counting Sundays](https://github.com/maccergit/Euler/wiki/Prob-0019-%E2%80%90-Counting-Sundays)
* [Prob 0020 - Factorial Digit Sum](https://github.com/maccergit/Euler/wiki/Prob-0020-%E2%80%90-Factorial-Digit-Sum)
* [Prob 0021 - Amicable Numbers](https://github.com/maccergit/Euler/wiki/Prob-0021-%E2%80%90-Amicable-Numbers)
* [Prob 0022 - Names Scores](https://github.com/maccergit/Euler/wiki/Prob-0022-%E2%80%90-Names-Scores)
* [Prob 0023 - Non-Abundant Sums](https://github.com/maccergit/Euler/wiki/Prob-0023-%E2%80%90-Non%E2%80%90Abundant-Sums)
* [Prob 0024 - Lexicographic Permutations](https://github.com/maccergit/Euler/wiki/Prob-0024-%E2%80%90-Lexicographic-Permutations)
* [Prob 0025 - 1000-Digit Fibonacci Number](https://github.com/maccergit/Euler/wiki/Prob-0025-%E2%80%90-1000%E2%80%90Digit-Fibonacci-Number)
* [Prob 0026 - Reciprocal Cycles](https://github.com/maccergit/Euler/wiki/Prob-0026-%E2%80%90-Reciprocal-Cycles)
* [Prob 0067 - Maximum Path Sum II](https://github.com/maccergit/Euler/wiki/Prob-0067-%E2%80%90-Maximum-Path-Sum-II)
### Reference Pages
Some topics come up across several problems, and are long enough that explaining them in place would derail the problem they came up in.  Those are split out here.  Each one lists the problem pages that link to it, in a "References" section at the bottom.
* [Matrix Form of Linear Recurrences](https://github.com/maccergit/Euler/wiki/Matrix-Form-of-Linear-Recurrences) - how the closed form for a linear recurrence falls out of the eigenvalue decomposition of its companion matrix.  The mathematical foundation for the matrix-exponentiation approach to Fibonacci-style problems.
* [Bignum Multiplication](https://github.com/maccergit/Euler/wiki/Bignum-Multiplication) - what a Python `int` is underneath, and the algorithms used to multiply large ones : schoolbook, Karatsuba, Toom-Cook, and FFT.  Why the cost is not what the pencil-and-paper method suggests, and why the *order* in which a set of numbers is multiplied changes the total time.
* [utils Module](https://github.com/maccergit/Euler/wiki/utils-Module) - the shared timing and plotting helpers used by every solution.
### Works In Progress / TODO / Areas to Investigate
This is work waiting to be done, listed here so I don't forget what still needs attention : 
* Using AI to investigate deeper - see [A Note on AI Assistance](#a-note-on-ai-assistance) above.  It started as a way of running through solved problems looking for what I had missed, which worked better than expected : it reads like a code review, and it keeps turning up areas of exploration well beyond what I had found.  I expect it to help with the items listed below too.
* Prob 0009 : Dickson's method, when s and t are coprime - see wikipedia "Formulas for generating Pythagorean triples", "Dickson's method"
* Prob 0009 : code from problem discussion (builds on diophantine)
* Prob 0011 : Investigate using NumPy library stride_tricks for sliding window/successive slices in solutions.
* wiki pages for prob0027 - prob0033
* Latest probs to work on (currently prob0034)
### Final Notes
This is a work in progress, and probably always will be.  It is one hobby among many, and thus only sporadically gets attention.  This repo was created because I discovered things were getting complex enough to need version control, and I needed a way to store projects that was not tied to a particular machine.  For a similar project with a focus on Python string processing capabilities and bioinformatics, see the [Rosalind](https://github.com/maccergit/Rosalind) repository.