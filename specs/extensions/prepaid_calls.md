# Extension: `prepaid-calls`

> ## ⚠️ DEPRECATED
>
> **This extension is deprecated and SHOULD NOT be implemented.** It is retained here for
> historical reference and to explain why.
>
> The extension issues a **reusable bearer credential** (an "access token") that a client
> presents on later requests instead of paying again. As its own [Security
> considerations](#security-considerations) already state, *anyone holding the credential
> can spend the remaining balance* — and on the `exact` BSV scheme that weakness is worse
> than "keep it over TLS" admits: a settled invoice's credential is **re-fetchable from
> public chain data** (the invoice's locking script becomes public the moment the
> settlement transaction is broadcast), so any observer can drain a payer's remaining
> calls. The credential is not bound to the payer.
>
> The replacement is the base scheme's **tokenless, pay-per-call** model: one payment buys
> one call, no reusable credential is minted, and the receipt is the settlement txid. There
> is nothing to steal, and every call is independently settle-able (which also lets an
> origin produce the resource *before* broadcasting, so a failed request is never charged).
> This costs the amortisation `prepaid-calls` was created to provide; on the `exact` scheme
> the answer is to price the single call at the whole per-call price and, where a request's
> cost is known up front (e.g. batched work), size that one invoice accordingly — rather
> than hand out a standing balance a third party can spend.
>
> An origin that still needs one payment to cover many requests SHOULD instead bind a
> credential to a **payer-held secret** (a `recoveryNonce` whose `sha256` is sent with the
> initial payment, required to re-present the credential) — but that is a future extension,
> not this one. See BRC-DRAFT-402-EXACT-BSV §5.7.

## Summary

The `prepaid-calls` extension lets **one payment buy N requests**. The server advertises
how many requests a payment entitles the client to; on settlement it returns an opaque
credential and a remaining balance, which the client presents on subsequent requests
instead of paying again.

This exists because a per-request on-chain payment cannot be cheaper than a network fee.
Where the fee is a meaningful fraction of the price — micropayments, metered API calls,
per-token inference billing — amortising one settlement across N requests is the
difference between viable and not. On BSV with the `exact` scheme, it is what makes a
published price of **0.1 satoshi per call** possible at all.

It is specified as an extension rather than as scheme behaviour on purpose. Schemes
define *how funds move*; this defines *how much service a completed movement of funds
entitles you to*. Those are separate concerns, and mixing them makes a scheme stateful
that need not be.

This extension is **scheme-agnostic and chain-agnostic**. Nothing in it depends on the
payment being a UTXO transaction, and it is unaffected by which BSV addressing mode is
adopted — it composes equally with the BRC-29/BRC-42 mode of
[x402-foundation/x402#2890](https://github.com/x402-foundation/x402/pull/2890) and with a
plain P2PKH mode, because it describes what a *settled* payment entitles the payer to
rather than how the funds moved.

---

## `PaymentRequired`

Server advertises support:

```json
{
  "extensions": {
    "prepaid-calls": {
      "info": {
        "grantsCalls": 100,
        "credentialHeader": "X-Pay-Token",
        "balanceHeader": "X-Pay-Calls-Remaining"
      },
      "schema": {
        "$schema": "https://json-schema.org/draft/2020-12/schema",
        "type": "object",
        "properties": {
          "grantsCalls": { "type": "integer", "minimum": 1 },
          "credentialHeader": { "type": "string" },
          "balanceHeader": { "type": "string" },
          "expiresAt": { "type": "string", "format": "date-time" }
        },
        "required": ["grantsCalls"]
      }
    }
  }
}
```

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `grantsCalls` | `integer` | Required | Requests this payment entitles the client to. MUST be ≥ 1. |
| `credentialHeader` | `string` | Optional | Header carrying the credential. Default `X-Pay-Token`. Servers MUST also accept `Authorization: Bearer <credential>`, and MUST accept whatever header they advertise here. |
| `balanceHeader` | `string` | Optional | Header carrying the remaining balance. Default `X-Pay-Calls-Remaining`. |
| `expiresAt` | `string` | Optional | When the credential will expire, if the server can state it in advance. |

A server advertising `grantsCalls: 1` is behaviourally identical to not supporting the
extension, and MAY omit it entirely.

Clients MUST treat the per-request price as `amount / grantsCalls` when comparing offers.
A client that compares `amount` alone will systematically prefer the more expensive
server.

---

## `SettlementResponse`

On successful settlement the server MUST return the credential and the remaining balance:

```json
{
  "success": true,
  "transaction": "25007ef0c1a9…",
  "network": "bsv:mainnet",
  "extra": {
    "prepaid-calls": {
      "credential": "4f0c9d…",
      "callsRemaining": 99,
      "expiresAt": "2026-07-24T02:52:22.031Z"
    }
  }
}
```

The server SHOULD **also** emit the credential and balance as plain response headers
(`credentialHeader` / `balanceHeader`). A client that does not parse `PAYMENT-RESPONSE`
would otherwise re-pay on every request, which is a silent and expensive failure — the
requests still succeed, so nothing surfaces the fault except the bill.

---

## Subsequent requests

The client presents the credential either in `credentialHeader` or as a bearer token —
**servers MUST accept both**:

```
X-Pay-Token: 4f0c9d…
```
```
Authorization: Bearer 4f0c9d…
```

This is not decoration. An earlier draft of this document named `X-Pay-Token` as the
default `credentialHeader` while showing only the `Authorization` form here, and the
reference implementation advertised the former while reading only the latter. A client
that believed the advertisement received `402` while holding a credential it had already
paid for. Accepting both placements costs a server nothing; rejecting a valid credential
over where it was placed costs the caller their money.

The server MUST decrement the balance and MUST return the new balance in
`balanceHeader`.

### Requirements

- The credential MUST be bound to a single resource. A credential accepted at a more
  expensive endpoint than the one it was bought for is a pricing bypass.
- The credential MUST expire. Servers SHOULD state `expiresAt` at settlement time.
- On exhaustion the server MUST respond `402` with a fresh `PaymentRequired`, not `401`.
  The client's credential is valid; it is simply spent, and the correct client action is
  to pay again rather than to re-authenticate.
- On an invalid or expired credential the server MUST respond `401`.
- A server that debits a call **before** invoking its handler MUST credit it back on
  handler failure. Debit-first is necessary — otherwise a handler could serve without
  being charged — but it is only honest if failure refunds.
- A server MAY charge more than one call for a request that proves more expensive than
  one unit of work, and SHOULD report the amount charged. It SHOULD NOT refuse a request
  it has already performed for want of balance; under-collecting on the final request of
  a credential is preferable to doing the work and withholding the result.

### Client guidance

- Clients SHOULD cache the credential per resource and present it until it is refused.
- On a `402` while holding a credential, clients SHOULD discard it and retry once
  unpaid, to obtain a fresh `PaymentRequired`, before paying. An expired credential is
  indistinguishable from never having had one.
- Clients MUST NOT assume a credential is transferable between resources or servers.

---

## Security considerations

- **The credential is a bearer token.** Anyone holding it can spend the remaining
  balance. It MUST be transmitted only over TLS, and servers SHOULD keep `grantsCalls`
  and credential lifetime modest enough that the loss from theft is bounded by the price
  of a single payment.
- **The credential is not an identity.** It attests that a payment was made, nothing
  about who made it. Servers MUST NOT treat it as authentication.
- **Balance state is server-side.** This extension deliberately makes the server
  stateful; that is the cost of amortising a payment. Servers MUST expire and prune
  credential records, or the store grows without bound.

---

## Relationship to other extensions

- **`payment-identifier`** provides a client-supplied idempotency key for a *single*
  payment. It is complementary: `payment-identifier` deduplicates the settlement,
  `prepaid-calls` describes what the settlement bought.
- **`offer-and-receipt`** can sign the offer that advertises `grantsCalls`, giving the
  client cryptographic evidence of the terms it was quoted.

## Implementations

**None (deprecated).** The reference origin <https://bsv.cx/pay> formerly advertised
`grantsCalls` and issued credentials on settlement, but has moved to the tokenless
pay-per-call model described in the deprecation notice above: it mints no credential and
returns the settlement txid as the receipt. This document is retained only to record the
extension and why it was withdrawn.
