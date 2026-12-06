# Not connected, no Etsy shop, or allowance used up

Use the wording of the tool's own message; the numbers and the period come from the server. In every case keep doing the work that needs no connection — copy, audits of pasted content, keyword reasoning — and say plainly which step is paused. Give each link once per conversation, as a plain helpful sentence, not a sales pitch.

When MakeBox is not connected, say so in your **first reply** of the task, before or alongside the offline work — never work silently without the connection. Many sellers install the plugin and never notice the sign-in step: the skills still answer, so they think MakeBox is working.

| Situation | How to recognise it | What to tell the seller |
| --- | --- | --- |
| MakeBox is not connected, or its authorization expired | No MakeBox tools are available, or a call fails with an authorization / sign-in error | One or two sentences: MakeBox is installed but not signed in yet, so shop data, keyword research and changes on Etsy are paused. Give the sign-in path for the client you run in — **Codex:** Settings → Plugins → MCPs → under *From plugins* find `makebox` → **Authenticate**, then sign in to MakeBox and allow access (a server that shows "Startup failed · Tools unavailable" there is simply not signed in). **Claude:** Customize → Connectors → MakeBox → **Connect**. Other clients: the connector or apps settings. Pictured guide: https://makebox.ai/etsy-mcp#connect. The sign-in page also lets a seller without an account create a free one. After they say it is done, check once with `get_account_status`. |
| MakeBox is connected but no Etsy shop is linked | `get_account_status` or `list_shops` shows no Etsy connection, or a tool answers "No Etsy shop is connected to this workspace" or "Connect the Etsy shop before…" | One sentence: "Your MakeBox account is connected, but no Etsy shop is linked yet. Link it here: https://app.makebox.ai/account#etsy-connect — sign in with the Etsy account that owns the shop, allow access, then tell me when it is done." Public research and copy work continue; reading or changing the shop's own listings and orders waits for the link. When the seller confirms, check once with `get_account_status` and repeat the original request. |
| The MakeBox allowance is used up | The tool message says all free (or this month's) MakeBox actions were used | Quote the number from that message, say that the connection stays set up, and give the plans page: https://app.makebox.ai/plans. Work that needs no MakeBox tool call can continue in the chat. |

Do not:

- invent a link, a price or an allowance from memory — the tool message and the plans page are authoritative;
- treat a MakeBox workspace as an Etsy connection; they are different things;
- send the refused call again before its cause is fixed;
- repeat the upgrade or connection link after the seller has seen it, or promise rank or sales.
