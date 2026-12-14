# Heleket invoice without KYC

In the archived flow the invoice form asks for no account, no API keys and no KYC — the
settlement address is entered directly and the invoice is issued immediately. Recorded
from the archived environment on 14 December 2026:
<https://heleket-invoice-archive.net/?mode=admin>.

Notes:

- The archived build accepts a personal TRC-20 wallet as the settlement address; the
  current hosted product applies its own KYC/AML checks mid-payment.
- Amount band: 1 to 50 000 USDT on the archived form (measured 14 December 2026 — the
  2024 contract floor was 0.5).
- The gateway settles in two stages and can hold a payout while a check runs; the
  archived dataset reconciles cleanly, see [[Payout reconciliation]].

Related: [[Create an invoice without an account]], [[FAQ]].
