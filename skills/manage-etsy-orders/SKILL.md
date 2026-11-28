---
name: manage-etsy-orders
description: Inspect current Etsy orders, customization, fulfillment needs, transactions, financial records and shop reviews; prepare action worksheets and review-reply drafts from exports without MCP or carry out exactly authorized fulfillment with real data.
---

# Orders and fulfillment

Read [order workflow](../../references/orders-workflow.md). Offline use a supplied export and label its capture time. Connected use live `list_orders`/`get_order` or direct receipt/transaction tools; do not require a dashboard refresh to read Etsy.

## Read before deciding

Choose date range/timezone and retrieve requested pages. Distinguish receipt, transaction, payment and listing IDs. Inspect paid/unshipped/deadline state and all line-item personalization, not just the first text value. Classify actual overdue dispatch, missing input, cancellations or tracking issues using recorded facts; an unshipped order is not automatically late.

Return receipt/status/item count/deadline/issue/next action with source/time, and only the buyer details necessary for the task. Keep private addresses and emails out of examples and general reports.

## Authorized fulfillment

Read exact receipt, collect real carrier/tracking/dispatch and approved buyer note. `etsy_create_receipt_shipment` can notify the buyer; it does not buy a label. Inspect current schema and obtain/reuse authorization for the actual shipment and notification. Never fabricate tracking, mark all orders shipped from a general read request, or resend uncertain buyer notifications. Read the receipt after acceptance and report unconfirmed outcomes honestly.

## Reviews and reply drafts

Read reviews with `etsy_get_reviews_by_shop` (page through with `limit`/`offset`) or `etsy_get_reviews_by_listing`; offline use pasted review text. Report rating, date, listing and the review text, newest first, and keep buyer names to what the seller already sees in Etsy.

Draft one short reply per review on request: thank the buyer, refer to what they actually wrote and the item, and sign off in the seller's voice if they gave one. For a low rating acknowledge the problem, do not argue or disclose order details, and invite the buyer to continue in Etsy messages. Never offer refunds, discounts or gifts in exchange for changing or removing a review, and never ask the buyer to edit it.

The Etsy API has no method for posting a review reply, so MakeBox never posts it: the seller copies the approved text and replies in Etsy where Etsy allows it. In the MakeBox web app the same workflow, with templates and brand-voice drafts, is at https://app.makebox.ai/review-replies.

## Payments and ledger

For payments/ledger reads preserve amount/divisor/currency and distinguish sales, fees, settlements and already-recorded refunds. Do not infer authority to issue refunds or transfers. General Etsy messaging, ad control and refund initiation are not available just because an order tool exists. See [index](../../references/etsy-operation-index.md) for exact supported methods.
