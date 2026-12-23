# Sign Customiser agent plugin

Connects an AI agent to a [Sign Customiser](https://www.signcustomiser.com/) Store through the hosted Sign Customiser MCP server.

Sign Customiser is the platform sign makers use to sell custom signs online: LED neon, channel letters, cut-out metal, stencil, lightbox and wooden signs. With this plugin, an agent can read and manage a Store's customisers, option families, pricing, products, orders and quotes, and start AI sign designs. Every call is limited to the one Store the merchant authorises.

- MCP endpoint: `https://mcp.signcustomiser.com` (Streamable HTTP)
- Overview: https://www.signcustomiser.com/mcp/
- Tool reference: https://www.signcustomiser.com/help/mcp/
- Support: https://www.signcustomiser.com/help/mcp/ or support@signcustomiser.com

## What these tools can do

Most tools only read. The tools below send something outside the Store, publish to the live storefront, delete, spend AI credits or change who can reach Store data. The list is generated from each tool's annotations and documented side effects in the server's tool manifest, and a tool can appear under more than one heading. The manifest is https://www.signcustomiser.com/help/mcp-tools.json, and each tool's reference page lists all of its effects.

### Send something outside the Store (email, webhooks, AI image providers, reports to Sign Customiser)

- [`report_feedback`](https://www.signcustomiser.com/help/mcp/tools/report_feedback/): Sends the report to the Sign Customiser team. Changes nothing in the Store.
- [`create_order`](https://www.signcustomiser.com/help/mcp/tools/create_order/): Creates one order and its line items against the store. Schedules the manufacturer order emails, which reach a real manufacturer and cannot be recalled. Records the order in the store analytics. Delivers the order.created webhook to every subscription for that topic. Runs onboarding synchronisation for the store.
- [`export_orders`](https://www.signcustomiser.com/help/mcp/tools/export_orders/): Queues one export job, which writes the CSV to storage and emails a download link to the store contact email. The email cannot be recalled, and the CSV contains shopper personal data. Changes no order.
- [`resend_order_email`](https://www.signcustomiser.com/help/mcp/tools/resend_order_email/): Queues the order email again, marked as a resend, for the recipient each customiser on the order is configured for. The email reaches a party outside Sign Customiser and cannot be recalled. Changes no order.
- [`resend_quote_email`](https://www.signcustomiser.com/help/mcp/tools/resend_quote_email/): Queues the quote email again, to the address the quote form sends to. The email reaches an inbox outside Sign Customiser and cannot be recalled. Changes no quote.
- [`create_webhook_subscription`](https://www.signcustomiser.com/help/mcp/tools/create_webhook_subscription/): Creates one subscription, so future events of that topic are delivered to the URL as outbound HTTPS requests. Issues a signing secret that is returned once and cannot be read back.
- [`update_webhook_subscription`](https://www.signcustomiser.com/help/mcp/tools/update_webhook_subscription/): Changes where future events of that topic are delivered, as outbound HTTPS requests to the new URL. Leaves the signing secret as it was.
- [`create_ai_sign_design_job`](https://www.signcustomiser.com/help/mcp/tools/create_ai_sign_design_job/): Uses the source. It cannot start another design. Holds 25 credits of the store. Delivery charges them; a failed design releases them. Sends the source image to the external AI image providers that the AI sign designer uses.
- [`create_quote_ai_design`](https://www.signcustomiser.com/help/mcp/tools/create_quote_ai_design/): Holds 25 credits of the store. Delivery charges them; a refused or failed design releases them. Sends the quote file to the external AI image providers that the AI sign designer uses. Copies the quote file to private storage. The quote does not change.

### Spend AI credits

- [`create_ai_sign_design_job`](https://www.signcustomiser.com/help/mcp/tools/create_ai_sign_design_job/): Holds 25 credits of the store. Delivery charges them; a failed design releases them.
- [`create_quote_ai_design`](https://www.signcustomiser.com/help/mcp/tools/create_quote_ai_design/): Holds 25 credits of the store. Delivery charges them; a refused or failed design releases them.

### Delete

- [`attach_store_logo`](https://www.signcustomiser.com/help/mcp/tools/attach_store_logo/): Sets the logo and deletes the file it replaces, unless something else still uses it.
- [`delete_store_logo`](https://www.signcustomiser.com/help/mcp/tools/delete_store_logo/): Clears the logo and deletes its file permanently, unless something else still uses it.
- [`delete_customiser`](https://www.signcustomiser.com/help/mcp/tools/delete_customiser/): Deletes one customiser and withdraws it from the storefront immediately.
- [`delete_customiser_option`](https://www.signcustomiser.com/help/mcp/tools/delete_customiser_option/): Deletes one option record permanently and releases any stored file it owned.
- [`delete_customiser_asset`](https://www.signcustomiser.com/help/mcp/tools/delete_customiser_asset/): Clears the slot on the record and deletes the stored file permanently.
- [`replace_customiser_label_images`](https://www.signcustomiser.com/help/mcp/tools/replace_customiser_label_images/): Replaces the whole list. Rows left out are removed, and their images are deleted.
- [`delete_customiser_language`](https://www.signcustomiser.com/help/mcp/tools/delete_customiser_language/): Deletes the language and every translation row it holds permanently.
- [`delete_customiser_font_tier`](https://www.signcustomiser.com/help/mcp/tools/delete_customiser_font_tier/): Deletes one font tier and its rows permanently.
- [`delete_customiser_length_pricing`](https://www.signcustomiser.com/help/mcp/tools/delete_customiser_length_pricing/): Deletes one length pricing and its rows permanently.
- [`delete_share`](https://www.signcustomiser.com/help/mcp/tools/delete_share/): Deletes the share link permanently. Anyone who has the link can no longer open the design.
- [`delete_webhook_subscription`](https://www.signcustomiser.com/help/mcp/tools/delete_webhook_subscription/): Destroys the signing secret. A recreated subscription gets a new one.
- [`delete_quote_ai_design`](https://www.signcustomiser.com/help/mcp/tools/delete_quote_ai_design/): Deletes the design and its private copy of the quote file permanently.

### Change who can reach Store data

- [`delete_share`](https://www.signcustomiser.com/help/mcp/tools/delete_share/): Deletes the share link permanently. Anyone who has the link can no longer open the design. Changes no product, order or quote.
- [`create_webhook_subscription`](https://www.signcustomiser.com/help/mcp/tools/create_webhook_subscription/): Creates one subscription, so future events of that topic are delivered to the URL as outbound HTTPS requests. Issues a signing secret that is returned once and cannot be read back.
- [`update_webhook_subscription`](https://www.signcustomiser.com/help/mcp/tools/update_webhook_subscription/): Changes where future events of that topic are delivered, as outbound HTTPS requests to the new URL. Leaves the signing secret as it was.
- [`delete_webhook_subscription`](https://www.signcustomiser.com/help/mcp/tools/delete_webhook_subscription/): Stops delivery of that topic to that endpoint from this point on. Destroys the signing secret. A recreated subscription gets a new one.

### Publish to the live storefront or overwrite other Store data

- [`update_store`](https://www.signcustomiser.com/help/mcp/tools/update_store/): Changes the named section of the connected Store. A new name, contact email or primary colour shows in emails sent after the change.
- [`create_customiser`](https://www.signcustomiser.com/help/mcp/tools/create_customiser/): Creates one customiser in the Store, populated with the prototype demo configuration. May publish it to the storefront immediately, if the store activation quota has room.
- [`duplicate_customiser`](https://www.signcustomiser.com/help/mcp/tools/duplicate_customiser/): Creates one customiser, a copy of the source, which can be live on the storefront.
- [`update_customiser`](https://www.signcustomiser.com/help/mcp/tools/update_customiser/): Changes the named section of one customiser.
- [`set_customiser_status`](https://www.signcustomiser.com/help/mcp/tools/set_customiser_status/): Changes whether one customiser is live on the storefront, or brings a deleted one back.
- [`update_customiser_text_template`](https://www.signcustomiser.com/help/mcp/tools/update_customiser_text_template/): Changes the customer customiser at once, and clears its cached configuration. Writes line labels, default wording and area descriptions in the authoring language.
- [`create_customiser_option`](https://www.signcustomiser.com/help/mcp/tools/create_customiser_option/): Creates one record in one option family of one customiser, visible to shoppers if the customiser is live.
- [`update_customiser_option`](https://www.signcustomiser.com/help/mcp/tools/update_customiser_option/): Changes one option record of one customiser, visible to shoppers if the customiser is live.
- [`reorder_customiser_options`](https://www.signcustomiser.com/help/mcp/tools/reorder_customiser_options/): Changes the storefront presentation order of one option family.
- [`update_customiser_option_section`](https://www.signcustomiser.com/help/mcp/tools/update_customiser_option_section/): Changes the section of one option family of one customiser, creating the stored section on its first write. Writes title, description and optional_label as customiser text in the authoring language, replacing an unpublished Languages draft of the same text.
- [`attach_customiser_asset`](https://www.signcustomiser.com/help/mcp/tools/attach_customiser_asset/): Moves the staged object into the store permanent files area and writes its URL into the slot. Overwrites and releases whatever file the slot already held. Consumes the upload: each upload is single use.
- [`update_customiser_language_translations`](https://www.signcustomiser.com/help/mcp/tools/update_customiser_language_translations/): Replaces the draft value of each named key, or clears it when draft_value is null. Published copy does not change.
- [`publish_customiser_language`](https://www.signcustomiser.com/help/mcp/tools/publish_customiser_language/): Replaces the published copy of the language with its draft copy, which changes what shoppers see. For the authoring language, writes each changed option, selection, setting, letter-part and form text to the customiser.
- [`set_default_customiser_language`](https://www.signcustomiser.com/help/mcp/tools/set_default_customiser_language/): Makes this language the default and removes the default flag from the previous default. Changes the copy shoppers see when their locale has no published language.
- [`set_authoring_customiser_language`](https://www.signcustomiser.com/help/mcp/tools/set_authoring_customiser_language/): Makes this language the authoring language and removes the flag from the previous one. Replaces the draft values of the owned text with the published values, and clears optional owned text the language has no value for.
- [`cancel_customiser_language_translation`](https://www.signcustomiser.com/help/mcp/tools/cancel_customiser_language_translation/): Marks the running AI translation cancelled and stops its remaining work. It cannot be resumed. Returns a language in the translating status to draft. Draft values already written are kept.
- [`update_customiser_pricing`](https://www.signcustomiser.com/help/mcp/tools/update_customiser_pricing/): Changes what one customiser charges for every future design.
- [`create_customiser_font_tier`](https://www.signcustomiser.com/help/mcp/tools/create_customiser_font_tier/): Creates one font tier on one customiser.
- [`update_customiser_font_tier`](https://www.signcustomiser.com/help/mcp/tools/update_customiser_font_tier/): Changes what every font priced by this tier costs on the storefront.
- [`create_customiser_length_pricing`](https://www.signcustomiser.com/help/mcp/tools/create_customiser_length_pricing/): Creates one length pricing on one customiser. On a frame_fit customiser where no other price list has rows, typed text is priced by it.
- [`update_customiser_length_pricing`](https://www.signcustomiser.com/help/mcp/tools/update_customiser_length_pricing/): Changes what every sign priced by this list costs on the storefront.
- [`retry_product_production_files`](https://www.signcustomiser.com/help/mcp/tools/retry_product_production_files/): Sets the failed or stalled files of the package back to pending and queues them to be made again. A package that cannot be retried now is not changed.
- [`set_ai_design_feedback`](https://www.signcustomiser.com/help/mcp/tools/set_ai_design_feedback/): Replaces the earlier rating of the store on the design. Uses no credit.

## Contents

- `plugin.json` — the plugin manifest ([Agent Plugins](https://agent-plugins.org) 1.0.0)
- `mcp.json` — the hosted MCP server
- `skills/sign-customiser/SKILL.md` — how an agent should use the tools
- `assets/` — the Sign Customiser icon and logo

## Authentication

The server uses OAuth 2.1 with dynamic client registration. No credentials belong in these files.

1. Install the plugin and choose **Sign in** on the Sign Customiser server.
2. If you are already signed in to Sign Customiser at `web.signcustomiser.com` in the same browser, you go straight to the consent screen.
3. Otherwise you are asked for a connection code. In the Sign Customiser admin (Universal, or the Sign Customiser app in Shopify admin), open **MCP Server**, generate a code and enter it.
4. Approve the scopes the agent may use for your Store.

You can revoke a connection at any time from **MCP Server** in the Sign Customiser admin.

## Safety

Reads and writes are separate tools. Deletions, order and product creation, order exports, order email resends and language publication need the approval of the person using the AI client, never of the agent: the client asks before the write runs, and a client that supports MCP elicitation is asked again by the server. These writes take an idempotency key. The three AI sign designer tools that spend a credit or delete a design also take `confirm: true`. Most writes support a validation-only dry run.

No tool returns a link to an AI-generated file. An AI sign design job, an AI design or a product with an AI design returns `admin_url`, its page in the Sign Customiser admin, where the merchant views and downloads the files.

## Licence and terms

Use of the Sign Customiser service is governed by the [Terms of Service](https://www.signcustomiser.com/terms-of-service/) and [Privacy Policy](https://www.signcustomiser.com/privacy-policy/). © Sky Foundry Pty Ltd.
