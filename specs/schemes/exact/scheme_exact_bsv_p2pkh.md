# Scheme: exact on BSV — plain P2PKH addressing mode

> **STATUS: DRAFT, NOT SUBMITTED. This is a companion to
> [x402-foundation/x402#2890](https://github.com/x402-foundation/x402/pull/2890), not a
> competitor to it.** That PR (by @sirdeggen) is the primary BSV binding of `exact` and
> should land first. This document specifies a second **addressing mode** that #2890
> explicitly places out of scope.

## Summary

This document specifies a **plain P2PKH addressing mode** for the `exact` payment scheme
on **BSV**, complementing the BRC-29/BRC-42 mode specified in
[#2890](https://github.com/x402-foundation/x402/pull/2890).

That specification identifies this mode and the reason it would be wanted, in its
*Facilitator Deployment* appendix:

> "supporting third-party facilitators without recipient wallets would require either a
> different addressing mode (e.g. plain P2PKH to a static address in `payTo`) or a
> key-linkage-proof flow — both out of scope for this spec."

This document is that addressing mode. The client constructs and signs a complete
transaction paying the required amount to a **unique P2PKH destination** named directly in
`payTo`, sends it in the `PAYMENT-SIGNATURE` payload, and the facilitator verifies the
outputs and **submits** the transaction. The shape follows
[`exact` on Cardano](https://github.com/x402-foundation/x402/blob/main/specs/schemes/exact/scheme_exact_cardano.md), where the facilitator likewise submits a
client-signed transaction rather than executing an authorization.

**What it buys, and what it costs.** Because the destination is a plain script rather than
an ECDH-derived key, **any third party can verify it** from `{paymentPayload,
paymentRequirements}` alone — which is what makes multi-tenant facilitators possible. The
price is the property #2890 gets and this mode does not: on-chain unlinkability between
payments and the payee. Neither mode dominates; they are opposite ends of one tradeoff.

Because the client needs only the ability to sign a transaction paying to a script, this
mode also imposes **no wallet standard, key-derivation scheme, or identity requirement**
on the payer.

## Protocol Flow

1. Client requests a protected resource with no payment.
2. Resource server responds `402` with `PaymentRequirements` naming a **unique**
   destination address, its locking script, and an amount in satoshis.
3. Client builds and signs a BSV transaction paying that script.
4. Client retransmits the identical request with the signed transaction in the
   `PAYMENT-SIGNATURE` header.
5. Facilitator verifies the outputs (locally — no network access required) and broadcasts.
6. Resource server returns `200` with the resource and a `PAYMENT-RESPONSE` header.

The resource server MAY act as its own facilitator; the reference implementation does.

## Network identifier

| Network | Identifier |
| ------- | ---------- |
| BSV mainnet | `bip122:000000000019d6689c085ae165831e93` |
| BSV testnet | `bip122:000000000933ea01ad0ee984209779ba` |

CAIP-2 identifies a Bitcoin-family chain by the first 32 hex characters of its genesis
block hash. **BSV shares its genesis block with BTC and BCH, so these identifiers do not
uniquely identify the chain.** A chain split is invisible to them.

Implementations MUST therefore also set `asset` and `extra.chain` (below). **Clients MUST
refuse to spend when `network` resolves to the Bitcoin family and the offer does not also
identify the chain**, rather than guessing: paying the correct amount on the wrong chain
is an unrecoverable total loss.

> **PENDING ALIGNMENT.** #2890 uses `bsv:mainnet` / `bsv:testnet` and rejects `bip122`
> outright — "BSV shares its genesis block with BTC, so `bip122` references are ambiguous
> across the BTC/BCH/BSV split and are not used here" — with the namespace being registered
> at [ChainAgnostic/namespaces#190](https://github.com/ChainAgnostic/namespaces/pull/190).
> **That reasoning is correct and this document defers to it.** The table above records
> what the reference implementation emits *today*; it will move to `bsv:mainnet` once the
> namespace registration lands, rather than chase a moving target. Until then
> `extra.chain: "bsv"` carries the disambiguation.

### The `asset` field

`asset` is the literal ticker string `"BSV"`, with `extra.unit: "satoshi"` making the
denomination of `amount` explicit.

The core spec defines `asset` as a token contract address or ISO 4217 code, and BSV is
neither — it has one native asset, no contract layer and no currency code. #2890 reached
the same conclusion independently and specifies the same literal `"BSV"`, so this is
settled by precedent rather than open for review.

## `PaymentRequirements`

```json
{
  "scheme": "exact",
  "network": "bip122:000000000019d6689c085ae165831e93",
  "amount": "10",
  "asset": "BSV",
  "payTo": "1Dy8XGHcuyjsfSs2QpyEiP1w4cVNQaXHYn",
  "maxTimeoutSeconds": 900,
  "extra": {
    "chain": "bsv",
    "unit": "satoshi",
    "lockingScriptHex": "76a9148e3f1506db9e226b5850554953829d536299312588ac",
    "expiresAt": "2026-07-23T18:18:18.456Z"
  }
}
```

`amount` is denominated in **satoshis** and is a decimal string, per the core spec.

| `extra` field | Type | Required | Description |
| ------------- | ---- | -------- | ----------- |
| `chain` | `string` | Required | MUST be `"bsv"`. Disambiguates the shared CAIP-2 identifier. |
| `unit` | `string` | Required | MUST be `"satoshi"`. Denomination of `amount`. |
| `lockingScriptHex` | `string` | Required | The exact locking script the facilitator will match, hex-encoded. |
| `expiresAt` | `string` | Required | RFC 3339 instant after which settlement MUST be refused. |
| `invoiceId` | `string` | Optional | Server-local handle. MUST NOT be required of the client. |

### Destination uniqueness, and why it replaces a nonce

`payTo` MUST be **unique to this payment requirement** and MUST NOT be reused.
`lockingScriptHex` is the script derived from it and is REQUIRED.

This is how the binding achieves replay protection, and it is the main structural
difference from the Cardano binding, which requires `payload.nonce` to be an unspent UTXO
reference included as an input. Both work. This approach places uniqueness in the
**output** rather than the input:

- A transaction paying this script settles **this** requirement and no other, so a payment
  cannot be replayed against a different requirement.
- Re-presenting it against its own requirement is idempotent (see *Settlement*), so it is
  a no-op rather than a second charge.
- The payer chooses its own inputs freely, so nothing constrains its coin selection.

A consequence worth stating plainly: because the requirement is identified by an output
script that any verifier can check **against the transaction itself**, verification needs
no server-side record. A third-party facilitator can verify a payment from
`{paymentPayload, paymentRequirements}` alone.

Servers MAY additionally issue `extra.invoiceId` for bookkeeping and MAY accept it as an
alternative key, but MUST NOT require it. Servers wanting a client-supplied idempotency
key SHOULD use the existing
[`payment-identifier`](https://github.com/x402-foundation/x402/blob/main/specs/extensions/payment_identifier.md) extension.

Deriving destinations deterministically from a master secret keeps funds recoverable
without a key table; see *Security considerations* for what that costs.

## `PAYMENT-SIGNATURE` Header Payload

The client retransmits the **identical** original request — same method, URL and body —
adding a base64-encoded `PAYMENT-SIGNATURE` header:

```json
{
  "x402Version": 2,
  "resource": { "url": "https://bsv.cx/pay/hello" },
  "accepted": {
    "scheme": "exact",
    "network": "bip122:000000000019d6689c085ae165831e93",
    "amount": "10",
    "asset": "BSV",
    "payTo": "1Dy8XGHcuyjsfSs2QpyEiP1w4cVNQaXHYn",
    "maxTimeoutSeconds": 900,
    "extra": {
      "chain": "bsv",
      "unit": "satoshi",
      "lockingScriptHex": "76a9148e3f1506db9e226b5850554953829d536299312588ac",
      "expiresAt": "2026-07-23T18:18:18.456Z"
    }
  },
  "payload": {
    "transaction": "01000000014ffa1ed5fd0a325c8b1b4c778facc700950ab8dde66e48ce472e691fff43d579010000006a47304402203a33f15fc0b1f9a7460d6c7bdc81f86f129bb0ad834a584e281c3b696002ffb4022067abcb81b35bbe226f687d7ed69076c8fdd81ab6bd8a44385b7cb9351af1c76c412102c0404435af3e66a4d6a83b8167a53c1bb983c8d873a3de56816a02f41e56fd79ffffffff020a000000000000001976a9148e3f1506db9e226b5850554953829d536299312588ac640d0000000000001976a914d7ef2d7e281672e8b5c423622ceada9f0632129088ac00000000",
    "lockingScriptHex": "76a9148e3f1506db9e226b5850554953829d536299312588ac"
  }
}
```

| `payload` field | Type | Required | Description |
| --------------- | ---- | -------- | ----------- |
| `transaction` | `string` | Required | The signed BSV transaction, **hex-encoded**. |
| `lockingScriptHex` | `string` | Required | The script paid; MUST equal `accepted.extra.lockingScriptHex`. |
| `invoiceId` | `string` | Optional | Echoed only if the server supplied one. |

**Hex, not base64.** The Cardano binding base64-encodes CBOR because that is Cardano's
convention; hex is the universal convention for Bitcoin transactions, and every BSV
library, explorer and node API consumes it. Encoding is per-chain, as elsewhere in this
scheme.

The client SHOULD NOT broadcast the transaction itself — the facilitator does, as part of
settlement.

Facilitators SHOULD accept `lockingScriptHex` from either `payload` or `accepted.extra`,
SHOULD compare it case-insensitively, and SHOULD accept `rawtx` as an alias for
`transaction`. Rejecting an otherwise-valid payment over field placement or hex case costs
the server a sale and costs the payer a network fee that bought nothing.

## Facilitator Verification Rules

A facilitator MUST enforce all of the following before accepting a payment as valid. Any
failure MUST result in rejection. **Rules 1–5 are pure functions of
`{paymentPayload, paymentRequirements}`** and require no network access and no server
state, which is what makes third-party verification possible.

1. **Scheme validation.** `accepted.scheme` MUST be `exact`.
2. **Network validation.** `accepted.network` MUST match the chain the facilitator serves,
   and `accepted.extra.chain` MUST be `bsv`. A facilitator MUST NOT accept a Bitcoin-family
   identifier without the chain disambiguator.
3. **Recipient verification.** At least one transaction output's locking script MUST equal
   `accepted.extra.lockingScriptHex`, compared **byte-for-byte**. Facilitators MUST NOT
   match on a decoded address string, which admits encoding-variant mismatches.
4. **Amount verification.** The satoshis summed across **all** outputs matching that
   locking script MUST be greater than or equal to `accepted.amount`. A sum greater than
   `amount` MUST be accepted: a UTXO payer often cannot hit an exact figure without an
   additional output, and rejecting overpayment strands funds already spent.
5. **Expiry check.** The current time MUST NOT be after `accepted.extra.expiresAt`.
6. **Requirement binding.** The requirement MUST correspond to the resource being
   requested. Without this a payer can satisfy an expensive requirement with a cheap
   payment that verifies perfectly.
7. **Prior settlement.** *(Stateful; resource server only.)* If the requirement is already
   settled, verification succeeds and settlement is skipped.

A malformed transaction MUST NOT be able to fault the facilitator: unparseable bytes from
an unknown client are a client error, not a server error.

## Settlement

Settlement is **broadcast**. The facilitator, not the payer, submits the transaction: this
is what actually collects the funds, and it delegates double-spend arbitration to the
network.

1. Broadcast the transaction.
2. A rejection meaning **already known** — already in the mempool, duplicate — MUST be
   treated as **successful** settlement, using the locally computed txid. It is the
   expected result of an idempotent retry.
3. A rejection of the **transaction** (unparseable, missing inputs, script failure,
   mempool conflict) is **terminal**. The resource MUST NOT be served, and the client MUST
   NOT be told to retry: the same bytes will fail identically.
4. A failure of the **broadcaster** (rate limit, outage, connection failure) is
   **retryable** and MUST NOT be reported as terminal. The transaction is valid; a payer
   told otherwise discards a good signed transaction and pays a second network fee.
   Responses SHOULD carry an explicit `retryable` boolean rather than requiring the client
   to infer intent from a status code, and MUST NOT forward the broadcaster's raw error
   body — providers answer rate limits with full HTML pages.
5. Mark the requirement settled, recording the txid.

Settlement MUST be idempotent per requirement, and concurrent settlements of the same
requirement MUST be serialized: the "already settled?" check and the "mark settled" write
straddle a network round trip, and two concurrent submissions will otherwise both settle.

Facilitators SHOULD broadcast through more than one provider. A single rate-limited
provider otherwise halts all settlement, which is a liveness dependency on a third party
for a payment that is already valid. A provider that answers success for transactions the
network later discards MUST have its successes verified against a party that did not
broadcast them, before the resource is served.

## `PAYMENT-RESPONSE` Header Payload

```json
{
  "success": true,
  "transaction": "8beeaead43c578de5b22c0bd30ac6342ecd1855d7ad31dfa223482e920d12bbc",
  "network": "bip122:000000000019d6689c085ae165831e93",
  "extensions": { "status": "mempool" }
}
```

`transaction` is the BSV txid. `payer` is omitted: this binding does not identify the payer.

`extensions.status` follows the Cardano binding's vocabulary and MUST be stated. See below.

## Settlement finality

**The reference implementation authorizes on mempool acceptance (0-conf) and declares
`"status": "mempool"`.** The Cardano binding permits this but strongly discourages it, so
the disagreement is stated openly rather than buried.

The reasoning is economic, and it does not generalise. These are sub-cent payments where
the network fee is a meaningful fraction of the payment itself; a double-spend to reverse
one costs the attacker more than it recovers, and waiting for a confirmation would add
minutes of latency to a request priced at a fraction of a satoshi. That is a defensible
operating point for metered API access and an indefensible one for anything of value.

Accordingly: implementations serving high-value resources SHOULD wait for confirmation and
report `"status": "confirmed"`. This binding does not mandate a policy, but it does require
that the policy be **declared**, so a payer can judge the risk rather than discover it
from a reorg.

## Security considerations

- **Replay across requirements is structurally impossible** — the destination exists for
  exactly one requirement.
- **Replay of the same settlement** is a no-op by idempotency. No timestamp window is
  needed, so there is no clock-skew failure mode.
- **Master-secret blast radius.** Where destinations are derived deterministically from one
  master secret, **compromise of that secret exposes the key to every destination the
  server has ever issued or will issue** — past payments included, since each is
  recomputable from a stored identifier. This is the dominant risk of that convenience.
  Servers using it MUST protect the secret as a hot wallet key and SHOULD sweep collected
  funds rather than leaving balances at derived destinations.
- **Receiving keys are not spending keys.** Keep the payment-receiving secret separate from
  any wallet the service spends from. Commingling corrupts UTXO selection and accounting
  at once.
- **Unmetered challenge issuance** allocates server state and a key per request. Servers
  SHOULD rate-limit issuance, but MUST NOT rate-limit a request *carrying payment* ahead of
  settling it — refusing a paid request leaves the payer holding a broadcast transaction
  and nothing to show for it.
- **Clients MUST cap what they will auto-pay.** A client that pays whatever a server asks
  has delegated its budget to a stranger.
- **Clients MUST NOT trust an `unspent` listing blindly.** Bitcoin UTXO indexes lag the
  mempool and will offer coins an unconfirmed transaction has already spent; selecting by
  value then reliably picks the stale one, because change is smaller than its parent.
  Clients SHOULD confirm a candidate is unspent before signing.

## Differences from other `exact` bindings

| | This mode (BSV P2PKH) | BSV BRC-29/42 (#2890) | Cardano | EVM |
| --- | --- | --- | --- | --- |
| Transfer method | signed tx, facilitator submits | signed tx, recipient wallet internalizes | signed tx, facilitator submits | EIP-3009 authorization, facilitator executes |
| `payTo` | unique P2PKH address | BRC-100 identity **public key** | address | address |
| Destination | named directly, unique per requirement | BRC-42 ECDH-derived child key | address | address |
| Payload encoding | hex raw transaction | base64 BEEF + derivation fields | base64 CBOR | signature + authorization |
| Replay protection | unique destination per requirement | derivation suffix timestamp + wallet `isMerge` | nonce = unspent UTXO input | EIP-3009 nonce |
| Amount rule | `>= amount` | `== amount` | `>= amount` | `== amount` |
| Client requirement | signing only | BRC-100 wallet | Cardano wallet | EIP-712 wallet |
| Third-party facilitator | **yes** | no — needs recipient's wallet | yes | yes |
| On-chain payee unlinkability | no | **yes** | no | no |
| Default finality | mempool (declared) | wallet-internalized | confirmed recommended | on-chain execution |

The two BSV modes are complementary, not competing: the third-party-facilitator row and
the unlinkability row are the same tradeoff read in opposite directions. A deployment that
needs multi-tenant facilitators takes this mode; one that needs payee privacy takes #2890.

## Properties this binding does not provide

- **Payer-verifiable destination.** The payer cannot cryptographically confirm the
  destination was derived for it; it takes the server's word. Its protection is that the
  destination is unique to its payment and non-delivery is attributable to a named service
  — reputational, not cryptographic.
- **Payer identity.** No payer key field, so no correlation, refunds to a known party, or
  payer reputation.
- **Ancestry proof.** The payload is a bare transaction, not an SPV-proof-carrying format,
  so the facilitator depends on a broadcaster for validation as well as relay.

## Relationship to #2890, and open items

This document assumes #2890 lands first and defines the BSV binding's core. It should be
read as adding a second addressing mode, not as an alternative specification. Concretely:

- **Network identifiers** — defer to #2890 (`bsv:mainnet` / `bsv:testnet`). **Pending** in
  the reference implementation; see the note under *Network identifier*.
- **`asset`** — already agreed (`"BSV"`), no action.
- **Structure** — #2890's spec has no `assetTransferMethod` layer (unlike Cardano's three).
  If this mode is accepted, whether it becomes a section of that document, a sibling file,
  or an `assetTransferMethod` split is the maintainers' call and is not assumed here.
- **`prepaid-calls`** — the multi-call credential is proposed separately as an extension
  and is orthogonal to both addressing modes.

## Implementations

- **Server:** live on BSV mainnet at <https://bsv.cx/pay>; machine-readable catalogue at
  <https://bsv.cx/.well-known/x402>.
- **Client:** a standalone `fetch` wrapper depending only on `@bsv/sdk`, containing no
  server-specific code and reading only x402 wire fields.

The examples above are one captured mainnet transcript, not illustrations: the
`PaymentRequirements`, the signed `payload.transaction`, and the `PAYMENT-RESPONSE`
txid all belong to the same real payment. Anyone can verify it end-to-end — the
transaction hex decodes to txid
`8beeaead43c578de5b22c0bd30ac6342ecd1855d7ad31dfa223482e920d12bbc`, which pays exactly
10 satoshis to the script named in `lockingScriptHex`:

```
curl https://api.whatsonchain.com/v1/bsv/main/tx/hash/8beeaead43c578de5b22c0bd30ac6342ecd1855d7ad31dfa223482e920d12bbc
```

(human-readable: <https://whatsonchain.com/tx/8beeaead43c578de5b22c0bd30ac6342ecd1855d7ad31dfa223482e920d12bbc>).
