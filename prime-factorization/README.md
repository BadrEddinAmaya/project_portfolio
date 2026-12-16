# Prime factorization

How can we split a batch of integers into prime powers without searching for the same divisors from scratch each time?

The notebook builds a shared list of primes using the sieve of Eratosthenes. For each number, it divides out every copy of a prime before moving on. The search ends as soon as the next prime squared exceeds the remaining value.

For example, −756 = −1 × 2² × 3³ × 7. The sign is recorded separately.

- [Open the Python notebook](Prime%20Factorization.ipynb) to explore the implementation and tests.
- [Read the one-page report](Prime%20Factorization.pdf) for a worked example, complexity analysis and validation results.

## Try it

Use Python 3.10 or later. Install Jupyter and the optional verification dependency with `python -m pip install jupyter sympy`. Launch `jupyter notebook`, open the notebook and run the cells in order.

Edit the call to `solve("-756 97 10201")`. It accepts whitespace-separated nonzero integers and returns one line per input.

```text
-1 2^2 3^3 7
97
101^2
```

The implementation targets batches of 32-bit integers. It rejects zero and displays 1 and −1 as themselves. All 20,005 test cases matched SymPy and reconstructed the original magnitude.
