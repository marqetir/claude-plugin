---
name: prepare-shipping
description: Get Marqetir orders ready to ship. Use when the user asks which marketplace orders are waiting to go out, wants a packing list, or has a carrier and tracking number for an order in Marqetir.
---

# Prepare orders for shipping

The result is a packing list and a link for each order. The user ships in Marqetir; no tool here does.

1. **List the open orders.** Call `marqetir_orders_list` once with `status` `confirmed` and once with `processing`, and read every page. The statuses are `new`, `confirmed`, `processing`, `shipped`, `delivered`, `cancelled`, `returned` and `refunded`. An order that is still `new` is not ready: call `marqetir_orders_list` with `status` `new` and `per_page` 1, and mention its `meta.total`.
2. **Read each order** the user wants to send with `marqetir_orders_get`: its items, quantities, address, payment status and earlier shipments. Order amounts are normal decimal numbers (30.70 is 30.70).
3. **Check the stock** for the items with `marqetir_inventory_get`. An item's `sku` can be a variant's: when it is refused, find the product with `marqetir_products_list` and `search`, call `marqetir_inventory_get` again with the product's `sku`, and read the row whose `variant_sku` is the item's. An open order's items may already be counted in `reserved_quantity`, so compare with `quantity`. Several orders can need the same row: add up what every order on the list needs from it before you compare, and when the total is more than `quantity`, name the orders that share it and let the user choose which go first.
4. **Show a packing list**: order number, marketplace, items with quantities, destination country, payment method and status, and what stands in the way, such as too little stock. Cash on delivery (a `payment_method` such as `cod`, `CASH_ON_DELIVERY` or the marketplace's name for paying on delivery) is paid on the doorstep, so such an order ships while its payment status still reads `pending` or `unpaid`, and that status stands in nothing's way. For any other order whose payment status is not `paid`, say so and let the user decide; never leave it out of the list for that alone. Show a buyer's name and address only for an order the user is about to pack. When `buyer_data_hidden` is true, say that the member who approved the connection may not see buyer details and that the order's page in Marqetir shows them to those who may.
5. **Ask for the carrier and tracking number** of each parcel. Never make one up. Both are optional, so an order can be prepared without them.
6. **Get the link.** `marqetir_orders_request_ship` with `order` set to the order's `id` from `marqetir_orders_list` or `marqetir_orders_get`, never its `marketplace_order_id` or a number the user typed: the two can coincide, and the wrong one opens another order. When the user names an order by its number, find it in the list first and show both. Add, when known, `carrier`, `tracking_number` and `tracking_url`. Give the user each `ship_url` beside its order number.
7. **Say what is left**: nothing has been sent, and the order ships when they press Ship Order on that page. If they ask afterwards, `marqetir_orders_get` shows whether it did.

If the user wants to cancel an order instead, `marqetir_orders_request_cancel` works the same way: it returns a link, and they cancel there.
