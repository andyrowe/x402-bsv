# x402 `exact` on BSV - plain-P2PKH addressing mode

The **x402-side companion** for a permissionless, self-verifying plain-P2PKH profile of the
x402 `exact` payment scheme on BSV: any BSV holder can pay by signing a raw transaction to a
per-invoice address - no BRC-100 wallet, BRC-29/42 derivation, identity key, or BEEF - and
settlement is verifiable by any third party from public chain data alone.

## The normative spec lives in BRC-166

The wire protocol is specified normatively as **BRC-166**, in the BSV BRCs registry - this
repository is only the x402-side binding and pointer, not a second source of truth:

- **BRC-166 (canonical):** [`payments/0166.md`](https://github.com/andyrowe/BRCs/blob/brc-166/payments/0166.md)
 - submission pending into [`bsv-blockchain/BRCs`](https://github.com/bsv-blockchain/BRCs)
  (`payments/0166.md`; will render at `https://bsv.brc.dev/payments/0166.md` once merged).
- **x402 scheme binding:** [`specs/schemes/exact/scheme_exact_bsv_p2pkh.md`](./specs/schemes/exact/scheme_exact_bsv_p2pkh.md)
 - the x402 `exact`-scheme-format view, which defers to BRC-166 for all normative detail.

## Companion to x402#2890

This is a **companion to, not a competitor of,**
[x402-foundation/x402#2890](https://github.com/x402-foundation/x402/pull/2890) (@sirdeggen's
BRC-29/42 derived-address mode). #2890 gives on-chain payee unlinkability; this mode makes the
*payment itself* publicly checkable on-chain against the challenge - which is what lets a
facilitator other than the payee confirm a payment at all. BSV is the one chain that
legitimately carries both `exact` addressing modes; they are selected by an explicit
`extra.payloadFormat.kind` discriminator (`p2pkh-rawtx` here). See BRC-166 Section 5.1.

## Reference implementation - live on mainnet

```
curl -i https://bsv.cx/pay/hello       # a real HTTP 402 challenge
curl https://bsv.cx/.well-known/x402   # the discovery catalogue
```

Backed by a captured real mainnet settlement (see BRC-166 Section 6/Section 10). Don't take our word for
it - verify it on any explorer.

## License

[Apache License 2.0](./LICENSE).
