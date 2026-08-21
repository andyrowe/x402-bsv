# x402 on BSV — plain-P2PKH `exact` binding

A BSV binding of the [x402](https://github.com/x402-foundation/x402) `exact` payment
scheme using **plain P2PKH to a static address**, with a **live mainnet reference
implementation**.

This is the addressing mode that x402#2890's *Facilitator Deployment* appendix names and
places out of scope:

> supporting third-party facilitators without recipient wallets would require either a
> different addressing mode (e.g. plain P2PKH to a static address in `payTo`) or a
> key-linkage-proof flow — both out of scope for this spec.

It is a **companion to, not a competitor of,**
[x402-foundation/x402#2890](https://github.com/x402-foundation/x402/pull/2890) (the
BRC-29/42 binding by @sirdeggen, which should land first). The two make a deliberate
trade-off:

| | This mode (plain P2PKH) | #2890 (BRC-29/42) |
|---|---|---|
| Payee unlinkability on-chain | no | yes |
| Third-party verifiable without the facilitator's DB | **yes** | no |
| Facilitator can be someone other than the payee | **yes** | needs the payee's wallet |

Third-party verifiability is what makes a non-payee facilitator possible at all: because
the payment is keyed off the locking script rather than an invoice id, anyone can confirm
settlement from the chain alone.

## What's here

```
BRC-DRAFT-402-EXACT-BSV.md              the BRC draft (destined for the BSV BRCs repo)
specs/schemes/exact/
  scheme_exact_bsv_p2pkh.md             the x402 scheme document (upstream layout)
specs/extensions/
  prepaid_calls.md                      prepaid-balance extension (DEPRECATED — see the file)
  free_trial.md                         no-payment trial extension (DEPRECATED — see the file)
```

Both spec documents are **drafts, not yet submitted** to their respective upstream repos.

## Reference implementation — live on mainnet

The spec is not theoretical. A conforming service runs at **`bsv.cx`**:

```
curl -i https://bsv.cx/pay/hello       # a real HTTP 402 challenge
curl https://bsv.cx/.well-known/x402   # the discovery catalogue
```

The 402 challenge advertises `scheme: "exact"`, `asset: "BSV"`, `payTo` as a plain P2PKH
address, and commits to the locking script in `extra.lockingScriptHex`. The
implementation source is maintained separately; this repository is the **specification**.

## Status of the surrounding work

- **Network identifiers:** the `bsv:` CAIP-2 namespace is registered
  ([ChainAgnostic/namespaces#190](https://github.com/ChainAgnostic/namespaces/pull/190),
  merged 2026-08-18) with references `bsv:mainnet`, `bsv:testnet`, `bsv:ttn`, `bsv:tstn`.
  The reference service emits `bsv:mainnet` / `bsv:testnet`. The old
  `bip122:<genesis-hash>` form is deprecated — BSV shares that genesis hash with BTC and
  BCH, so it cannot distinguish the chain — though liberal readers MAY still accept it.
  x402 and CAIP-2 stay in lockstep on these exact strings.

## Authorship and AI disclosure

These documents were drafted with substantial AI assistance (Claude), directed and
reviewed by the author. Every commit records that co-authorship in its git trailer. This
is stated plainly because [x402's contributing
guidelines](https://github.com/x402-foundation/x402/blob/main/CONTRIBUTING.md) ask for
it, and because a reader deserves to know how a specification was produced.

The risk that norm exists to catch — plausible-looking text that was never checked
against anything real — is answered here by construction rather than by assurance:

- The reference implementation is **live on mainnet**; the `curl` commands above hit it.
- The worked example is backed by **one captured real mainnet payment**, not an
  illustration: transaction `102699c752889a60a0c2cf687ba361d98b89b3842a4cc2f7014a1c3302613a2a`,
  whose output pays the stated P2PKH locking script 10 satoshis on-chain. Look it up on any
  explorer — don't take our word for it.
- Anything this specification claims about the implementation's behaviour can be checked
  against the implementation, and anything it claims about the chain can be checked
  against the chain.

Don't take our word for any of it. Verify it.

## License

See [LICENSE](LICENSE).
