# Marqetir for Claude

Work on your [Marqetir](https://marqetir.com) account from a conversation with Claude: write draft listings for Allegro, eMAG and Kaufland, see what is low or out of stock, and get orders ready to ship.

Claude writes the text in this plugin's own flows. Marqetir also has [its own AI](#marqetirs-own-ai), another AI model run by Google (Gemini) and DeepSeek, which writes some listing content in the cases below.

Claude prepares and you decide. No tool in this plugin publishes a listing, ships an order or cancels one: Claude gives you a link, and you press the button in Marqetir.

## What you need

- A Marqetir account.
- A member who may manage your team, which admins can, to approve the connection. No key is needed: you sign in to Marqetir.

When you connect, Marqetir shows what Claude asks to do. Untick what Claude should not have:

| To | Scopes |
|---|---|
| Check stock | `products:read`, `inventory:read` |
| Draft listings | `products:read`, `listings:read`, `listings:write` |
| Prepare orders for shipping | `orders:read`, `products:read`, `inventory:read` |
| Change stock when you ask for it | `products:read`, `inventory:read`, `inventory:write` |

## Connect

- **Claude Code**: enable the plugin, run `/mcp`, choose **marqetir** and sign in. Your browser opens Marqetir: check that the page names your organisation and you, and click **Approve**.
- **Claude on the web, desktop and mobile**: the skills load with the plugin. Add the connector from the plugin's page under Connectors, or as a custom connector with the address `https://app.marqetir.com/mcp` and sign-in method OAuth, with Claude's own OAuth client and no client ID or secret. Click **Connect**, sign in to Marqetir and approve.

The [setup guide](https://app.marqetir.com/docs/mcp) shows each step and every tool.

## Skills

- **draft-listing** - "Draft a Kaufland listing for the black mug." Claude writes the title and description in the marketplace's language from your product data, shows you the text, saves it as a draft and gives you the link where you publish it. If you say yes to saving a category, Marqetir's own AI fills in that category's attributes.
- **check-stock** - "What is running low?" Claude reads stock per product, size and warehouse. It changes a number only when you ask for that change.
- **prepare-shipping** - "Which orders can go out today?" Claude lists open orders, checks the stock for them, and gives you each order's shipping form with the carrier and tracking number filled in.

## Marqetir's own AI

Some of what you get through this plugin is written by another AI model, not by Claude. Marqetir has its own AI for listings, and a request from Claude starts it in these cases:

| When | What Marqetir's AI does |
|---|---|
| You ask for Marqetir's AI by name to rewrite a listing | Writes the title, description, short description and search terms again, and fills in attributes |
| You say yes to saving a category, except on a live Kaufland listing | Reads the product's text and fills in that category's attributes |
| You ask for a new draft written by Marqetir's AI instead of Claude | Picks the category and writes the text and attributes |
| A product is changed while one of its listings is still empty in Marqetir | Writes that listing, as for a new draft |

In all but the second case it can also translate the text and read the product's photos, and it uses one AI transformation of your monthly allowance. When Claude starts it, it never edits or makes a photo.

Two companies run the models:

- **Google** (Google Cloud EMEA Limited, the Gemini API) picks categories, reads photos and writes part of the listing content. It does all of the work for an organisation that has ever connected Amazon, or whose admin switched on "Keep our AI calls off DeepSeek" in Marqetir under Organization settings, AI processors. It can also take over while DeepSeek is unavailable.
- **DeepSeek** (Hangzhou DeepSeek Artificial Intelligence Co., Ltd., China) writes and translates listing text and fills in attributes for every other organisation.

They receive product and listing content, such as titles, descriptions, attributes and SKUs. Photos go to Google only. Neither receives an order or buyer data.

The [privacy policy](https://marqetir.com/privacy-policy), section 6.2, lists every AI provider of Marqetir. It also names OpenAI and xAI, set up as alternatives: neither answers any of these requests today.

## What this plugin sends and fetches

The plugin is text and settings. It runs no code on your computer, installs nothing and has no hooks.

It connects to one server, `https://app.marqetir.com/mcp`, run by Marqetir (Kyuroku d.o.o.):

- **Sent**: the token of your sign-in, which Claude renews by itself, and what Claude fills in when it calls a tool, such as a search word, a listing's text, a stock number or a tracking number.
- **Fetched**: the name and email of the person who approved the connection, and the products, listings, stock, orders and marketplace connections of your own organisation, as far as the approved scopes allow. Orders include the buyer's name, email and address only when the person who approved may see buyer data in Marqetir.
- **Passed on**: when [Marqetir's own AI](#marqetirs-own-ai) runs, Marqetir sends product and listing content to Google or DeepSeek.
- **Kept**: what a tool changes is saved in your Marqetir account. Marqetir also records each call's tool, connection, result and time for 90 days; that record does not hold what was sent or returned. Error monitoring can hold the values of a call.

A change to a live listing, a product or stock reaches the marketplace through your account's automatic sync settings, as the same change made in Marqetir does.

Details: [privacy policy, AI assistants](https://marqetir.com/privacy-policy#ai-assistants).

## If something does not work

- **401, or Claude asks you to sign in again**: the connection ended. It ends when someone ends it in Marqetir under Organization settings, API Keys, Connected apps, when the member who approved it leaves the team or loses the right to manage it, or after 30 days unused. Connect again.
- **`INSUFFICIENT_SCOPE`**: the connection lacks a scope from the table above. Connect again and leave that scope ticked.
- **No connected marketplaces**: connect one in Marqetir first.

Questions and security reports: info@marqetir.com. If a connection may be misused, end it first in Marqetir under Organization settings, API Keys, Connected apps.

## License

MIT, see [LICENSE](LICENSE).
