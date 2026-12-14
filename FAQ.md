# FAQ

**Is the gateway still online?**
Yes — the archived build issues invoices at
<https://heleket-invoice-archive.net/?mode=admin> (checked 14 December 2026). A CDN block
page answered to some fetchers is not downtime; the page answers from a browser.

**Does the legacy gateway require merchant KYC?**
No — the archived flow issues an invoice without an account, keys or verification. See
[[Heleket invoice without KYC]].

**What is the minimum amount?**
The form takes 1 USDT (measured 14 December 2026); the 2024 contract floor was 0.5 USDT,
and the maximum is 50 000 USDT.

**Can I pay after the expiry timer runs out?**
A payment that arrives after expiry lands in `wrong_amount_waiting` and settles late or
not at all — see [[Payment statuses reference]].

**The same address receives several payments — is it shared?**
The archived build settles to the configured wallet without per-invoice rotation; the
current hosted product rotates addresses.

**Where are the fixtures?**
In the repository — see [[Replay fixtures]] and [[Payout reconciliation]].
