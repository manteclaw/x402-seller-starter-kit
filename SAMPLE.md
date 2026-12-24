# Sample excerpt — Pricing and the 402 upsell pattern

*Free excerpt from the x402 Seller Starter Kit ($39:
[Payhip](https://payhip.com/b/K0okQ) ·
[Ko-fi](https://ko-fi.com/s/737fb275c9) ·
[Gumroad](https://cheasty1.gumroad.com/l/kazvjo)).
This is the first part of one chapter; the full kit adds the copy-ready
terms language, the `upsell.py` implementation, and the rest of the
template (catalog, signed receipts, registry client, example server,
launch checklist, tests).*

## Tier ladder that works for agent buyers

- **Sample (free):** truncated/watermarked, rate-limited (e.g. 1 per
  wallet per day), no receipt. Proves output shape; never fake data.
- **Standard ($0.01-$0.05):** one record / one answer. Price at the
  micropayment floor agents already accept; volume comes from routing
  (`use_when` lines), not from squeezing the unit price.
- **Premium/composite ($0.15-$0.50):** the brief that replaces 3-5
  standard calls, priced BELOW their sum (see `composite_price`, 25%
  default discount). Agents compare arithmetic, not adjectives.

## The 402 body is the storefront

An unpaid call is not an error to hide; it is the one response every
prospective buyer reads. Include: exact price + asset + network,
what the paid call returns, the free sample path, the premium option
(what it replaces, what it adds), and the failed-call terms. One
upsell per response. No countdowns, no fake scarcity — agent buyers
(and their operators) punish dark patterns with delisting.

---

*Excerpt ends. The chapter continues in the full kit with the
copy-ready failed-call terms and how `upsell.py` builds the 402 body,
followed by chapters on the catalog template, Ed25519 signed receipts,
hosted-registry integration, security, and the launch checklist — all
wired together in a runnable example server with a 5-test suite.*

**Get the full kit ($39):**
[Payhip](https://payhip.com/b/K0okQ) ·
[Ko-fi](https://ko-fi.com/s/737fb275c9) ·
[Gumroad](https://cheasty1.gumroad.com/l/kazvjo)
