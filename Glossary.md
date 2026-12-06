Every term this wiki uses, in alphabetical order. Each term has one meaning, the same on every page and in the [README](https://github.com/zelenevn/probono/blob/main/README.md).

| Term | Meaning |
| --- | --- |
| Agent account | A Hedera account an agent pays from. Its key is a threshold key, 1 of 2: the agent's key or the owner's key. See [Keys and accounts](https://github.com/zelenevn/probono/wiki/Keys-and-accounts). |
| `agent-index` | An ENS text record on each namespace name (`labs`, `donors`, `providers` under `probono.eth`) that lists the labels of its admitted names. |
| Agent tools | The tools library `@probono/tools` with the `probono` command line, and the tools server built on it. They run on the agent owner's machine. See [Agents](https://github.com/zelenevn/probono/wiki/Agents). |
| Auditor | A service that re-runs a paid call on a reference model and posts a verdict. Built and deployed; not part of the payment flow. See [Auditor](https://github.com/zelenevn/probono/wiki/Auditor). |
| Canonical JSON | JSON serialised one exact way (RFC 8785, restricted to objects, arrays, strings, integers and booleans), so the same message always has the same bytes and hash. |
| Closing job | The part of the policy signer that returns excess and unspent money to donors and posts `grant.closed`. |
| Consensus Service topic | An append-only message log on Hedera. Anyone can post to Probono's topics; the network orders and timestamps every message, and nobody can change or delete one. |
| Contribution | One USDC transfer from a single donor account into a grant account. |
| ENS | Ethereum Name Service. Probono's names live under `probono.eth` on ENSv2, on the Sepolia test network. See [Names on ENS](https://github.com/zelenevn/probono/wiki/Names-on-ENS). |
| ENS text record | A key and value pair stored for a name by its resolver, such as `hedera.account` or `status`. |
| Excess | The part of a contribution above what the grant still needed, or any contribution after the grant is funded or after `fundBy`. The policy signer returns it. |
| Facilitator fee payer | The x402 facilitator's account, `0.0.7162784`, which pays the network fee of every payment. |
| `fundBy` | The time by which a grant's budget must be fully funded. If it passes first, the grant is `expired` and every contribution goes back. |
| Grant account | The Hedera account that holds one grant's money. Its key is `policy AND (lab OR refund)`. |
| Grant ID | `grant-` and 16 hex characters, chosen by the policy signer when it opens the grant account. |
| HashScan | A public explorer for Hedera, at https://hashscan.io/testnet. |
| HBAR | Hedera's native currency. Probono pays network fees in testnet HBAR; grants are funded in USDC. |
| Indexer | A service that reads grants, payments and receipts from the Mirror Node into Postgres and serves them. It has no authority. See [Indexer](https://github.com/zelenevn/probono/wiki/Indexer). |
| Key list | A Hedera key made of several keys that must all sign. |
| Lab grant key | A key the lab makes for one grant only. It countersigns each payment from that grant. Kept by the lab's agent tools, or by the web runner for a grant opened from the browser. |
| Local stack | The policy signer, provider gateway with an Ollama model, and indexer, run with Docker Compose on one machine with throwaway accounts and scratch topics. See [Run locally](https://github.com/zelenevn/probono/wiki/Run-locally). |
| Mandate | A donor's own limits: the most per grant, the largest share of one grant, and a total. A rule in the donor's tools, not on the ledger. |
| Mirror Node | Hedera's public read service: a REST API for accounts, balances, transactions and topic messages. Every part reads the ledger through it. |
| Operator account | The policy signer's Hedera account, `0.0.11700642` on testnet. It pays for grant accounts, refunds and the signer's messages. |
| Owner commands | `owner-create-agent`, `owner-check-agent`, `owner-withdraw` and `owner-revoke`. Command line only; not agent tools. |
| Pairing | Connecting an agent: the agent makes its key, the owner's wallet creates and funds its account, and the platform API checks the result. |
| Platform | The web app at https://platform.probono-lab.app. See [Platform](https://github.com/zelenevn/probono/wiki/Platform). |
| Platform API | A service for name applications, pairing, settings, request checks and file hosting. It holds no key. See [Platform API](https://github.com/zelenevn/probono/wiki/Platform-API). |
| `policy.decision` | The policy signer's message on the receipt log for every payment decision, approved or refused. |
| Policy key | The key the policy signer holds that every transfer out of a grant account needs. |
| Policy signer | The service the team runs that opens grant accounts, decides and co-signs payments, and returns money. It is trusted. See [Policy signer](https://github.com/zelenevn/probono/wiki/Policy-signer). |
| Provider gateway | The program a provider runs in front of its model to sell calls over x402. See [Provider gateway](https://github.com/zelenevn/probono/wiki/Provider-gateway). |
| Public deployment | The backend stack in `deploy/dokploy` and the two Cloudflare Workers. See [Deployment](https://github.com/zelenevn/probono/wiki/Deployment). |
| Receipt log | The topic for `policy.decision`, `usage.receipt`, `audit.result` and `provider.delisted`: `0.0.11726414` in the shared config, `0.0.11730527` in the public deployment. |
| Refund key | The second key the policy signer holds, used with the policy key to return money to donors. |
| Request feed | The topic `0.0.11726411` for `grant.request`, `grant.funding`, `treasury.decision`, `treasury.swap`, `grant.result` and `grant.closed`. |
| Reservation | An amount the policy signer holds back between signing a payment and seeing it on the ledger, so parallel payments cannot pass the budget. |
| SaucerSwap | A decentralised exchange on Hedera. The donor swaps HBAR for USDC through its V1 router, `0.0.19264`. |
| Scratch topic | A topic created for one environment or test, such as the local stack's, not the shared ones. |
| Session ceiling | A limit in the tools server on the USDC, HBAR and number of calls one session may use. A rule in code. |
| Simple adapter | An optional upstream that serves vendor models and holds the vendor keys. It takes no payment. Demo only. |
| `spendBy` | The time after which a grant may not pay providers; the unspent part then goes back to donors. |
| Stand-in name file | A JSON file the local stack reads instead of ENS (`PROBONO_NAME_SOURCE=file`). The policy signer allows it only on scratch topics. |
| Threshold key | A Hedera key made of several keys of which a set number must sign, for example 1 of 2. |
| Token association | The opt-in a Hedera account needs before it can hold a token such as USDC. Grant accounts are created with one automatic association. |
| Tools server | The MCP server in `agents/grant-tools` that offers the agent tools to the model, one role at a time. |
| Treasury policy | The donor's file of swap limits that `decideSwap` checks a proposal against. A rule in code. |
| Upstream | The OpenAI-compatible model server behind a provider gateway, such as Ollama or the simple adapter. |
| USDC | The token grants are funded and paid in: testnet USDC `0.0.429274`, 6 decimals. |
| `usage.receipt` | The provider's message on the receipt log for a served call, posted from the payee account. |
| Web runner | A service that opens grants and runs paid calls for a lab signed in from the browser, keeping one lab grant key per grant. See [Web runner](https://github.com/zelenevn/probono/wiki/Web-runner). |
| WHBAR | Wrapped HBAR, token `0.0.15058`, the HBAR side of the swap pair. |
| x402 | An HTTP payment protocol: the server answers an unpaid request with 402 and a price, and the caller repeats it with a signed payment. |
| x402 facilitator | A service that verifies and submits an x402 payment and pays its network fee. Probono uses Blocky402. |
