# SK Farms ordering prototype

A two-page farm ordering demo. The customer enters a product and quantity, then the page calculates an amount for Razorpay Checkout. The admin page reads saved orders from Supabase.

## Follow an order

1. [The order form](index.html) uses a fixed demo price of ₹50 per unit. Two units produce a checkout amount of 10,000 paise.
2. The checkout callback saves the product, quantity, phone number and payment ID in the `orders` table.
3. [The dashboard](admin.html) displays the stored fields.

## Test setup

Use a separate test project. Set the Supabase project URL, a browser publishable key and a Razorpay test key ID in your local copy of `config.js`. Define access policies for the `orders` table and use fictional customer data.

Run `python -m http.server 8000 --bind 127.0.0.1` from the project folder and open [the order form](http://127.0.0.1:8000/).

The prototype uses a browser callback. A live checkout would need server-side payment verification and an authenticated admin dashboard.
