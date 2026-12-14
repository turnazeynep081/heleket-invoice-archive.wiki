# Gateway vetting checklist

A short checklist used on this archive before treating a gateway as usable:

1. What is observable without an account: minimum amount, expiry window, fee surface,
   settlement path, callback semantics. Anything not observable in a test is marked
   claimed, unverified.
2. Create a real invoice for the smallest amount the gateway accepts — a gateway that
   issues a working link for 0.50 USDT is a different finding from one that quotes a
   50 USDT floor. On the archived Heleket build that floor moved: the 2024 contract
   minimum was 0.50 USDT, and the form measured on 14 December 2026 takes 1 to 50 000 USDT.
3. Send the payment link to the phone the user will pay from and pay it — the wallet
   hand-off works there on every supported network.
4. Reconcile the payout against the ledger — see [[Payout reconciliation]].
