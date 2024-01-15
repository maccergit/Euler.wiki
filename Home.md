This GitHub project contains my work on the first 100 problems at ProjectEuler.net (Note that there are many more than 100 problems, but they request that no solutions beyond the first 100 problems be published outside their site.  I expect it will be a while before I have to worry about this limitation).

### General information about ProjectEuler.net
Project Euler is a free website that promotes exploration into computational mathematics by providing a series of problems to solve, each of which requires the writing of code to solve the problem in a reasonable amount of time.  Often, a smaller version of the problem is provided as an example, and then the problem requests the answer for a much larger version of the problem.  Often, the small version of the problem can be easily solved with a naive "brute force" approach - but the problems scale up so quickly that the same approach fails on the larger problem.  In most case, a better algorithm can be used that solves the larger problem much faster (usually orders of magnitude faster).  A classic example would be sorting a random list of numbers - a small list can be easily sorted with a simple shell sort, but shell sort execution time rapidly grows with the number of elements to sort, and a better sort algorithm (such as a quick sort) can produce much faster sorts on large numbers of elements.

The general goal is provide motivation to examine the backgrounds of the various problems, resulting in a deeper understanding of the mathematics behind these problems.  Also, the problem spaces cover a range of areas in mathematics no typically covered outside advanced mathematics studies, and these problems can provide an introduction into these areas.

To learn more, follow this link to [ProjectEuler.net](https://projecteuler.net)

### About these files
This repository contains my working files as I explore the Project Euler problems.  My original intent was to get a deeper understanding of the Python programming language, and I figured these problems would be a good way to explore the numerical processing capabilities of Python - I have a strong professional background in C/C++, Java, COBOL and other languages, and wanted to add Python to the mix.  As a result, Python is now my preferred scripting language - and I have picked up knowledge in various areas of mathematics as well.

Each problem has its own wiki page for notes and discussion about the problem, various solutions I have developed, and any other items I found interesting.  However, there are some standards I have developed across all the problems:
* My IDE of choice is Eclipse, and Python development in Eclipse is done via PyDev - follow the link to see more : [PyDev.org](https://www.pydev.org)
* While I like the fact that PyDev supports CPython, Jython, and PyPy, I am currently restricting myself to CPython.  All the libraries work with CPython, as it is the reference implementation of Python.  The version I am using is Python3, specifically 3.11.5 on Mac OSX Ventura.  I have another repository containing files for a talk I gave at a Boulder Python Users Group meeting comparing performance of CPython, Python, and PyPy - but it used Python 2, and is now very out of date.
* I have refactored some common code to its own "utils" project.  Projects that import this common code need to include the project in their "Project References" settings.  Importing the PyDev project from the repository will automatically set this.

TODO - finish this
