---
name: mailslurp-inbox-placement
description: Prepare a MailSlurp inbox placement test for a transactional email and summarize observed inbox, spam, and unresolved results by provider.
---

# Check inbox placement in Copilot

Use this workflow for a specific message such as a signup, password reset, or order confirmation email. Confirm the MailSlurp workspace, the sender or ESP, the intended message, and whether the user wants a seed list or a completed test review. Use the advertised `get_connection_diagnostics` tool to check placement permissions after the user signs in.

1. To prepare a seed list, persist an idempotency key and call `prepare_inbox_placement_test`. Export the addresses using `export_inbox_placement_seeds` and report the run ID and addresses. The user sends the intended message from the chosen sender or authorizes that separately. Stop after the seed export if only preparation was requested.
2. If the user wants execution, confirm they have already sent the copy and authorize the usage for one test before calling `confirm_inbox_placement_sent`. Observe the run with `get_inbox_placement_results` and use `get_inbox_placement_analysis` if available and useful. Some older runs consume usage on result retrieval, so verify the operation and the user's authorization before any chargeable read.
3. Report observed folders by provider, including inbox, spam, or other folders. Keep pending, partial, or failed targets visible. Include the run ID and sender or message identity relevant to the result. Confirmation only records the user's send, and a missing result is not proof of an outage.
4. If preparation or confirmation had an uncertain result, check `get_placement_operation` or `reconcile_placement_operation` before retrying. Keep the original idempotency key when retrying the same operation.

Use the exact schemas advertised by the server and the least privilege available in the selected workspace. Keep secrets in the client's OAuth flow. Feature access and usage depend on the MailSlurp workspace. [Copilot setup](https://www.mailslurp.com/docs/mcp/#connect-copilot) · [Placement documentation](https://www.mailslurp.com/docs/inbox-placement/).
