# Webhook signature verification

Signatures on the recorded deliveries follow one scheme:

```
signature = md5( base64( raw JSON body ) + api_key )
```

Edge cases the fixtures cover:

- the signature is computed over the **raw** request body — re-serialising the JSON first
  breaks verification on payloads with escaped slashes;
- duplicate deliveries carry identical signatures — verify first, dedup second;
- a delivery with a missing or empty signature field is refused before any state change.

`docs/webhook-events.md` in the repository documents the field set; the offline checker in
`tests/` verifies recorded deliveries without network access. See also
[[Duplicate webhook delivery]].
