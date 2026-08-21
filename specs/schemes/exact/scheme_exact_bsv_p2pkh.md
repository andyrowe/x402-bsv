# Scheme: `exact` on BSV - plain-P2PKH addressing mode

> **STATUS: DRAFT companion, not submitted.** This is the x402-side binding of a mode whose
> **normative specification is [BRC-166](https://github.com/andyrowe/BRCs/blob/brc-166/payments/0166.md)**
> (submission pending into `bsv-blockchain/BRCs`). Where this document and BRC-166 differ,
> BRC-166 governs. It is a companion to
> [x402-foundation/x402#2890](https://github.com/x402-foundation/x402/pull/2890)
> (@sirdeggen's BRC-29/42 mode), not a competitor.

## Summary

A **plain-P2PKH addressing mode** for the `exact` scheme on BSV. The client constructs and
signs a complete transaction paying the required amount to a unique P2PKH destination named
directly in `payTo`, sends it in the `PAYMENT-SIGNATURE` payload, and the facilitator
verifies the outputs and submits the transaction. The shape follows
[`exact` on Cardano](https://github.com/x402-foundation/x402/blob/main/specs/schemes/exact/scheme_exact_cardano.md),
where the facilitator likewise submits a client-signed transaction rather than executing an
authorization.

Because the destination is a plain script rather than an ECDH-derived key, **any third
party can verify settlement** from public chain data alone, and a payer needs no BSV
wallet-ecosystem stack (no BRC-100 wallet, BRC-29/42 derivation, identity key, or BEEF) -
only a key holding BSV and the ability to sign a raw transaction. The cost, relative to
#2890, is that the payer cannot cryptographically verify the address is uniquely theirs;
see BRC-166 Section 9.

## Normative specification

The full wire protocol - challenge, payload, verification, settlement, error model, and
security considerations - is **BRC-166**. This document does not restate it; it only records
the x402-scheme-format mapping so an x402 reader can find the mode.

- BRC-166 (canonical): <https://github.com/andyrowe/BRCs/blob/brc-166/payments/0166.md>
- Live reference implementation: <https://bsv.cx/pay> (catalogue: <https://bsv.cx/.well-known/x402>)

## x402 mapping

| x402 field | Value |
|---|---|
| `scheme` | `"exact"` |
| `network` | `"bsv:mainnet"` / `"bsv:testnet"` (CAIP-2, per ChainAgnostic/namespaces#190) |
| `amount` | satoshis, decimal string |
| `asset` | `"BSV"` |
| `payTo` | a unique P2PKH address, fresh per invoice |
| `extra.payloadFormat.kind` | `"p2pkh-rawtx"` - the discriminator that distinguishes this mode from #2890's `brc29-beef` |
| `extra.lockingScriptHex` | the exact P2PKH locking script the origin will match |
| payload | `{ lockingScriptHex, rawtx }` - a fully signed BSV transaction |

## Addressing-mode selection

BSV carries two `exact` addressing modes (this one and #2890's). They are disambiguated by
an explicit `extra.payloadFormat.kind`: a payer MUST select this mode only on recognizing
`kind == "p2pkh-rawtx"`, and otherwise decline rather than guess. The proposed convention -
that **both** modes self-identify with an explicit `kind` so neither is a silent default -
is discussed in BRC-166 Section 5.1.

## Error model, verification, security

All normative: see BRC-166 Sections 5.6 (verification/settlement), 7 (error codes, aligned
to the x402 v2 model), 8 (security), and 9 (limitations).

## License

Apache License 2.0 (see repository `LICENSE`).
