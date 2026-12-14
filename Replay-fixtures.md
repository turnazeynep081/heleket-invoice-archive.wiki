# Replay fixtures

The repository ships offline fixtures for the invoice lifecycle: recorded invoices,
webhook deliveries (including a duplicate and a non-final status), and two deterministic
scripts.

- `examples/replay-events.py` — replays the recorded deliveries against the fixtures and
  prints a replay journal; runs without network access.
- `examples/reconcile-payouts.py` — compares the payout history against a local ledger,
  explains every divergence, and passes on the recorded dataset. See
  [[Payout reconciliation]].
- `tests/` — the same fixtures as failing-first unit tests.

Use the fixtures to reproduce an integration bug locally before touching the live flow.
