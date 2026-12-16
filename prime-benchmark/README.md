# Prime testing in Python

How much does the size of an integer tell us about the cost of checking whether it is prime? This project compares two ways to answer that question. Trial division searches for a factor. Miller–Rabin looks for evidence that rules out a prime.

The benchmark holds digit count constant while varying the factors. On 12-digit primes, Miller–Rabin was about 558 times faster in this run. On 12-digit odd multiples of three, trial division was about 15 times faster because its first odd divisor worked.

- [Read the report](Prime%20Testing.pdf) for results, assumptions and limitations.
- [Explore the notebook](Prime%20Testing.ipynb) for the implementations, checks and benchmark.

To reproduce the experiment, install Python 3.10 or later, run `python -m pip install jupyter matplotlib sympy`, launch `jupyter notebook` and run the cells in order. The random seed is fixed. Timing varies by machine and load.
