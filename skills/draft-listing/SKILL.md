---
name: draft-listing
description: Draft or improve a marketplace listing in Marqetir. Use when the user wants to list a product on Allegro, eMAG, Kaufland or another marketplace connected in Marqetir, or to write, translate or fix the title, description or category of a Marqetir listing. Claude writes the text. Marqetir's own AI, another AI model run by Google (Gemini) or DeepSeek, writes text or attributes only after the user agrees.
---

# Draft a marketplace listing

The result is a saved draft and a link. The user publishes it in Marqetir; no tool here does.

1. **Find the product.** `marqetir_products_list` with `search` (a title or SKU), then `marqetir_products_get` for its full data. If several products match, ask which one.
2. **Find the marketplace.** `marqetir_marketplaces_list` gives the connected marketplaces with their region. If the one the user wants is missing, say that it has to be connected in Marqetir before anything can be published there, and ask whether to prepare the draft anyway. Regions are written as Marqetir writes them: `allegro-pl`, `allegro-cz`, `allegro-sk` and `allegro-hu` for Allegro, and the two-letter country code for Kaufland and eMAG, such as `de` or `ro`.
3. **Look for an existing listing.** The product's `listings` name each listing's marketplace, region and status. Work on the one that is there instead of creating a second one. More than one can match a marketplace and region, such as one listing per size or colour on Kaufland and eMAG: then show each with its id, status and what tells it apart, and ask which one to change. If its status is anything but `draft`, read "A listing that is not a draft" below before you change it.
4. **Find the category.** `marqetir_categories_search` with `marketplace`, `region` and `leaf_only` true. It matches whole words only, so search one plain noun and try its singular, plural and a synonym. Kaufland's and Allegro's categories are in English; eMAG's are mostly in the country's language. Offer the two or three best matches when the choice is not clear. If nothing fits, leave the category empty and say so.
5. **Write the text** in the language of the marketplace's country, from the product's own data only. Never add a material, size, certificate, warranty or claim the data does not hold; list what is missing and ask for it. Start the title with what the product is. Show the user the title, description, price and category, and wait for their approval.
6. **Save it.**
   - New listing: `marqetir_listings_create` with `product`, `marketplace`, `marketplace_region` (always, written as in step 2), `skip_ai` true and no `category_id`, which makes an empty draft. When a listing for that product, marketplace and region already exists, the call answers that listing instead of a new one, so check that the answer's region is the one you asked for and its status is `draft`; if it is not a draft, stop and read "A listing that is not a draft" below before any change. Then `marqetir_listings_update` with the approved text, and the category only as the category bullets below say.
   - Existing draft: `marqetir_listings_update` with only the fields that change.
   - Prices are whole numbers in minor units (1999 is 19.99), sent as `price_amount` with `currency`.
   - Saving a category runs Marqetir's AI: Marqetir fills in that category's attributes within about a minute, and where its own rules cannot read one from the product's data, its AI, another AI model run by Google (Gemini) or DeepSeek, reads the product's text for it. That edits no photo and uses none of the monthly AI allowance. So send `marketplace_category_id` only after the user answers yes to its own question that names Marqetir's AI, for example "Saving the category lets Marqetir's AI, run by Google or DeepSeek, read this product's text to fill in the category's attributes. Shall I save it?". Approving the text is no yes to this. Without a yes, send no category, and give the user the category's name and path so they can pick it in Marqetir. A new draft can still start with a category: the one the seller already set on the product for this marketplace, which Marqetir copies without its AI. Read it with `marqetir_listings_get` and tell the user which category the draft shows, or that it has none.
   - With a yes, put the category in `marketplace_category_id`, as the `id` from the search, never the `external_id`.
7. **Check it.** `marqetir_listings_get` shows the saved draft with its attributes. Name the ones that look wrong or are missing. `attributes` replaces the whole list, so send every attribute back when you correct one.
8. **Hand it over.** `marqetir_listings_request_publish` returns `publish_url`. Give the user that link. For a draft, say that nothing is on the marketplace until they press Save & sync live there. For a listing that was already active, say instead that the change can already be on its way through automatic sync, as below.

## A listing that is not a draft

An edit to an active listing can reach the marketplace by itself through the account's automatic sync. Say so and get a clear yes before `marqetir_listings_update`. When `text_kept_by_marketplace` is true (a live Kaufland listing), a new title or description stays in Marqetir only, and a new category does not start Marqetir's AI: the attributes that do not fit it go and none is filled in. Say that instead of asking the question about Marqetir's AI, and still save the category only after a yes.

## Rewriting with Marqetir's own AI

`marqetir_listings_retransform` replaces the listing's title and description, and uses one AI transformation from the user's monthly allowance. Another AI model writes that text, not Claude: Google's Gemini or DeepSeek, which receive the product's and the listing's content. Use it only when the user asks for Marqetir's AI by name, and tell them all of this first.
