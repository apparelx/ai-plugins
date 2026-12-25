---
name: source-from-spec
description: Use when turning a garment spec sheet, tech pack or bill of materials (text, table or image) into materials sourced from ApparelX Global part by part (shell fabric, lining, interfacing, buttons, zippers, tapes and more), with quantities, collected into one AI bag or an add-to-bag link.
---

# Sourcing materials from a spec sheet (ApparelX Global)

Pick ApparelX materials for each part of the garment from the spec sheet the user gives you (text, table or image). Search as in "Finding materials" and handle the bag and the order as in "From the bag to the order". Pass the user's language in `language`.

## 1. List the parts

- Extract the parts from the spec sheet: shell fabric, lining, interfacing, pocketing, buttons, zipper, hooks, snaps, tapes, elastic, thread, shoulder pads and so on.
- For each part, put the given conditions (composition, weight, width, color, size, count, consumption) in a table. Leave missing conditions empty instead of guessing, and ask the user about them.

## 2. Find candidates for each part

- Pass the lines that have a product code or an item name to `catalog_match_lines` first, 20 lines at a time, with the line number of the spec sheet in `ref`. When a line is not decided, show the candidates and let the user choose; for items no longer sold, offer an alternative. Search as below only for the parts without a code.
- Map each part to a category (shell fabric `FABRIC`, lining `LINING`, interfacing `INTERLINING`, pocketing `SLEEK`, buttons `BUTTONS`, zippers `FASTNERS`, tapes `TAPECORD`, elastic `GOMME`, hooks `HOOKS`, thread `SEWINGTHREADS`, shoulder pads `SHOULDERPADS` and so on).
- Find 2 or 3 candidates per part with `catalog_search_materials` and compare them with `catalog_compare_materials`. Avoid items scheduled to be discontinued, or say that they are.
- To match colors, search lining, zippers and thread with `hexColors` close to the shell fabric color.

## 3. Work out the quantities

- Quantity = consumption per garment × number of garments × (1 + loss rate). Ask the user for the loss rate if it is not given.
- Round up to the order rule from `catalog_get_buying_options` (unit, minimum, step, maximum) and show how much you rounded up. `items` checks up to 10 lines in one call.

## 4. Put it together

- Make one table with the part, item name, product code, color, quantity, unit and product page URL (and the unit price and subtotal for members).
- When the member is connected, add the lines with `cart_add_items` into one AI bag after the user confirms them (`newBag: true` keeps one bag per spec sheet), and give the URL from `order_prepare`.
- When the user is not connected, make one add-to-bag link with `cart_make_link` (up to 20 lines).
- For parts the user wants to check first, draft a sample request with `catalog_request_samples`.
