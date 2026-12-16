# Grocery checkout

A customer scans three cartons of milk, then puts two back. The receipt should show one carton, and the next customer should still be able to buy the other two.

This Python checkout keeps the basket separate from the stock file. Scanning the same item again increases its quantity. Changing the quantity to zero removes it. Only a completed sale changes the file, so cancelling a basket leaves the inventory intact.

[Open the checkout notebook](Grocery%20Checkout.ipynb) to see a sample sale, the receipt and the stock left after payment.

## Try it

Run the cells in order in Jupyter with Python 3.10 or later. The notebook uses the standard library and creates a small sample inventory in a temporary folder. Prices are in Swedish kronor.

In the last cell, uncomment the call to start a new sale. Enter an item code such as `101` for one carton of milk, or `101 3` for three. Use `set 101 1` to change the total to one. Type `pay` to finish or `cancel` to discard the basket.

The example assumes one checkout at a time. Two registers sharing a file could overwrite each other’s sales.
