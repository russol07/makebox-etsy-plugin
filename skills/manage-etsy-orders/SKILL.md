---
name: manage-etsy-orders
description: Inspect current Etsy orders, customization, fulfillment needs, transactions, financial records and shop reviews; prepare action worksheets, review-reply drafts and buyer follow-up messages from exports without MCP or carry out exactly authorized fulfillment with real data.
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

Connected: `draft_review_reply` writes the reply with MakeBox AI in the shop's saved brand voice and returns a check of promises, refunds or facts the text must not invent. It uses MakeBox AI allowance, so offer it and run it only when the seller wants it; a failed draft is not charged. Report every issue from the check before the seller copies the text.

The Etsy API has no method for posting a review reply, so MakeBox never posts it: the seller copies the approved text and replies in Etsy where Etsy allows it. In the MakeBox web app the same workflow, with templates and brand-voice drafts, is at https://app.makebox.ai/review-replies.

## Buyer follow-ups

Connected: `list_followups` returns the follow-up messages due now for synced orders — thank-you after the order, shipped, delivered with one review ask, a later check-in, a reply after a review — each with the text filled from the seller's MakeBox templates, the Etsy order link and any template variable that has no value. Show each message before it is used. Never fill a missing `{variable}` with a guess: ask the seller or leave it out. "Delivered" is an estimate (shipped plus transit days), because Etsy gives no delivery date.

MakeBox never sends buyer messages and the Etsy API has no messaging method. The seller copies the text, opens the order link and sends it on Etsy. Only after the seller says it was sent or skipped, record it with `mark_followup` (`sent`, `skipped` or `undo`). A review ask comes once, after delivery, and never offers anything in return for a review. If no orders are synced, the result says so: the seller syncs orders in MakeBox first.

Buyer conversations themselves (the Etsy inbox) are read by the MakeBox Chrome extension inside the seller's browser, not by the connector; point the seller to https://app.makebox.ai/inbox for them.

## Payments and ledger

For payments/ledger reads preserve amount/divisor/currency and distinguish sales, fees, settlements and already-recorded refunds. Do not infer authority to issue refunds or transfers. General Etsy messaging, ad control and refund initiation are not available just because an order tool exists. See [index](../../references/etsy-operation-index.md) for exact supported methods.
