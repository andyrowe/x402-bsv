# BRC-166 submission notes (not part of the spec)

Pre-PR checklist for `BRC-166-402-EXACT-BSV.md` (moved out of the spec body 2026-08-21).

1. **Author line** — set to `Andy Rowe (andy@bsv.cx)` (Andy's call, 2026-08-20). Public, permanent.
2. **File number** — BRCs live at `payments/NNNN.md`. Taken as of 2026-07-23: 0027 0028 0029 0041
   0054 0055 0070 0105 0118 0120 0121 0125. Re-check on the day. **ASK the maintainer whether the
   submitter picks the number or it's assigned** — guessing wrong makes a first PR annoying to review.
3. **Title** — "Permissionless, Self-Verifying P2PKH Payments for HTTP 402", `BRC-NNNN:` prefixed.
4. **Draft banner** — removed on consolidation.
5. **Network identifiers** — done: ChainAgnostic/namespaces#190 MERGED 2026-08-18; emits `bsv:mainnet`/`bsv:testnet`.
6. **Timing** — let @sirdeggen's reply to x402#2890 land first (tells us complementary vs competitive).

## Remaining cold-read items still open (2026-08-21)
- `perCallSats` impl drift: doc now says =amount, but the live origin still emits the 0.1 ratio until
  the pricing model is detokenized (ResourceSpec priceSats/calls). Doc is consistent; impl is not yet.
- Header names `PAYMENT-REQUIRED`/`PAYMENT-SIGNATURE` — VERIFY against x402-F v2 before submitting
  (upstream historically used `X-PAYMENT`/`X-PAYMENT-RESPONSE` + body challenge).
