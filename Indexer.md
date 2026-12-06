The indexer is a Go service that reads Probono's public record from the Hedera Mirror Node and serves it as a read-only JSON API. The Mirror Node is Hedera's public history service: it serves every past transaction and topic message over REST. The platform's payments page reads it, and the auditor asks it whether a payment has a valid receipt. The code is in [`backend/indexer`](https://github.com/zelenevn/probono/tree/main/backend/indexer).

## What it is for

Once a minute the indexer reads three kinds of source. It reads the request feed and the receipt log, which are Hedera Consensus Service topics: append-only logs where anyone can post and the network fixes the order. It also reads every movement of USDC on each grant account. It stores what it reads in Postgres and answers three questions: which grants exist, which transfers out of a grant account are payments to providers, and whether each payment has a valid receipt.

**Which grants it trusts.** A `grant.request` on the request feed becomes a grant only if the Mirror Node shows that the operator account created the grant account. The operator account is the policy signer's operator, set by `INDEXER_OPERATOR_ACCOUNT`. The creation must be a successful `CRYPTOCREATEACCOUNT` with the memo `probono:grant:<grantId> lab:<labAccountId>`. The account's own memo must be `probono:grant:<grantId>`. The lab account named in the creation memo must have posted the request. The first request that passes, per grant ID and per account, wins.

**How it decides a transfer is a payment.** A transfer is a payment when all of these hold:

1. it is a top-level `CRYPTOTRANSFER`, not a child record;
2. the grant account was debited;
3. the x402 facilitator paid the fee: the account in the transaction ID is `INDEXER_FACILITATOR`;
4. exactly one other account moved in the asset, up by the same amount. That account is the payee.

So a refund, whose fee the operator account pays, is not a payment, nor is a gift into the account.

**Payment states and receipts.** A payment is `settled` when it is on the ledger, `matched` when a valid `usage.receipt` names it, and `unmatched` when no valid receipt came within the receipt window. The window is 5 minutes by default. A receipt is valid when it names the payment's transaction ID, was posted by the payee's account, states the amount paid, and reached consensus within the window. It must also be the first such receipt. Later copies are marked `duplicate`. The indexer stores invalid receipts too, with a reason: `no_transfer`, `not_from_payee`, `amount_mismatch`, `duplicate` or `late`.

**A grant is live or finished.** It is finished when the operator account's `grant.closed` names it, or one hour after its `spendBy`. The API reports this as `live`.

**Not built.** The indexer stores gifts and refunds on grant accounts but does not serve them. It does not count contributions per donor or spending against budget. It does not check that what came in equals what went out plus what is left. It has no grant states such as funded or refunded, only `live`. It does not read `audit.result` messages and computes no provider scores. It does not read ENS: it takes the lab's name in a request as written and never resolves `hedera.account`.

## What it holds and what it is trusted with

The indexer has no authority. It holds no Hedera key, signs nothing and posts nothing. Its database holds only ledger facts: transfers on grant accounts, receipts, requests and notices, each with a cursor. States are worked out in the queries that read them. With an empty database it reads every source from the start and gives the same answers, so anyone can recompute what it serves from the Mirror Node. The API has no authentication, because everything it serves is public. The only secret it uses is the password to its own database.

## Its interface

| Route | Meaning |
| --- | --- |
| `GET /grants` | Accepted grants, newest first, live or finished |
| `GET /grants/{grantId}` | One grant |
| `GET /grants/{grantId}/payments` | One grant's payments |
| `GET /payments` | Payments out of grant accounts, with their state; `grantId` filters |
| `GET /payments/{txId}` | One payment with the receipt that matched it; the auditor uses this |
| `GET /receipts` | Every `usage.receipt` on the receipt topic, valid or not, with a reason |
| `GET /openapi.json` | The OpenAPI 3.1 description |
| `GET /docs` | Swagger UI; `/` redirects here |
| `GET /healthz` | `200` while the process serves; does not check the database or the Mirror Node |

Lists come in pages of up to 1000, newest first, with `limit`, `before` and a `next` path.

## The settings that change its behaviour

- `INDEXER_OPERATOR_ACCOUNT`: the policy signer's operator account. Only grant accounts it created count. Required.
- `INDEXER_DATABASE_URL`: the Postgres connection. Required.
- `INDEXER_REQUEST_FEED`: the topic it reads grants from.
- `INDEXER_RECEIPT_TOPIC`: the topic it reads receipts from. The code default is the shared receipt log.
- `INDEXER_RECEIPT_WINDOW`: how long after a payment a receipt still counts.
- `INDEXER_FACILITATOR`: the fee payer whose transfers count as payments. It must differ from the operator account.
- `INDEXER_ASSET`, `INDEXER_ASSET_SYMBOL`, `INDEXER_ASSET_DECIMALS`: the token it reads. The default is testnet USDC, and HBAR is refused.
- `INDEXER_MIRROR_URL`: the Mirror Node it reads.
- `INDEXER_POLL_INTERVAL`: the time between passes.
- `INDEXER_CORS_ORIGINS`: the browser origins allowed to read the API.
- `INDEXER_ADDR`: the address it listens on.

If you change the feed, receipt topic, window, facilitator or operator, every answer is worked out again from stored facts. The indexer does not read the ledger again.

## Where it runs

**Public deployment.** [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) runs the `indexer` service with its own Postgres, `indexer-db`, at https://probono-indexer.zlnck.dev. Its operator account is `HEDERA_OPERATOR_ID`, the same account the policy signer uses. It reads the shared request feed `0.0.11726411`. It reads receipts from `RECEIPT_TOPIC`, whose default is `0.0.11730527`. That is the topic the provider gateway and auditor in this stack also use, not the shared receipt log `0.0.11726414`. It polls once a minute.

**Local stack.** [`deploy/local/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/local/compose.yaml) runs the indexer on `127.0.0.1:8084`. It reads the two scratch topics that `setup.sh` creates, from `REQUEST_FEED_TOPIC_ID` and `RECEIPT_LOG_TOPIC_ID`. Its operator account is the root operator that `setup.sh` takes from the repository's `.env`, so it lists only the grants that stack opens. It polls every 15 seconds. See [`deploy/local/README.md`](https://github.com/zelenevn/probono/blob/main/deploy/local/README.md).

[Testnet reference](https://github.com/zelenevn/probono/wiki/Testnet-reference) lists the IDs.

The folder README has the full rules, the reading order and the migrations: https://github.com/zelenevn/probono/blob/main/backend/indexer/README.md
