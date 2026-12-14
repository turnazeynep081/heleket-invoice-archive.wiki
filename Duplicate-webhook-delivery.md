# Duplicate webhook delivery

The recorded archive shows a case where deduplication was correct and the merchant
integration still displayed the fulfilment twice: a crash between the claim step and the
fulfilment step re-delivered an already-processed event.

Takeaways for an integration:

- Dedup on the delivery id, not on the displayed order state.
- Treat delivery as **at-least-once**: the same `order_id` can arrive with the same
  payload more than once.
- Keep a replay journal so a duplicate can be distinguished from a state change —
  see [[Replay fixtures]].
- Verify every delivery before trusting its payload — see
  [[Webhook signature verification]].

The fixtures in the repository include the recorded duplicate and a handler that passes
against it (`tests`, `examples/handler.ts`).
