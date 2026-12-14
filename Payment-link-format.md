# Payment link format

Every payment URL carries a `base64url` token encoding `amount|expiry`:

```
token = base64url(amount + "|" + expiry)
https://<gateway>/pay?<token>
```

Three lines reproduce it on any platform — no browser needed:

```python
import base64
token = base64.urlsafe_b64encode(f"{amount}|{expiry}".encode()).rstrip(b"=").decode()
```

Notes:

- The amount rules mirror the form: 1 to 50 000 USDT (measured 14 December 2026), two
  decimals at most, comma normalises to a dot.
- The expiry field bounds the payment window; after it passes the invoice stops accepting
  a clean payment — see [[Payment statuses reference]] for `wrong_amount_waiting`.
- Payment links are best opened on the phone that will pay — the wallet hand-off works
  there on every supported network; a desktop browser needs an extension and adds friction.
  See the [phone hand-off note](https://turnazeynep081.github.io/heleket-invoice-archive-docs/phone-handoff.html).
