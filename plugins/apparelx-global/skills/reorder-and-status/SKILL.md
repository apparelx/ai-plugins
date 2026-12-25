---
name: reorder-and-status
description: Use when an ApparelX Global member asks about their own orders, shipments, tracking numbers or order documents, or wants to reorder materials from a past order.
---

# Reorders and order status (ApparelX Global)

The order history tools work only for members who kept "Also read your order history and status" checked on the consent screen when connecting. When a tool refuses because the connection has no order history access, ask the user to connect ApparelX again from the AI app and keep that box checked. Pass the user's language in `language`.

## Order status

- `order_list` lists the member's own orders, newest first. `status` is open (not fully shipped yet), shipped (shipped or partly shipped) or all. Filter by order dates or by a keyword (product number, brand name, item code or item name).
- `order_get` returns one order: status, amounts, payment method, lines, shipments (carrier, tracking number and tracking page) and the ApparelX page where the order documents (order details, delivery note or invoice, receipt) are printed.
- `order_changes` returns only the orders that changed after a time (`since`): new orders, status, estimated shipping date, shipments, tracking numbers and cancellations. Use it for a daily check or when the user asks what is new, and start the next check from `nextSince` of the last result. When nothing changed, say so briefly.
- Estimated shipping dates are not confirmed dates.
- Orders of other people in the company, delivery addresses, phone numbers and email addresses are not returned. Say so when asked.

## Reorder

1. Use `order_list` and `order_get` to agree with the user on the order and the lines (`detailId`).
2. `cart_add_from_order` adds all lines or the chosen lines to the AI bag with today's prices and checks (not the old prices).
3. Continue as in "From the bag to the order": show the lines with `cart_get_bag`, the subtotal with `cart_estimate_total`, and give the URL from `order_prepare`.

## Frequent and recent items

- `catalog_get_my_lists` with purchased, recent, favorites or recommended.
