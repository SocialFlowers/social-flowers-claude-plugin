---
name: place-flower-order
description: Guide a Social Flowers shopper who wants to order a selected bouquet through either delivery method with the connected Social Flowers ordering tools.
---

# Place a Social Flowers order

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

When the shopper wants to order, carry forward the bouquet and destination they already chose. Lead with the next step: “How would you like to send it?” Explain **Send With an Acceptance Link** (the recipient enters their address and chooses a date, and you only pay if they accept) and **Send With a Delivery Address** (you provide the address and choose the date). If they already chose a method, proceed with it. Ask for missing details only.

### Confirm the delivery method before collecting recipient details

- **Sender’s Choice** supports both **Send With an Acceptance Link** and **Send With a Delivery Address**. Sender’s Choice describes who chooses the bouquet design. The shopper chooses the delivery method separately. If they have given neither a delivery method nor a clear preference, offer both and ask which they want before requesting delivery details.
- If the shopper wants the recipient to provide the address or wants to share a link, use **Send With an Acceptance Link**. The recipient enters their own address and selects a date. Ask for recipient email or mobile only if Social Flowers will send the link. When the sender shares it privately, the recipient’s name is enough.
- Ask the sender for the recipient’s full address and delivery date only for **Send With a Delivery Address**. **Recipient’s Choice** is available only with an Acceptance Link.

## Prepare the order

Use the connected Social Flowers tools and follow their published input schemas. Continue checkout in chat when the ordering tools are available. If a required tool is unavailable, explain what is blocked. If the connector needs authorization, follow the connector sign-in steps below.

Use `get_products` to confirm the selected product code, destination, availability and exact total. Use the returned total including delivery and tax and the returned currency. If the item or price differs from the browsing result, tell the shopper and let them choose before proceeding. For Sender’s Choice and Recipient’s Choice, use the catalog range and call `get_total` with the sender’s chosen amount. Use the confirmed breakdown and currency in the summary and submit that exact total as a decimal string. If the quote fails, report the error and pause that order.

For **Sender’s Choice**, collect any optional design preferences the sender wants to include. Use catalog IDs for color, flower type and container style, and use `mood_text` for free-text design preferences. Send optional values only if the order tool schema supports them. If a requested preference cannot be represented, flag it before approval. **Recipient’s Choice** requires an Acceptance Link. Leave design selections to the recipient. For other products, check that the tool can represent all required selections before continuing.

For Lasting Flowers, use the exact selected product's catalog data. When it lists available_colors, collect one color and send its exact catalog ID in product.colors. Show the selected color name in the final order summary before approval. Omit product.colors for products without color options. Sender’s Choice uses its separate optional catalog design selections. For Recipient’s Choice, the recipient selects the design through the Acceptance Link.

Check the sender’s contact phone before showing the approval summary. Count digits without formatting. If there are fewer than 10 digits, ask for the complete number and wait for the correction.

Collect the sender’s display name, phone number and a nonblank **Flower Card Message** (1–200 characters). Ask for the message before showing the order summary.

- **Acceptance Link:** Collect the recipient’s name and ask whether Social Flowers should notify them by email or text, or the sender will share the link privately. Request only the chosen notification contact. Use null for each unused recipient email or phone field, including both for private sharing. When asking for this field in chat for any Acceptance Link order, including Recipient’s Choice, use this complete line exactly: **Message to Accept** — Your recipient sees this personal note from you when accepting your gift. In a checkout form, use **Message to Accept** as the complete label and the same sentence as helper text or placeholder. Keep “optional”, the character limit, example notes, and suggestions to leave it blank out of the collection prompt and form copy. Accept omission as null. Enforce the 320-character limit and mention it when asking the sender to shorten an overlong note. The recipient supplies the delivery address and date. Explain the temporary card authorization and that the charge occurs only if the recipient accepts.
- **Send With Address:** Collect the recipient’s name, contact phone, and complete address. Use the recipient’s postal code, country, and selected product code with `get_delivery_dates`. Let the sender choose from returned dates only. If none are available, offer to check another product or destination. Describe Lasting Flowers dates as approximate when the tool says they are approximate.

## Payment and confirmation

Ask the sender to enter or explicitly confirm their chosen email on the Social Flowers MCP authorization page opened through the connector. Verification codes belong only on that page. Never ask for or accept a code in chat or open the storefront sign-in for connector authorization. Never infer the email from Claude, recipient details, or an existing connector session.

If the sender needs to authorize or receives `CUSTOMER_SESSION_EXPIRED`, pause checkout. Invoke `start_checkout_sign_in` if available, using LIVE if the schema requires an environment. Direct the sender to the connector authorization action Claude presents. If the authorization fails or the action is unavailable, ask them to reconnect through the Social Flowers connector. Refreshing the tools list does not renew a buyer session. For other tool failures, describe the returned error without assuming the session expired.

Call saved-card tools only after the sender confirms their chosen account and that authorization is complete. After reauthorization, show any previously reviewed order summary again and obtain fresh approval before submitting. If a previous submission has an uncertain outcome, follow the retry rules below.

Call `get_credit_cards` for the selected order currency. Show only the masked information needed to choose the card and use the selected card ID internally. If a card must be added, request the secure card page with `add_credit_card` and show the returned link. Ask the user to enter card details directly on the hosted page. Never collect card numbers or security codes in chat. Refresh the saved-card list after the sender confirms the card was added.

Include any Sender’s Choice design preferences in the review. Before any submission, show a concise order summary with the bouquet and selections, recipient, sender display name and phone, **Flower Card Message**, all-in total and currency, and selected card brand and last four digits.

- For **Acceptance Link**, show who shares the link. If Social Flowers will send it, show the channel and destination for each notification. Show **Message to Accept** on its own line, with **None** if omitted.
- For **Send With Address**, show the recipient phone, full delivery address, and selected delivery date.

Wait for explicit approval after showing that summary. If any reviewed detail changes, show the revised summary and get fresh approval. Stop if the shopper cancels before submission.

Call `place_order_double_blind` for an Acceptance Link or `place_order_full` for delivery to a known address, using the connected tool’s input schema. Submit one bouquet per order with a unique idempotency key and the reviewed total as a decimal string. Preserve the exact request and key until there is a definitive result. An order tool result with API status 400 and code INVALID_REQUEST is a confirmed validation rejection. The labeled INVALID_REQUEST code in the tool error text also identifies this rejection when error metadata is unavailable. Explain that no order was placed and no card authorization occurred. After the issue is resolved, show the current order summary, obtain fresh approval, and use a new idempotency key. For a timeout, a generic error, or any otherwise unknown outcome, retain the exact original request and key; retry only that request with that key after the sender agrees. If the exact original request or key is unavailable, ask Customer Service to check before attempting another submission. For a confirmed decline, let the shopper choose a different card, review the revised order, ask for approval and use a new key. If verification expires, follow the fresh authorization steps above. Keep any pending order request and idempotency key subject to the retry rules above. If price or date is rejected, retrieve current choices and review any revision before submission.

For either order tool, when its current input schema exposes `tracking_reference`, send `Claude - SF Plugin V1`. Send `referrer_url` only if supported and the actual entry-page HTTP or HTTPS URL is available. Omit unavailable or unsupported inputs. Keep the tracking inputs identical on retries.

Confirm placement only from a validated successful tool response. Share the order number and returned status, and the Acceptance Link privately with the sender when returned. Claim a notification was sent only if the order response confirms it. When the result confirms Social Flowers sent the Acceptance Link, tell the sender: “Social Flowers sent the Acceptance Link to your recipient. You can also share it with them directly.” If the call fails or its outcome is unknown, report that status without saying the order was placed.

## Checkout photos

Use text-only checkout summaries, approval prompts, and order confirmations, including cards or forms generated by the host. Use the exact selected Social Flowers catalog product name and code, and the confirmed option name when applicable. Do not include product photos, thumbnails, image links, or generated illustrations in these checkout views. Do not search the web for product images or substitute another bouquet. If the shopper wants to see a photo, show the official Social Flowers catalog widget separately.
