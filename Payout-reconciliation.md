# Payout reconciliation

`examples/reconcile-payouts.py` compares a payout history export against the merchant
ledger and classifies each divergence. On the recorded dataset (10 payouts, 9 deliveries)
it explains all five divergences and passes.

Divergence classes:

1. paid in the ledger, missing in the payout history;
2. amount differs between the ledger and the payout record;
3. payout recorded as `process` without a `txid` — the transfer left but was not
   acknowledged.

The standalone tool [`heleket-payout-reconciler`](https://github.com/turnazeynep081/heleket-payout-reconciler)
wraps the same comparison as a command-line utility. See also [[Replay fixtures]].
