# Testing for primes in Python

Two 12-digit numbers can take very different amounts of time to check. If one is divisible by 3, trial division finds a factor almost immediately. If the other is prime, it has to keep looking all the way to the square root.

I compared trial division and Miller–Rabin on primes, odd multiples of 3 and products of two similarly sized primes. In this run, Miller–Rabin was about 558 times faster on 12-digit primes. Trial division was about 15 times faster on 12-digit multiples of 3.

- [Read the report](Prime%20Testing.pdf) for results, assumptions and limitations.
- [Explore the notebook](Prime%20Testing.ipynb) for the implementations, checks and benchmark.

To reproduce the experiment, install Python 3.10 or later, run `python -m pip install jupyter matplotlib sympy`, launch `jupyter notebook` and run the cells in order. The random seed is fixed. Timing varies by machine and load.
