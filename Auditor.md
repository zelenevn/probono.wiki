The auditor checks that a provider serves the model it is paid for. It is built and deployed, and its public address answers. It is not part of the payment flow: nothing sends it calls, so it has audited no payment yet. A grant pays a provider whether or not the auditor exists.

## What it is for

A paid call leaves a `usage.receipt` on the receipt log, the Hedera Consensus Service topic (an append-only public log) where providers post receipts. The receipt carries hashes of the request (`reqHash`), the answer (`resHash`) and the model weights (`modelHash`). The auditor tests the receipt's claim:

1. A caller sends `POST /audits` with the payment's transaction ID, the canonical inference request and the answer text.
2. The auditor asks the indexer for the payment and its matched receipt. It refuses a report whose hashes, model, seed, provider or payee do not fit the receipt and its registry. A refusal gives no verdict and changes no score.
3. A worker re-runs the request with the same seed, at temperature 0 and with the request's `maxTokens`, on a reference copy of the model. If the answer's hash is not the receipt's `resHash`, it runs once more.
4. The auditor decides: `pass` when any run's hash equals `resHash`, else `fail`. It posts one `audit.result` per payment, method `rerun-seed-match`, to the receipt log from its own Hedera account.

Each provider has a score, worked out only from the auditor's own `audit.result` messages, in topic order ([`rating`](https://github.com/zelenevn/probono/blob/main/backend/auditor/rating/rating.go)). It starts at 60. A pass adds 1, up to 100. A fail takes 20, with no floor. A score below 40 delists: the auditor posts one `provider.delisted` on the receipt log and runs its delisting actions. A new provider is delisted by its second fail. A delisted provider stays delisted; there is no way back through the auditor. Anyone can recompute the scores from the topic. They count only messages whose payer is the auditor's account, as the Mirror Node (Hedera's public read API) reports it. See https://github.com/zelenevn/probono/wiki/Public-record.

Two things stop real audits today, even if a caller existed:

- **Gateway receipts are refused.** The provider gateway writes 64 zeros as `modelHash` for every model. Zeros mean "a private vendor model, no weights to hash", so the auditor answers `422 model_not_audited`. The zero hash cannot be registered as a model.
- **`maxTokens` differs.** The provider gateway does not read the canonical request's `maxTokens`; it runs every request at its top price tier's limit. The worker sends the request's `maxTokens`. When the two limits differ, the answers differ in length and the audit fails.

## What it holds and what it is trusted with

The service has three parts in one image:

- **`auditor`** holds the auditor's Hedera account key and its registry: the weights hash of each open model on sale, and each provider's ENS name with the Hedera account it is paid on. It accepts audits, decides verdicts, keeps scores, posts messages and delists. It never calls a model.
- **`auditor-worker`** runs models and nothing else. It holds the reference server's address and a models file, and no Hedera key. It writes only facts: the hash of each reference answer and its similarity.
- **Postgres** holds audits, the job queue, results, scores and an outbox. Every message is an outbox row before it is posted, under a unique key: at most one `audit.result` per payment and one `provider.delisted` per provider. At start, the auditor rebuilds scores from the receipt log; the topic wins over the database.

It is trusted to post honest verdicts from its own account. Readers trust only that account's messages. It keeps the lab's request and answer in its database and never shows or logs them.

It has two delisting actions, each on only when its setting is set. `names-file` sets the provider's `status` to `delisted` in the policy signer's stand-in name file. `ens` sets the ENS text record `status` (a key-value field stored on a name) to `delisted` on the provider's name on Sepolia, signed with the auditor's own Ethereum key. The public deployment sets neither, so a delisting there reaches only the receipt log. See https://github.com/zelenevn/probono/wiki/Names-on-ENS.

## Its interface

| Route | Meaning |
| --- | --- |
| `POST /audits` | Report a paid call. `202` with a new audit, `200` if already accepted. Needs a bearer token when one is set. |
| `GET /audits/{txId}` | One audit: state, verdict, runs, where its message is. |
| `GET /providers` | Every registry provider with its score and delisting. |
| `GET /models` | Every registry model with its queue and its workers. |
| `GET /healthz` | Status, unsettled audits, unposted messages; `ensAddress` when ENS delisting is on. |

The GETs are public and allow any origin.

## The settings that change its behaviour

Auditor:

- `AUDITOR_ACCOUNT_ID`, `AUDITOR_ACCOUNT_KEY`: the auditor's own Hedera account, which signs and pays for its messages.
- `AUDITOR_RECEIPT_TOPIC`: the topic it reads receipts from and posts verdicts to.
- `AUDITOR_INDEXER_URL`: where it looks up payments and receipts.
- `AUDITOR_DATABASE_URL`: its Postgres.
- `AUDITOR_REGISTRY_FILE`: the models and providers it audits.
- `AUDITOR_TOKEN`: when set, `POST /audits` needs it.
- `AUDITOR_NETWORK`, `AUDITOR_MIRROR_URL`: which Hedera network and Mirror Node.
- `AUDITOR_ADDR`: listen address.
- `AUDITOR_NAMES_FILE`: turns on the `names-file` delisting action.
- `AUDITOR_ENS_PRIVATE_KEY`: turns on the `ens` delisting action.
- `AUDITOR_ENS_RPC_URL`, `AUDITOR_ENS_UNIVERSAL_RESOLVER`: the Sepolia RPC and the contract every resolver is found through.

Worker:

- `AUDITOR_WORKER_DATABASE_URL`: the auditor's Postgres.
- `AUDITOR_WORKER_REFERENCE_URL`, `AUDITOR_WORKER_REFERENCE_KEY`: the reference model server and its token.
- `AUDITOR_WORKER_MODELS_FILE`: the model hashes that server has.
- `AUDITOR_WORKER_REFERENCE_TIMEOUT`, `AUDITOR_WORKER_LEASE`: one run's limit, and how long a claimed job stays the worker's.
- `AUDITOR_WORKER_ID`, `AUDITOR_WORKER_ADDR`: the worker's name, and where it serves `/healthz`.

## Where it runs

It runs in the public deployment ([`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml)) at https://probono-auditor.zlnck.dev, port 8082. Beside it, on the stack's private network, run its Postgres (`auditor-db`), one worker (`auditor-worker`) and Ollama, the reference model server, which serves `llama3.2:3b`. The registry ([`auditor-registry.json`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/config/auditor-registry.json)) lists that model and one provider, `test.providers.probono.eth`. The deploy workflow ([`deploy-dokploy.yml`](https://github.com/zelenevn/probono/blob/main/.github/workflows/deploy-dokploy.yml)) checks its `/healthz` after each deploy. Today `/healthz` answers, `GET /models` shows one live worker, and the provider's score is 60 with no results.

The local stack does not start the auditor.

Folder README: https://github.com/zelenevn/probono/blob/main/backend/auditor/README.md
