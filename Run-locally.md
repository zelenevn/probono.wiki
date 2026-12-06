The local stack runs the core of Probono on one machine with Docker Compose, against Hedera testnet, with throwaway accounts and scratch topics. It never uses the live policy key, the shared request feed or the shared receipt log. One script prepares a throwaway environment, one drives a grant through every part, and one gives the money back. Everything here is in [`deploy/local`](https://github.com/zelenevn/probono/tree/main/deploy/local).

## What it starts

| Service | What it is | Address |
| --- | --- | --- |
| `ollama` | The model the gateway sells, `llama3.2:3b` unless `LOCAL_MODEL` names another | Inside the stack's network only |
| `provider-gateway` | The provider gateway, in front of Ollama | http://127.0.0.1:8083 |
| `policy-signer` | The policy signer, with throwaway keys | http://127.0.0.1:8081 |
| `indexer-db` | Postgres for the indexer | Inside the stack's network only |
| `indexer` | The indexer | http://127.0.0.1:8084 |

It does not start the platform, the platform API, the web runner or the auditor. The simple adapter, which sells vendor models, is an optional Compose profile (`--profile vendor`) and costs real vendor money.

How it differs from the public deployment:

- **Topics.** `setup.sh` creates two scratch Consensus Service topics, append-only logs on Hedera with no admin or submit key, as the stack's request feed and receipt log.
- **Names.** The policy signer and the tools read a stand-in name file instead of ENS (`PROBONO_NAME_SOURCE=file`), because no ENS name points at throwaway accounts. The policy signer allows this only when both topics are scratch topics. The file uses the real namespaces: `lab.labs.probono.eth`, `donor.donors.probono.eth`, `provider.providers.probono.eth`.
- **Prices.** One price, 0.001 USDC per call, as a single tier of 256 output tokens. The policy signer's `PER_CALL_CAP_USDC` is 0.01.

## What it needs

- Docker with Compose v2, and about 6 GB of disk for the images and the model.
- Node 22.18 or later.
- A repo-root `.env` with `HEDERA_OPERATOR_ID` and `HEDERA_OPERATOR_KEY`, a testnet operator account holding at least 30 HBAR and 0.008 USDC. The stack and the run never read the rest of the root `.env`.
- Ports 8081, 8083 and 8084 free on 127.0.0.1.

## The commands

```sh
cd deploy/local
./setup.sh                                  # about 20 s
docker compose up -d --build --wait         # first time: build and model download, 5 to 15 min
./run-grant.sh                              # about 3.5 min, 2 of them waiting for the closing job
./teardown.sh                               # about 30 s
```

**`./setup.sh`** creates the two scratch topics; generates a policy key, a refund key, a signer token and a database password; creates three accounts associated with USDC (a token association is the opt-in a Hedera account needs before it can hold a token): the provider, the lab and the donor; and writes `deploy/local/.env` (mode 0600) and `.state/`, both git-ignored. It prints what it created, never a key. It refuses to run while `.env` or `.state/` exists.

**`./run-grant.sh`** runs the project's own command line against the stack as the lab and the donor, and checks every step against the Mirror Node, Hedera's public read API, the policy signer and the indexer: a plain paid call and its receipt; `open-grant` and `post-request`; the donor's `list-requests`, `verify-request` and `fund-grant`; a paid call from the grant and its receipt; `post-result`; the closing job's refund and `grant.closed`; and the indexer's view of the grant's payments. Each run writes `.state/runs/run-<time>.json`.

**`./teardown.sh`** stops the stack, returns any USDC left in grant accounts, returns the three accounts' USDC to the operator, deletes the three accounts with the operator as beneficiary, checks every balance twice, and removes `.env` and `.state/` only if all of that holds.

## What it costs

Measured on 2026-12-05, from the operator's balances before and after:

| Step | HBAR | USDC |
| --- | --- | --- |
| `./setup.sh` | 15.6 leave the operator: 8 to the three accounts, about 7.6 in fees | 0.008 to the lab and donor |
| `./run-grant.sh` | About 2.9 in fees, about 1.5 of it for the grant account | 0.004 paid to the throwaway provider; the unspent 0.001 comes back |
| `./teardown.sh` | About 6.3 come back | All 0.008 come back |
| **One full cycle** | **About 12 HBAR, net** | **0** |

All of it is testnet HBAR and testnet USDC. Topics and grant accounts stay on the ledger; grant accounts never hold HBAR.

## Known mismatches

The local README lists the mismatches between parts that a run shows today. The gateway reads only `max_tokens`, not the canonical request's `maxTokens`, so it prices every canonical request at its top tier. Its receipts carry no `grantId`, and their `modelHash` is 64 zeros. The tools wait 60 seconds for a provider, while the gateway may legitimately take longer.

A web platform run locally reads the indexer from `VITE_INDEXER_URL`, but takes the topic IDs from its own constants, so it shows the shared topics, not the stack's scratch topics.

## Where the detail is

- Every setting, the vendor adapter, the logs: [`deploy/local/README.md`](https://github.com/zelenevn/probono/blob/main/deploy/local/README.md).
- The demo job, which runs on this stack: [Demo run](https://github.com/zelenevn/probono/wiki/Demo-run).
