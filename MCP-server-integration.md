# MCP server integration

An MCP server wraps the archived flow as three tool calls — installable from npm
(`mcp-heleket-invoice-archive`) and listed in the MCP Registry:

- `create_invoice(amount, network)` — returns a payment link; the amount follows the form
  band, 1 to 50 000 USDT (measured 14 December 2026);
- `get_payment_statuses` — the status reference, see [[Payment statuses reference]];
- `verify_webhook_signature` — offline signature check, see
  [[Webhook signature verification]].

The server talks to the archived flow the same way the page does — no merchant account.
Source: <https://github.com/turnazeynep081/heleket-invoice-mcp>.
