---
name: bag-to-order
description: Use when an ApparelX Global member wants to check how an item can be bought, their prices and stock, add materials to their private AI bag, see the bag subtotal and prepare an order they confirm at the ApparelX checkout, including companies that require order approval.
---

# From the bag to the order (ApparelX Global)

The price, bag and order tools work only after an ApparelX member signed in when connecting. The tools never place orders. An order is accepted only when the member checks it and confirms it on the ApparelX website. Pass the user's language in `language`.

## 1. Check how the item can be bought

- Use `catalog_get_buying_options` for units, colors, sizes and types, the order quantity rule (with the nearest allowed quantity), options (required, added automatically, their prices and lead times), the sample book, pre-orders, and whether the item can only be ordered on its product page.
- Take color and size codes from `catalog_get_material`. Never make them up.
- When a quantity breaks the rule, show the nearest allowed quantities and let the user choose.

## 2. Prices and stock

- `catalog_get_my_prices` returns the company's unit prices excluding tax, in the account currency, with quantity price breaks. `catalog_get_availability` returns stock, shortage and the estimated shipping date from Japan. Say that the estimated shipping date is not a confirmed date.

## 3. Add to the AI bag

- `cart_add_items` adds up to 20 lines per call. Without `bagId` it uses the newest AI bag or creates one. Send a `requestId` so that a retry does not add the lines twice.
- The AI can change only the member's own AI bags (up to 3 per person). It never changes the main bag, shared bags or bags waiting for approval.
- Show the lines with `cart_get_bag`. `cart_set_quantity` sets the quantity to the given number (it does not add). `cart_remove_lines` removes lines, so ask the user before you remove anything.
- Tell the user that the bag is on the ApparelX Cart page at any time.

## 4. Subtotal

- `cart_estimate_total` returns the items subtotal and the checkout URL for orders on the global site. Shipping, duties and the total are shown at the ApparelX checkout. Nothing is reserved or ordered.

## 5. Prepare the order

- `order_prepare` creates a draft from an AI bag (`bagId`) or from up to 20 items and returns a URL. Give the URL to the user.
- On the global site, orders continue at the ApparelX checkout, where the member chooses the delivery address, shipping and payment and confirms.
- When the company requires order approval, the page offers to request approval. The AI cannot approve orders; an approver at the company approves on ApparelX.
- Drafts expire after 7 days.

## 6. Check what happened

- `order_get_draft` tells whether the draft waits for approval, was approved or declined, or was ordered (with the order number and total).
- Say "ordered" only after `order_get_draft` shows an order number. Until then, ask the user to confirm on ApparelX.

## When the user is not connected

- `cart_make_link` turns a list of items and quantities into an "add to bag" link without any login. The member who opens it signs in and adds the items with one click. The link can be used once, expires after 7 days and holds no prices.

## Never

- Never ask for card numbers, passwords or other payment details in the chat. Payment happens only on ApparelX.
- Never add quantities or colors the user has not confirmed. Ask when in doubt.
