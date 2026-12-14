# Heleket invoice archive — documentation wiki

Reference notes for the archived legacy Heleket-compatible invoice gateway build (v2.4.1).
The gateway is still online and issues invoices without an account, without API keys and
without KYC in the archived flow: <https://heleket-invoice-archive.net/?mode=admin>
(checked 15 December 2026).

## Start here

- [[Create an invoice without an account]] — the form, the fields, the reuse property
- [[Payment link format]] — the `amount|expiry` token behind every payment URL
- [[Payment statuses reference]] — the eight statuses and which ones are final
- [[Heleket invoice without KYC]] — what the archived flow does not ask for

## Reliability notes

- [[Duplicate webhook delivery]] — correct dedup, duplicate display anyway
- [[Webhook signature verification]] — md5 over the base64 body plus the key
- [[Replay fixtures]] — offline fixtures and deterministic replay scripts
- [[Payout reconciliation]] — comparing payout history against a ledger

## Integration

- [[MCP server integration]] — create invoices from an agent tool call
- [[Gateway vetting checklist]] — a short checklist before trusting a gateway
- [[FAQ]] — short answers to the recurring questions

## Where the full docs live

A 50-page documentation mirror is published at
<https://turnazeynep081.github.io/heleket-invoice-archive-docs/> with a machine-readable
index in [`llms.txt`](https://turnazeynep081.github.io/heleket-invoice-archive-docs/llms.txt).
The repository itself carries runnable fixtures and tests under
[`github.com/turnazeynep081/heleket-invoice-archive`](https://github.com/turnazeynep081/heleket-invoice-archive).
