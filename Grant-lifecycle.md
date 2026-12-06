A grant is one Hedera account plus the messages about it on the request feed and the receipt log, two Hedera Consensus Service topics: append-only logs that anyone can post to and anyone can read. The policy signer works out a grant's state from those public records alone, on every request, and the same records let anyone else check it. This page follows one grant from opening to closing.

## The states

The policy signer names five states (`deriveGrantState` in [`backend/policy-signer/src/grant-state.ts`](https://github.com/zelenevn/probono/blob/main/backend/policy-signer/src/grant-state.ts)):

| State | When |
| --- | --- |
| `awaiting_request` | The grant account exists, but no valid `grant.request` names it yet |
| `open` | The request is published, the budget is not yet fully funded, and `fundBy` has not passed |
| `active` | Donors funded the whole budget by `fundBy`; no `grant.closed` names the grant yet |
| `expired` | `fundBy` passed before the budget was funded |
| `closed` | The grant was active, and the policy signer's operator posted `grant.closed` for it |

A deadline passes when the time is strictly after it. Spending is allowed only while the grant is `active`, `spendBy` has not passed, no `grant.result` from the lab names it, and no unexpected debit left its account.

## From opening to closing

```mermaid
sequenceDiagram
  participant Lab
  participant Signer as "Policy signer"
  participant Grant as "Grant account"
  participant Feed as "Request feed"
  participant Donor
  participant Gateway as "Provider gateway"
  participant Log as "Receipt log"
  Lab->>Signer: POST /grants with a new lab grant key
  Signer->>Grant: create account, key policy AND (lab OR refund)
  Lab->>Feed: grant.request (plan, budget, fundBy, spendBy)
  Donor->>Grant: USDC transfer, memo = grant ID
  Donor->>Feed: grant.funding with the five check results
  Lab->>Signer: POST /payments for one model call
  Signer->>Log: policy.decision
  Lab->>Gateway: paid call, transfer signed by signer and lab
  Gateway->>Log: usage.receipt
  Lab->>Feed: grant.result (resultUri, resultHash)
  Signer->>Grant: return unspent USDC to donors
  Signer->>Feed: grant.closed
```

### 1. Opened: `awaiting_request`

The lab makes a new key for this grant only, the **lab grant key**, and sends its public half to `POST /grants` on the policy signer. The policy signer accepts the request in one of two ways: with its bearer token (the web runner uses this), or signed by a key of the lab's own account together with the lab's ENS name, which must resolve to that account and must not be `delisted`.

The policy signer's operator account creates the grant account and pays for it, about 1.5 HBAR. The account's key is `policy AND (lab OR refund)` (see [Keys and accounts](https://github.com/zelenevn/probono/wiki/Keys-and-accounts)), its memo is `probono:grant:<grantId>`, it holds no HBAR, and it has one automatic token association, so the first USDC transfer associates the token without a separate step. The grant ID is `grant-` and 16 hex characters.

### 2. Requested: `open`

The lab's own account posts `grant.request` to the request feed: the title, a specification URI and its SHA-256 hash, the plan (provider, model, unit price and number of calls per line), the budget, `fundBy`, `spendBy`, and the grant account. The budget must equal the sum of calls times unit price, and `fundBy` must not be after `spendBy`. The policy signer takes the first such message for the grant whose payer is the lab account that opened it, and ignores later or foreign ones.

### 3. Funded: `active`

A donor sends USDC to the grant account with the grant ID as memo, then posts `grant.funding` with the amount, the transfer ID and the results of its five checks. The policy signer ignores `grant.funding`; it counts only the transfers on the ledger.

Each contribution from a single account is accepted up to the remaining gap. The contribution that brings the accepted total exactly to the budget, at or before `fundBy`, makes the grant `active`. Anything above the gap, anything after activation and anything after `fundBy` is excess, and the policy signer returns excess at once.

### 4. Spending

Each model call is one payment out of the grant account, decided and co-signed by the policy signer and countersigned with the lab grant key. The policy signer posts every decision, approved or refused, as `policy.decision` to the receipt log. The provider posts a `usage.receipt` for the call to the receipt log. The details are on the [Payments](https://github.com/zelenevn/probono/wiki/Payments) page.

### 5. Result posted

The lab's account posts `grant.result` with the result's URI and SHA-256 hash. From then on the policy signer refuses every payment for the grant (`grant_result_posted`).

### 6. Money returned

A closing job inside the policy signer looks at every grant every `CLOSING_INTERVAL_SECONDS` (default 30). Once an active grant has its result or is past `spendBy`, and no approved payment is still waiting to settle, it splits what is unspent among the contributions in proportion to what each gave, rounding down, with the remainder to the earliest contribution. It sends all the shares in one USDC transfer, signed with the policy key and the refund key, with the memo `probono:return:unspent:<grantId>`. The operator pays the fee. One step credits at most 9 accounts; a grant that needs more waits for a person.

### 7. Closed: `closed`

When nothing is left to return, the operator posts `grant.closed` to the request feed with `spent` and every refund (recipient, amount, transaction ID). The grant is now `closed`.

## The deadlines

| Deadline | Before it | When it passes |
| --- | --- | --- |
| `fundBy` | Contributions count toward the budget | If the budget is not funded, the grant is `expired`. After `fundBy` plus 15 seconds, so the Mirror Node can catch up, the policy signer returns every accepted contribution in full (memo kind `expired`) and posts `grant.closed` with `spent` 0. An expired grant that never received a contribution gets no `grant.closed`. |
| `spendBy` | An `active` grant may pay providers | The policy signer refuses payments (`grant_past_spend_by`) and returns the unspent part as in step 6 |

## Where the detail is

- States, the closing job, every refusal and the `needsOperator` reasons: [`backend/policy-signer/README.md`](https://github.com/zelenevn/probono/blob/main/backend/policy-signer/README.md).
- Message fields and validation: [`packages/shared/README.md`](https://github.com/zelenevn/probono/blob/main/packages/shared/README.md).
