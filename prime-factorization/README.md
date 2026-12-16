# Prime factorization

Take −756. Dividing by 2 twice leaves 189. Dividing by 3 three times leaves 7, so the full factorization is −1 × 2² × 3³ × 7.

For a whole list of numbers, it makes sense to find the possible prime divisors once. I used the sieve of Eratosthenes to build that list. Each number only needs part of it. In the example above, the next prime to try would be 5, but 5² already exceeds 7.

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
