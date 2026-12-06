Every model call a grant pays for is one USDC transfer out of the grant account, paid inside the same HTTP exchange that asks for the answer. The protocol is x402: the provider answers an unpaid request with HTTP 402 and a price, and the caller repeats the request with a signed payment attached. An x402 facilitator, a service that checks and submits such payments, puts the transfer on Hedera and pays its network fee. Probono uses Blocky402 as the facilitator.

## One paid call

```mermaid
sequenceDiagram
  participant Lab as "Lab (agent tools or web runner)"
  participant Gateway as "Provider gateway"
  participant Signer as "Policy signer"
  participant Log as "Receipt log"
  participant Fac as "Facilitator (Blocky402)"
  participant Hedera as "Hedera and Mirror Node"
  Lab->>Gateway: chat request, no payment
  Gateway-->>Lab: 402 with price, payTo, asset, feePayer
  Lab->>Signer: POST /payments, signed with the lab grant key
  Signer->>Hedera: read the grant's ledger, ENS name of the provider
  Signer->>Log: policy.decision
  Signer-->>Lab: transfer signed with the policy key
  Lab->>Lab: check the bytes, countersign with the lab grant key
  Lab->>Gateway: same request with PAYMENT-SIGNATURE
  Gateway->>Fac: verify
  Gateway->>Gateway: run the upstream model
  Gateway->>Fac: settle
  Fac->>Hedera: submit the transfer, pay the fee
  Gateway->>Hedera: wait until the Mirror Node shows SUCCESS
  Gateway-->>Lab: the answer
  Gateway->>Log: usage.receipt
```

1. **The price.** The lab sends an ordinary OpenAI-style chat request to `POST /v1/chat/completions` on the provider gateway. The gateway prices it from its price file, by output-size tier, and answers 402 with the amount, the asset (USDC `0.0.429274`), the account to pay (`payTo`) and the facilitator's fee payer.
2. **The request to the policy signer.** The lab's tools build a payment request from that quote (`requestId`, `grantId`, provider name, model, amount, asset, `payTo`, `feePayer`, `requestedAt`), sign its canonical JSON with the lab grant key, and send it to `POST /payments` on the policy signer.
3. **The decision.** The policy signer runs its checks (below). It builds the transfer itself: one debit of the amount from the grant account and one credit to `payTo`, a transaction ID for the facilitator's fee payer, 120 seconds of validity. It reserves the amount, signs with the policy key, posts its `policy.decision` to the receipt log, and only then returns the signed bytes.
4. **The two signatures.** The lab's tools check the bytes before countersigning: every node copy is identical, the transfer equals the one rebuilt from the lab's own request, it carries exactly one signature and that one is the policy key's, and at least 30 seconds of validity remain. Then the lab countersigns with the lab grant key. Policy plus lab satisfies the grant key `policy AND (lab OR refund)`.
5. **The x402 request.** The lab repeats the chat request with the signed transfer in the `PAYMENT-SIGNATURE` header. The gateway checks it against its own requirements and asks the facilitator to verify it.
6. **The facilitator.** The gateway runs the upstream model first, so a failed call is not charged. Then it asks the facilitator to settle; the facilitator submits the transfer to Hedera. The gateway sends the answer only after the Mirror Node, Hedera's public read API, shows the transfer as `SUCCESS`.
7. **The receipt.** If the gateway has the payee account's key, it posts a `usage.receipt` to the receipt log from the payee account: the payment's transaction ID, model, token counts, amount and hashes of the request and the answer.

## What the policy signer checks

In this order, stopping at the first failure; each failure has its own reason code in the `policy.decision`:

1. The grant may spend now: `active`, before `spendBy`, no result posted, no unexpected debit.
2. The asset is the configured USDC token and the fee payer is the configured facilitator's.
3. The grant's plan has a line for this provider and model.
4. The provider's ENS name resolves, to `payTo`, with status exactly `active`. Names are read on every decision, with no cache.
5. The amount is positive, at most the plan line's unit price, and at most `PER_CALL_CAP_USDC` when that is set.
6. Spent plus open reservations plus this amount is within the budget.

A refusal is a decision too: it is answered with HTTP 200 and published like an approval. The full list is in [`backend/policy-signer/README.md`](https://github.com/zelenevn/probono/blob/main/backend/policy-signer/README.md#the-decision).

## What the tools check before money moves

The lab's tools, which run on the lab's machine or in the web runner, refuse the call before anything is signed when the request is not a valid canonical inference request, the quote is not USDC on Hedera testnet, `payTo` is not the account the provider's name resolves to, or the amount is above the caller's maximum. After the policy signer answers they check the bytes as in step 4. These are rules in the tools' code, not guarantees; the guarantees are the policy signer's co-signature and the ledger. Details: [`agents/tools/README.md`](https://github.com/zelenevn/probono/blob/main/agents/tools/README.md#paying-from-a-grant).

## Who pays the network fee

The facilitator's fee payer, `0.0.7162784`. The transfer's transaction ID names it, so it pays the fee, and the grant account's debit is exactly the price. The grant account holds no HBAR. The provider pays the fee of its own receipt; the policy signer's operator pays for `policy.decision`.

## How a call is never paid twice

- **One transaction ID per call.** The transaction ID is fixed when the transfer is signed, and every retry sends the same signed bytes. Hedera accepts a transaction ID once.
- **The same `requestId` gets the same answer.** The policy signer returns the first answer to a repeated `requestId` with the same body and reserves nothing more. This memory lives in the process, so after a restart a repeated request can be approved again with a new transaction; both count against the budget, so the budget still holds.
- **Reservations.** Between signing and settlement the amount is reserved, so parallel requests cannot together pass the budget. A reservation ends when the payment appears on the ledger or 135 seconds after its valid start.
- **Replay at the gateway.** A request that carries an already settled payment is served from the stored answer without charging again. This guard is in memory.
- **When the outcome is unknown,** the tools ask the Mirror Node until the transfer's validity has passed, and never build a second payment.

## Where the detail is

- The gateway's flow, prices, receipts and errors: [`backend/provider-gateway/README.md`](https://github.com/zelenevn/probono/blob/main/backend/provider-gateway/README.md).
- The policy signer's payment API: [`backend/policy-signer/README.md`](https://github.com/zelenevn/probono/blob/main/backend/policy-signer/README.md#payments).
- Why the policy signer builds the transfer and the lab countersigns: [decision 0001](https://github.com/zelenevn/probono/blob/main/docs/decisions/0001-x402-payer.md).
