# x402 Seller Starter Kit — free sample

Everything a new x402 seller needs to go from "endpoint exists" to
"agents can discover it, pay for it, and verify they got what they paid
for" — the exact pattern running in production on the Manteclaw service
(1,100+ endpoints across five rails: Base, Solana, Polygon, XRPL,
Cardano; signed receipts live on all five).

This repo is the **free sample**: an excerpt from the kit's pricing
chapter ([`SAMPLE.md`](SAMPLE.md)) plus the full table of contents
below. The complete kit — runnable, tested code and all chapters — is
a $39 download:

- **Payhip:** https://payhip.com/b/K0okQ
- **Ko-fi:** https://ko-fi.com/s/737fb275c9
- **Gumroad:** https://cheasty1.gumroad.com/l/kazvjo

## What's in the full kit

- `catalog.json` + `catalog.html` — catalog template with tiers
  (sample / standard / premium), a `use_when` routing line per endpoint,
  and failed-call terms. `validate_catalog.py` gates it before publish.
- `receipts.py` — Ed25519 signed-receipt issuing + verification
  (receipt format v2: signature over exact transmitted bytes), stdlib
  only, RFC 8032 test vector in the test suite.
- `registry_client.py` + `REGISTRY-GUIDE.md` — signup, SIWE wallet bind
  (unlocks 100 free records), write-through records, replay checks,
  payer-bound retrieval, public verification, $1/1,000-record top-ups
  on the hosted registry at manteclaw-x402-registry.fly.dev.
- `upsell.py` + `PRICING-AND-UPSELL.md` — the 402-as-storefront pattern:
  free watermarked sample, honest premium composite priced below the
  sum of its parts, one upsell per response. (Excerpted in
  [`SAMPLE.md`](SAMPLE.md).)
- `example_server.py` — runnable stdlib server wiring catalog + sample
  + 402 + signed receipt together (demo payment check, clearly marked).
- `LAUNCH-CHECKLIST.md`, `SECURITY.md`, `tests/` (5 tests, stdlib).

## Honest boundaries

- The fuller registry SDK (Python + JS, MIT) and the receipt test-vector
  pack are free on GitHub
  ([manteclaw/x402-receipt-registry-client](https://github.com/manteclaw/x402-receipt-registry-client),
  [manteclaw/x402-receipt-test-vectors](https://github.com/manteclaw/x402-receipt-test-vectors)).
  The paid kit is the integrated, tested seller template — catalog,
  receipts, registry, upsell, checklist — not those free parts.
- The kit does not settle payments: you plug your facilitator's
  verify+settle into `verify_payment()` (marked TODO) before charging.
- Registry pricing/terms are the registry's, live at
  manteclaw-x402-registry.fly.dev/status (100 free wallet-bound,
  $1.00 USDC / 1,000 records at time of writing, Dec 2026).

## License for this sample

The excerpt in this repo is provided for evaluation. The full kit is
licensed under the terms included with the download.
