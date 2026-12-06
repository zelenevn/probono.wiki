On Hedera an account's key can be a single key or a structure of keys: a key list, where every member must sign, or a threshold key, where any `n` of its members must sign. Lists and thresholds can be nested. Probono uses this instead of a smart contract: who may move a grant's money, or an agent's money, is written into the account's key, and the network enforces it on every transaction.

## The grant account

Each grant has its own account, created by the policy signer (`buildGrantKey` in [`backend/policy-signer/src/grant-key.ts`](https://github.com/zelenevn/probono/blob/main/backend/policy-signer/src/grant-key.ts)). Its key is:

```
KeyList[ policy, KeyList[ lab, refund ] threshold 1 ]
```

In words: `policy AND (lab OR refund)`. Every transfer out of the account needs the policy key, plus either the lab grant key or the refund key.

| Part of the key | Who holds it | Used for |
| --- | --- | --- |
| Policy key | The policy signer (`POLICY_KEY`) | Every payment and every refund |
| Lab grant key | The lab, for this grant only: the lab's agent tools, or the web runner for a grant opened from the browser | Countersigning each payment |
| Refund key | The policy signer (`REFUND_KEY`) | Returning money to donors |

**Why it is nested.** An earlier design used a flat 2-of-3 key over the same three keys. Under it, the lab grant key and the refund key together could move the money without the policy signer. The nested key requires the policy key on every movement. The spike in [decision 0001](https://github.com/zelenevn/probono/blob/main/docs/decisions/0001-x402-payer.md) settled a payment through the x402 facilitator with this key, so the facilitator accepts it.

**What follows from it.**

- The lab cannot move a grant's money alone. It needs the policy signer's signature, and the policy signer signs only a payment that matches the published plan.
- The policy signer holds both the policy key and the refund key, so **the policy signer can move a grant's money alone**, to any account. It uses this to return money to donors. The policy signer is a service the team runs. It is trusted; it is not an independent or trustless party.
- Before funding, a donor's tools read the account's key from the Mirror Node, Hedera's public read API, and check it has exactly this shape with the policy signer's published key (`checkGrantKey` in [`packages/shared`](https://github.com/zelenevn/probono/tree/main/packages/shared)).

## The agent's account

An agent pays from its own account. Its key is a threshold key, 1 of 2: **the agent's key or the owner's key**. Either one can sign alone.

The account is made in one of two ways: by pairing, where the owner's wallet signs one transaction that creates and funds the account, or by the command `probono owner-create-agent`. The agent's key is generated on the agent's machine and never leaves it; the owner's key stays in the owner's wallet.

With the owner's key alone, the owner can:

- empty the account to the owner's account (`owner-withdraw`);
- set the account's key to the owner's key alone, after which the agent's key signs nothing (`owner-revoke`);
- check that the key still has this shape (`owner-check-agent`).

These owner commands exist only on the command line. They are not agent tools, and the agent tools server never reads the owner's settings; a test in `agents/tools/src/cli-owner.test.ts` fails if that changes. The commands are described in [`agents/tools/README.md`](https://github.com/zelenevn/probono/blob/main/agents/tools/README.md#owner-commands).

## The operator account

The policy signer's operator account (`HEDERA_OPERATOR_ID`, `0.0.11700642` on testnet) pays for three things: creating grant accounts (about 1.5 HBAR each), the network fee of every refund out of a grant, and the policy signer's own messages (`policy.decision`, `grant.closed`). Its role is also part of how a grant is read: a debit out of a grant account whose transaction the operator paid for counts as a refund, and only a `grant.closed` posted by the operator closes a grant. The indexer trusts only grant accounts this operator created.

## The web runner's keys

A lab in the browser has only its wallet, and a wallet prompt for every model call is not usable. So for a grant opened from the browser, the web runner makes the **lab grant key** and keeps it, one file per grant (`grant-keys/<grantId>.json`, mode 0600). That key is the lab grant key, not the lab's own account key. It can move only that grant's money, only with the policy signer's signature, and so only inside the published plan. The lab's account key stays in its wallet; the wallet signs the request and the result. Details: [`backend/web-runner/README.md`](https://github.com/zelenevn/probono/blob/main/backend/web-runner/README.md).

## Who can move money alone

| Account | Key | Who can move its money alone | Who cannot |
| --- | --- | --- | --- |
| Grant account | `policy AND (lab OR refund)` | The policy signer, which holds the policy and refund keys | The lab, with its lab grant key or its account key; the web runner; a donor; the provider |
| Agent account | 1 of 2: agent or owner | The agent, with its key; the owner, with the owner's key | Anyone else, including the policy signer |
| Operator account | The operator key | The policy signer | Everyone else |
| A lab's, donor's or owner's own account | Its own key, in a wallet or on the agent's machine | Its holder | Everyone else |
| Provider payee account | The provider's key | The provider; the provider gateway holds it only to post receipts | Everyone else |
| Auditor account | The auditor's key | The auditor | Everyone else |

The facilitator's fee payer, `0.0.7162784`, pays the network fee of each payment. It does not hold a key to any grant account: it submits a transfer that the grant's keys have already signed.

## Where the detail is

- The grant account's key and its check: [`backend/policy-signer/README.md`](https://github.com/zelenevn/probono/blob/main/backend/policy-signer/README.md#the-grant-account).
- Pairing and the owner commands: [`agents/tools/README.md`](https://github.com/zelenevn/probono/blob/main/agents/tools/README.md).
- What each limit is enforced by: [`agents/README.md`](https://github.com/zelenevn/probono/blob/main/agents/README.md#spending-controls).
