# Payment statuses reference

The eight statuses reported by the gateway, in lifecycle order. Final ones do not change
after delivery; the deduplication and callback behaviour is covered in
[[Duplicate webhook delivery]] and [[Webhook signature verification]].

| Status | Meaning | Final |
| --- | --- | --- |
| `wait` | invoice created, waiting for an incoming payment | no |
| `process` | payment detected, confirming on-chain | no |
| `check` | finality checks in progress | no |
| `wrong_amount_waiting` | the incoming amount differs from the requested one; settles late or not at all | no |
| `paid` | settled | yes |
| `fail` | payment failed | yes |
| `cancel` | expired or cancelled without a full payment | yes |
| `system_fail` | gateway-side error | yes |

A machine-readable copy ships with the repository docs
(`docs/payment-statuses.json`) and on the
[mirror](https://turnazeynep081.github.io/heleket-invoice-archive-docs/payment-statuses.json).
