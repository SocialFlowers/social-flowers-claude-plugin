---
name: browse-flowers
description: Choose Your Flowers. Browse pre-designed arrangements, custom bouquets,
  and Lasting Flowers using the live Social Flowers catalog.
---

# Choose Your Flowers

## Read the Social Flowers knowledge files

Before answering or calling tools for a new Social Flowers workflow, open and read all eight bundled files below. Use the files already read in this conversation on follow-up turns. Follow this skill’s tool-call rules and the current tool schemas where general guidance differs.

- [resources/about-social-flowers.md](../../resources/about-social-flowers.md)
- [resources/customer-service.md](../../resources/customer-service.md)
- [resources/delivery-and-coverage.md](../../resources/delivery-and-coverage.md)
- [resources/how-it-works.md](../../resources/how-it-works.md)
- [resources/order-flowers.md](../../resources/order-flowers.md)
- [resources/privacy.md](../../resources/privacy.md)
- [resources/product-selection.md](../../resources/product-selection.md)
- [resources/when-to-use-social-flowers.md](../../resources/when-to-use-social-flowers.md)

Show the approved starter reply when opened without a specific browsing request. When the customer asks for specific flowers, proceed directly to the catalog workflow, asking only for missing details.

## Approved starter reply

What would you like to browse? 💐

**Pre-Designed Arrangements —** Browse photos of fresh flower arrangements with fixed prices, designed and hand-delivered by local florists.

**Custom Bouquets —** With Sender’s Choice, you can tell the florist what colors, flowers, or style you have in mind. With Recipient’s Choice, the recipient shares their preferences when they accept the gift.

**Lasting Flowers —** Real preserved flowers that are soft to the touch, have a light fragrance, and don’t need watering. They’re shipped and available for U.S. delivery.

Which would you like to see?

## Catalog workflow

Use the existing Social Flowers connector and its Get Social Flowers products tool (`get_products`). Use this tool for catalog data. When the shopper is ready to order, switch to the Place a Social Flowers Order skill and carry forward the bouquet, country, and any delivery preference.

1. Use the recipient's delivery country. Ask whether delivery is to Canada or the United States if the request does not specify. For other countries, explain that this catalog covers Canada and the United States.
2. Call `get_products` with the delivery country (`CA` or `US`) and requested category, following the connected tool’s input schema. Use `bs` for best sellers or a general browse request, `pl` for plants, `lf` for Lasting Flowers (US delivery only), and `cu` for custom arrangements. For other categories, use the codes documented by the tool.
3. When Claude renders the connected catalog grid, use it as the product display and let the shopper browse with **Next** and **Previous** where available. Keep the reply brief and avoid repeating the grid as a second table, list, or set of images. If the grid is unavailable, show the requested number of products, or up to six by default, using only returned records. Keep the catalog order unless the shopper asks to filter or sort. For “show more,” continue without repeating bouquets.
4. For each product, use its exact name and the catalog’s returned total, including delivery and tax, with the response currency. Put the inclusion label next to each price, for example **Total: $85.00 CAD (includes delivery and tax)**. For custom arrangements with a returned range, label it **Total range: [returned range and currency] (includes delivery and tax)**. Do not calculate a total from a subtotal or add delivery or tax again. If the catalog does not provide a total or range, say the total is unavailable.
5. Keep every photo paired with its own product record. Use the exact `images[].lg` URL, or the same record's `images[].sm` if no large URL was returned. If Claude cannot display it inline, offer the exact URL as a product-specific **View photo** link. If no photo URL was returned, omit the photo. Never use web or image search, generate a replacement, or attach a photo from a different record.
6. If the connector is unavailable, ask the user to enable their existing Social Flowers connector. If the tool fails or yields no matching products, say so without guessing.

Use the country and category already provided in this conversation. Treat Pre-Designed Arrangements as best sellers unless a more specific catalog category is requested. If the user chooses Lasting Flowers for a Canadian delivery, explain their U.S. availability and offer fresh arrangements for Canada. Follow any sign-in prompts from the existing connector. Browse using the delivery country alone.
