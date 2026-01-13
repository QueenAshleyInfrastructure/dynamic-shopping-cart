How did you dynamically create and append new elements to the DOM?
I used document.createElement() to create list items, spans, and buttons, then appended them to the cart using appendChild().

What steps did you take to ensure accurate updates to the total price?
I stored prices as numbers, updated a running total, and recalculated the display using toFixed(2) every time an item was added or removed.

 How did you handle invalid input for product name or price?
I validated input by checking for empty names, non-numeric values, and prices less than or equal to zero before allowing products to be added.

What challenges did you face when implementing the remove functionality?
The main challenge was ensuring the correct price was subtracted from the total when an item was removed, which I solved by storing the price in a data attribute.