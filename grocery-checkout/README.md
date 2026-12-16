# Grocery checkout

A customer scans three cartons of milk, then puts two back. The receipt should show one carton, and the next customer should still be able to buy the other two.

This Python checkout keeps the basket separate from the stock file. Scanning the same item again increases its quantity. Changing the quantity to zero removes it. Only a completed sale changes the file, so cancelling a basket leaves the inventory intact.

[Open the checkout notebook](Grocery%20Checkout.ipynb) to see a sample sale, the receipt and the stock left after payment.

## Run the checkout

Download the notebook and open it locally with Python 3.10 or later. GitHub shows a preview. The buttons work in a running Jupyter session.

```sh
python -m pip install jupyterlab ipywidgets
python -m jupyterlab
```

Open **Grocery Checkout.ipynb**, select **Run All Cells** and scroll to **Try the checkout**.

1. Press **+** once for milk and twice for apples. The total should be 23.40 SEK.
2. Use **−** to put an item back. The buttons stop at zero and at the stock limit.
3. Choose **Clear basket** to cancel or **Pay** to save the sale and display the receipt.

The next customer starts with the remaining stock. Running all cells again resets the sample inventory. The demo uses a temporary CSV file and simulates payment. It assumes one register at a time.

The final cell also supports typed commands. It uses a separate inventory so it won’t affect the buttons.
