---
name: find-materials
description: Use when searching the ApparelX Global catalog (www.apparel-x.com) for apparel fabrics and trims such as linings, interlinings, buttons, zippers and tapes by use, garment type, composition, weight, width, hand feel, color or size, comparing items, or finding alternatives to discontinued or out-of-stock items.
---

# Finding materials (ApparelX Global)

Use the ApparelX Materials Catalog tools. Anyone can search and compare without signing in. Prices, stock quantities and estimated shipping dates are shown only to ApparelX members who signed in.

Pass the user's language in `language` (en, ja, zh-CN, zh-TW, ko, vi, fr, it, es, pt, de or ar) so that names and texts come back in that language. Pass `country` (ISO 3166-1 alpha-2) when the user ships to a known country; items not sold there are left out.

## 0. When there is a list of codes, or a how-to question

- When lines already have a product code or an item name (a spec sheet, an order, an email), do not search line by line: pass up to 20 lines to `catalog_match_lines`. Use `matched` lines as they are and let the user choose for `several` and `candidates`. For `discontinued`, `notSoldInCountry` and `notListed`, tell the reason and look for an alternative.
- Answer questions about shipping fees, returns, payment, samples and accounts with `catalog_search_guides`, and link the `url` of the article. When `weak` is true, say that there is no article and give `contactUrl`.

## 1. Choose the category

- Map the use and the garment to a `category`. Examples: shell fabric `FABRIC`, lining `LINING`, interfacing `INTERLINING`, buttons `BUTTONS`, zippers `FASTNERS`, ribbons, tapes and cords `TAPECORD`, elastic `GOMME`, hooks `HOOKS`, pocketing `SLEEK`, fusible stay tape `STAYTAPE`.
- Look up codes with `catalog_describe` before you use them (topics categories, subcategories, materials, styles, collections, makers, fibers, handFeel, colors, tags). Do not filter with guessed codes.

## 2. Add one condition at a time

Add conditions to `catalog_search_materials` in this order instead of all at once:

1. Composition `fibers`, for example cotton 95% or more is `{"fiber": "COTTON", "minPercent": 95}` (up to 2 fibers).
2. Weight `weightGsm` in g/m². Convert oz/yd² by multiplying by 33.906 and momme by multiplying by 4.3056. When the user gives one number, search 10 to 15% around it.
3. Width `widthCm` (full width of the fabric).
4. Hand feel `handFeel`: levels of stretch, drape or crispness, luster, sheerness and thickness. Read the levels with `catalog_describe` (topic handFeel).
5. Functions such as water repellency or UV protection: search with words in `query`, then check the description, specification and tags with `catalog_get_material`. When the only evidence is the description text, say so.
6. Color with `colors` (white, black and so on) or `hexColors` (close to a color). For buttons and zippers use `size`, for example `15MM` or `80CM`.

- Filters listed in `ignoredFilters` of the result were not applied. Rephrase or drop them and search again.
- Besides the default relevance order you can sort by `recommended`, `popular` (best selling last month) or `newest`. For best sellers or new items, `sort` works without any other condition.
- To avoid items that are scheduled to be discontinued, pass `plannedDiscontinuation: false`.

## 3. No or few results

- Relax one condition at a time: widen the weight range, then drop hand feel, then drop color, then lower the minimum percent, then shorten `query`.
- Always tell the user which condition you relaxed.
- An empty result has `codeMatches` with the reason for each product code (excluded by another filter, no longer sold, not sold in the country, or not listed), and `relaxed` with the conditions to drop and how many items match then.

## 4. Compare and find alternatives

- Read the details of up to 10 items in one call with `itemIds` of `catalog_get_material` (call again with `remainingItemIds` if there are any).
- Put 2 to 5 items side by side with `catalog_compare_materials` and show the differences (composition, weight, width, hand feel, unit, order rule, stock band) as a table.
- For items that are scheduled to be discontinued (`plannedDiscontinuation` is true), out of stock or no longer sold, say so first and offer alternatives with `catalog_find_similar` (basis photo, handFeel or related).

## 5. How to answer

- For each item give the name, product code (`code`), composition, weight, width and the `url` of its ApparelX product page. Name ApparelX as the source and do not copy the catalog or its photos in bulk.
- Never guess prices or stock quantities. When the user is not signed in, say that connecting with an ApparelX member login shows their company's prices and stock.
- When the user is signed in, use `catalog_search_as_member` (filter by the company's unit price range or by items the company bought), `catalog_get_my_prices` and `catalog_get_availability`. Estimated shipping dates are not confirmed dates.
- To search the user's favorites, purchased items, recently viewed items or recommendations, use `catalog_get_my_lists`.
- When the user wants swatches or a sample book, draft a request with `catalog_request_samples`; the member confirms it on ApparelX (nothing is sent by the tool alone).
- Do not put people's names, addresses or phone numbers in search words.
