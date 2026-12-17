---
name: check-stock
description: Check stock in Marqetir. Use when the user asks what is in stock, low or sold out, how many of a product, size or colour are left, which warehouse holds it, or wants a stock number in Marqetir corrected.
---

# Check stock

Reading is the default. Change a number only when the user asks for that change.

## One product

1. `marqetir_products_list` with `search` finds the product by title, by its SKU or by the SKU of one of its sizes or colours.
2. `marqetir_inventory_get` with the product's own `sku` returns a row for each variant and warehouse. A variant's SKU is refused there, so use the product's. A product with no SKU cannot be read or changed by SKU: report the `stock` that `marqetir_products_list` gives it, say it is the total over its sizes and warehouses, and say that a number for it is changed in Marqetir. Never report it as zero stock.
3. Report `available_quantity`, which is `quantity` less what open orders have reserved. Name variants by their SKU, and mark rows where `is_low_stock` or `is_out_of_stock` is true.

## The whole catalogue

`marqetir_products_list` gives each product's `stock`: `available`, `status` and, when something is low, `low`. That figure adds up all variants, so a product with stock can still have one size sold out: read `marqetir_inventory_get` for the products with variants that matter to the question. Read 10 products at a time, since each comes with all its data, with `limit` and `page` until `meta.last_page`. With more than about 200 products, tell the user how many there are and ask whether to read them all or narrow it by brand or search word.

Show a short table with what is out of stock first, then what is low. Say how many products you read out of the total, so a partial answer never looks complete.

## Changing a number

1. Read the stock first. A row has three numbers: `quantity` (on hand), `reserved_quantity` (held for open orders) and `available_quantity` (on hand less reserved). `marqetir_inventory_set` writes the on-hand number and keeps the reservations as they are.
2. Work out which number the user means. When they name an available number, such as "8 available", the on-hand number to send is that number plus `reserved_quantity` (8 + 4 reserved = 12 on hand). When they count what is on the shelf, it is the on-hand number itself.
3. Show the SKU and warehouse, and on hand, reserved and available as they are now and as they will be after the change.
4. Say that the new available number also goes to the live listings that show it, where stock sync is on.
5. After a clear yes, read the row again with `marqetir_inventory_get` just before writing: an order can ship or arrive while the user decides. If on hand, reserved or available changed since you showed them, show the new numbers, work the change out again, and ask again; never write a number worked out from the old row.
6. Then call `marqetir_inventory_set` with `sku` (the product's), `warehouse_id`, `variant_id` for a variant, and `quantity` for the exact on-hand number or `delta` for a change to it such as -3. Never send both.
7. Repeat the on-hand, reserved and available numbers the answer returns.
