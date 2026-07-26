# Extension: `free-trial`

## Summary

The `free-trial` extension lets a server offer a bounded number of requests **at no
payment**, and — critically — advertises that offer **inside the `402` itself**, so a
client that has just discovered it cannot pay can discover that it does not need to.

The barrier to adopting a micropayment API is rarely the price. It is that a client must
acquire the currency *before* it can evaluate whether the service is worth acquiring the
currency for. That ordering kills evaluation: the cost of the first call is not the
price, it is onboarding to a payment rail on the strength of a marketing page.

A trial fixes that only if the client can **find** it. A trial documented in prose, in a
README, or in a JSON body that a conformant client has no reason to read is invisible to
an autonomous agent, which parses the `PAYMENT-REQUIRED` header and acts on it. Placing
the offer in `extensions` puts it in front of the client at the exact moment it learns it
cannot pay — which is the only moment it matters.

It is specified as an extension rather than as scheme behaviour on purpose. Schemes
define *how funds move*. This defines *a case in which no funds move at all*, which is
not a property of any scheme.

This extension is **scheme-agnostic and chain-agnostic**. It composes with
[`prepaid-calls`](./prepaid_calls.md): a trial grant is naturally a prepaid-calls
credential with a balance the payer did not pay for, so a client's code path for spending
a trial credential and a purchased one is identical.

---

## `PaymentRequired`

A server with an open trial pool advertises:

```json
{
  "extensions": {
    "free-trial": {
      "info": {
        "calls": 3,
        "grantUrl": "https://example.com/pay/trial",
        "method": "POST",
        "requestBody": { "resource": "hello" },
        "credentialHeader": "X-Pay-Token",
        "note": "no payment, no account — POST the body above to grantUrl for a token"
      },
      "schema": {
        "$schema": "https://json-schema.org/draft/2020-12/schema",
        "type": "object",
        "properties": {
          "calls": { "type": "integer", "minimum": 1 },
          "grantUrl": { "type": "string", "format": "uri" },
          "method": { "type": "string" },
          "requestBody": { "type": "object" },
          "credentialHeader": { "type": "string" }
        },
        "required": ["calls", "grantUrl"]
      }
    }
  }
}
```

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `calls` | `integer` | Required | Requests the trial grants. MUST be ≥ 1. |
| `grantUrl` | `string` | Required | Absolute URL the client requests the credential from. |
| `method` | `string` | Optional | HTTP method for `grantUrl`. Default `POST`. |
| `requestBody` | `object` | Optional | Body to send verbatim. Given as a literal object, not a schema, so no construction is required. |
| `credentialHeader` | `string` | Optional | Header the credential is presented in. Default `X-Pay-Token`. Same rules as `prepaid-calls`. |
| `note` | `string` | Optional | Human-readable summary. MUST NOT carry information a client needs. |

### The self-description requirement

**A client MUST be able to obtain and spend a trial credential using the extension alone,
with no access to the server's documentation.** `grantUrl`, `method`, `requestBody` and
`credentialHeader` are together sufficient: fetch, send, present.

This is the requirement the extension exists for, so it is stated as a testable property
rather than left implied. A useful conformance test is to construct the entire flow from
the decoded `PAYMENT-REQUIRED` header and nothing else, and assert the resource comes
back. If that test needs one string from a docs page, the extension has failed.

---

## Discovery documents

Placing the offer in the `402` is necessary but, for one increasingly common client, not
sufficient.

The header placement above assumes a client discovers the service by making a request and
reading the refusal. An agent driven by a discovery catalogue — an MCP registry entry, a
`.well-known` document, a service index — does not: it reads that catalogue *first*,
decides there whether the service is usable, and may never issue the request that would
trip a `402`. If the catalogue advertises only the paid path, that agent concludes it
needs funds it does not have and leaves, having never seen the trial that sat one `402`
away. The failure mode is exactly the one this extension exists to prevent — an invisible
trial — displaced by one layer. The fix is the same: put the offer where the client looks.

- **A server that publishes a machine-readable discovery document SHOULD advertise the
  trial in that document too**, not only in the `402`. The same fields suffice, and the
  self-description requirement applies one layer out: a client MUST be able to obtain a
  credential from the discovery document alone.
- **The per-resource scope SHOULD be stated wherever the trial is advertised.** A
  credential is bound to the resource it was granted for. A client that presents it for a
  different resource receives an authorization error which, absent a hint, is
  indistinguishable from an expired or broken credential — and a client that reads it that
  way abandons a trial it still has. The error SHOULD name the scoping and point at the
  grant path for the attempted resource.

This is a `SHOULD`, not a `MUST`: a server with no discovery document has nothing to
extend, and the `402` remains the one mandatory surface. But where a discovery document
exists it is an agent's first read, and a trial invisible there is — for that agent — no
trial at all.

---

## Obtaining the credential

The client sends `method` to `grantUrl` with `requestBody`. On success the server returns
a credential usable exactly like a purchased one:

```json
{
  "ok": true,
  "token": "2edf5324…",
  "resource": "hello",
  "callsRemaining": 3
}
```

The credential SHOULD be indistinguishable in *use* from a paid credential, so a client
needs one code path. It MAY be distinguishable in the server's own records — marking a
trial credential as such is honest bookkeeping; disguising it as a settled payment
corrupts the payment record to save a string.

---

## Requirements

- A server **MUST NOT advertise a trial it will refuse.** Advertising an offer that is
  already closed sends the client on a round trip to a `429`. This applies to the pool
  being exhausted and, where the server can determine it, to a caller that has already
  used its allowance. See *Reference implementation status* below.
- On exhaustion of a trial credential's calls, the server **MUST** respond `402` with a
  fresh `PaymentRequired` — identical to the `prepaid-calls` rule. This is the conversion
  moment: a caller that has spent a trial has just finished evaluating the service and is
  the most likely to pay. A bare error at that point discards the entire purpose of
  offering the trial.
- On refusing a *grant* (allowance already used, pool empty) the server **SHOULD** respond
  `429` and **MUST** point at the paid path — a URL the client can act on, not prose.
- A trial **MUST NOT** require an account, signup, or any identifier the client must first
  obtain. Whatever the server uses to bound the allowance is its own business and MUST be
  derivable from the request.
- The trial **MUST** be bounded by something the server controls globally, not only
  per-caller. Per-caller limits alone bound nothing in aggregate.
- A server **MUST NOT** describe the trial as unlimited, and SHOULD render the true
  remaining figure wherever it states one.

---

## Reference implementation status

`bsv.cx` implements this extension, including *Discovery documents* above: the trial is
advertised in its `/.well-known/x402` catalogue and as a `howToPay` step, and a
cross-resource credential use returns a scoping hint that points at the grant path for the
attempted resource. One deviation is known and stated rather than concealed:

- **The advertisement reflects the global pool only.** A caller that has already spent
  its own allowance still sees `free-trial` in the challenge, follows `grantUrl`, and
  receives `429`. That violates the first requirement above in the per-caller case. It
  costs one wasted round trip rather than a dead end — the payable challenge is present
  in the same response — but it is a defect, not a design choice.

This is recorded here because a specification whose reference implementation quietly
diverges from it is an advertisement rather than a specification.
