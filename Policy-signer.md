The policy signer is the service that opens grant accounts, decides whether a payment from a grant may happen, and gives back unspent money when a grant ends. Probono has no smart contract. Its checks on `POST /payments` are the spending limit. It runs on Hedera testnet only.

## What it is for

A lab's agent cannot pay from a grant alone. When a provider gateway asks for payment, the agent asks the policy signer. The policy signer checks the request against the grant's published plan and budget. If the request passes, it builds the USDC transfer itself and signs it with the policy key. The lab checks the bytes and countersigns with its lab grant key. The provider gateway then hands the transfer to the x402 facilitator, a service that submits a signed payment to Hedera and pays its network fee. The policy signer never signs bytes that someone else built.

The policy signer also opens each grant account and closes each grant. The full flows are on [Grant lifecycle](https://github.com/zelenevn/probono/wiki/Grant-lifecycle) and [Payments](https://github.com/zelenevn/probono/wiki/Payments).

## What it holds and what it is trusted with

It holds three private keys:

- the **policy key**, which every transfer out of a grant account needs;
- the **refund key**, which it uses to return money to donors;
- the key of the **operator account**, which pays for new grant accounts, refund fees and the policy signer's own messages.

Each grant account's key is `policy AND (lab OR refund)`: a key list whose second member is a threshold key, a key that any 1 of its 2 members can satisfy (`buildGrantKey` in [`grant-key.ts`](https://github.com/zelenevn/probono/blob/main/backend/policy-signer/src/grant-key.ts)). The account is created with one automatic token association, so it can receive USDC without first signing up for the token.

Because the policy signer holds both the policy key and the refund key, **it can move a grant's money alone**, to any account. The team runs it. It is a trusted service, not an independent or trustless party. See [Keys and accounts](https://github.com/zelenevn/probono/wiki/Keys-and-accounts) and [Trust and limits](https://github.com/zelenevn/probono/wiki/Trust-and-limits).

It derives every grant's state from the ledger only. On each request it reads the Mirror Node, Hedera's public REST API for accounts, transactions and topic messages, and the request feed. Its one file, the grant registry, is a cache that it rebuilds from the ledger at every startup. Its one piece of memory, the open reservations, it rebuilds from the receipt log at startup.

It writes to two Consensus Service topics, which are append-only public logs on Hedera:

- every payment decision, approved or refused, goes to the **receipt log** as a `policy.decision`;
- when a grant ends, a `grant.closed` goes to the **request feed**. Only a `grant.closed` from the operator account closes a grant.

**The closing job.** A job inside the service looks at every grant on a timer. For each grant it derives the state afresh from the ledger and takes at most one step: return excess contributions, refund an expired grant in full, refund the unspent part once the lab has posted its result or `spendBy` has passed, or post `grant.closed`. Each return is one USDC transfer signed with the policy key and the refund key, and the operator pays its fee. There is no manual trigger. Cases it cannot settle, such as an unexpected debit or more than 9 recipients in one step, it reports in `GET /grants/:id` as needing the operator.

## Its interface

| Method and path | Meaning |
| --- | --- |
| `GET /healthz` | Liveness: `{"status":"ok"}` |
| `GET /policy-key` | The policy public key, with its type, for donors to check grant keys against |
| `POST /grants` | Opens a grant account; needs the bearer token, or a lab's signature checked against its ENS name |
| `GET /grants` | Lists the grants in the registry, a page at a time, with each one's state |
| `GET /grants/:id` | One grant's state, balances, contributions, payments, refunds and closing status, derived from the ledger |
| `POST /payments` | Asks for one payment; needs the lab grant key's signature; answers with a decision |

The reads need no token. A refused payment is a decision with a reason code, not an HTTP error.

## The settings that change its behaviour

- `HEDERA_OPERATOR_ID`, `HEDERA_OPERATOR_KEY`: the operator account and its key.
- `POLICY_KEY`, `REFUND_KEY`: the two grant keys it holds; they must differ.
- `POLICY_SIGNER_TOKEN`: the bearer token for `POST /grants`, at least 32 characters.
- `POLICY_SIGNER_URL`: the host and port it listens on.
- `GRANT_REGISTRY_PATH`: where the registry cache is written.
- `MAX_OPEN_GRANTS`, `MAX_OPEN_GRANTS_PER_LAB`, `MAX_GRANTS_PER_LAB_PER_DAY`: limits on how many grants may be open, in total and per lab, and how many one lab may open in 24 hours.
- `PER_CALL_CAP_USDC`: the most one payment may move; unset means no cap beyond the plan's unit price.
- `PROBONO_NAME_SOURCE`: where provider names are read, `ens` or `file`.
- `SEPOLIA_RPC_URL`: the Sepolia RPC used to read ENS text records, the key-value records (such as `hedera.account` and `status`) attached to a name.
- `PROVIDER_DIRECTORY_PATH`: the stand-in name file, used only with `file` and only on scratch topics.
- `REQUEST_FEED_TOPIC_ID`, `RECEIPT_LOG_TOPIC_ID`: the request feed and receipt log; unset means the shared topics.
- `CLOSING_INTERVAL_SECONDS`, `CLOSING_STARTUP_DELAY_SECONDS`: how often the closing job runs, and how long after startup it first runs (at least 136 seconds, so nothing submitted before a restart can still land).
- `HEDERA_NETWORK`, `HEDERA_MIRROR_URL`, `HEDERA_USDC_TOKEN_ID`: optional; if set they must match testnet and the shared config, or it refuses to start.

## Where it runs

**Public deployment.** [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) runs it at https://probono-signer.zlnck.dev, on port 8081 inside the stack, with the live policy and refund keys. It reads provider names from ENS on Sepolia. It uses the shared request feed (`0.0.11726411`). Its receipt log is `RECEIPT_TOPIC`, which defaults to the scratch topic `0.0.11730527`, not the shared receipt log. `PER_CALL_CAP_USDC` defaults to `1.00`. The web runner and the platform API reach it inside the stack.

**Local stack.** [`deploy/local`](https://github.com/zelenevn/probono/blob/main/deploy/local/README.md) runs it at http://127.0.0.1:8081 with keys and topics that `setup.sh` creates and throws away. What differs:

- throwaway policy and refund keys, never the live ones;
- scratch topics for both the request feed and the receipt log;
- `PROBONO_NAME_SOURCE=file`, because no ENS name points at the throwaway accounts;
- `PER_CALL_CAP_USDC` defaults to `0.01`;
- a health check on `GET /healthz`.

Folder README: https://github.com/zelenevn/probono/blob/main/backend/policy-signer/README.md
