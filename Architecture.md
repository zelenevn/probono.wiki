Probono has no smart contract. Each grant's money sits in an ordinary Hedera account whose key requires the policy signer's signature, and every message that makes up the public record is posted to a Hedera Consensus Service topic, an append-only log anyone can post to and read. The services below build, sign, read and show those records. Names that say who may be paid are text records on ENS on Sepolia.

## The parts

```mermaid
flowchart LR
  platform["Platform (browser)"]
  tools["Agent tools (agent's machine)"]
  runner["Web runner"]
  papi["Platform API"]
  signer["Policy signer"]
  gateway["Provider gateway and its upstream model"]
  facilitator["x402 facilitator (Blocky402)"]
  hedera["Hedera testnet: accounts, USDC, topics"]
  mirror["Mirror Node"]
  indexer["Indexer"]
  auditor["Auditor"]
  router["SaucerSwap router"]
  ens["ENS on Sepolia"]

  platform --> runner
  platform --> papi
  platform --> indexer
  tools --> signer
  tools --> gateway
  tools --> router
  runner --> signer
  runner --> gateway
  signer --> hedera
  gateway --> facilitator
  facilitator --> hedera
  router --> hedera
  hedera --> mirror
  mirror --> signer
  mirror --> indexer
  mirror --> tools
  signer --> ens
  tools --> ens
  auditor --> indexer
  auditor --> hedera
```

Arrows show who calls or writes to whom. The Mirror Node is Hedera's public read service: a REST API that returns accounts, balances, transactions and topic messages. Every part that needs the ledger's state reads it there; none of them keeps the truth about money in its own database.

## What each part does

| Part | What it does | Where it runs | Keys it holds | Reads | Writes |
| --- | --- | --- | --- | --- | --- |
| Platform | The web pages: grants, payments, providers, a lab's workspace, wallet sign-in | Cloudflare Workers (`probono-platform`) | None; the user's wallet signs | Indexer, Mirror Node, policy signer, platform API, web runner, ENS | Through the wallet: the lab's request and result, a donor's gift |
| Agent tools | The `probono` command line and the tools server the Claude Code plugin starts | The agent owner's machine | The agent's account key; one lab grant key per grant it opened | Mirror Node, ENS, policy signer, provider gateway | Payments, gifts, swaps, messages on the request feed |
| Web runner | Opens grants and runs paid model calls for a lab signed in with a wallet | Public deployment | One lab grant key per grant opened through it; the policy signer's bearer token | Policy signer, provider gateway, Mirror Node, ENS | Payments out of those grants |
| Platform API | Name applications, agent pairing, settings (`/config`), request checks, hosting of specifications and reports | Public deployment | None; an admin token for deciding applications | Mirror Node, ENS, policy signer | Its own state files |
| Policy signer | Opens grant accounts, decides and co-signs each payment, returns unspent money, posts `grant.closed` | Public deployment; local stack | Policy key, refund key, operator key, bearer token | Mirror Node, request feed, receipt log, ENS | New accounts, `policy.decision`, `grant.closed`, refund transfers |
| Provider gateway | Sells model calls over x402: quotes a price, takes the payment, runs the upstream model, posts a receipt | Public deployment (upstream: simple adapter, Anthropic); local stack (upstream: Ollama) | The payee account's key, only to post receipts | Mirror Node | `usage.receipt` |
| x402 facilitator | Submits a signed payment to Hedera and pays its network fee | Blocky402, run by a third party | Its fee payer's key | Hedera | The payment transaction |
| Indexer | Reads grants, payments and receipts into Postgres and serves them as a REST API | Public deployment; local stack | None | Mirror Node | Its own database |
| Auditor | Re-runs a paid call on a reference model and posts a verdict | Public deployment | Its own Hedera account key; optionally an ENS key | Indexer | `audit.result`, `provider.delisted` |
| SaucerSwap router | Swaps a donor's HBAR for USDC | A contract on Hedera testnet | None | Its pool | The swap |
| ENS on Sepolia | Holds every name under `probono.eth` and its records | Ethereum Sepolia | The operator address writes the records | | |

"Public deployment" is the stack in [`deploy/dokploy`](https://github.com/zelenevn/probono/tree/main/deploy/dokploy). The local stack, [`deploy/local`](https://github.com/zelenevn/probono/tree/main/deploy/local), starts only the policy signer, the provider gateway with an Ollama model, and the indexer. The two differ in what model is sold, where names come from and which topics are used; [Testnet reference](https://github.com/zelenevn/probono/wiki/Testnet-reference) lists the identifiers of each.

## What a grant needs, and what only shows or checks it

A grant works end to end with these parts:

- **Hedera testnet**: the grant account, USDC and the two topics.
- **The policy signer**: no payment or refund leaves a grant account without its signature.
- **A provider gateway and its upstream model**: the thing the money buys.
- **The x402 facilitator**: it submits each payment.
- **ENS on Sepolia**: the policy signer reads the provider's name at every payment. The local stack uses a stand-in name file instead.
- **A client for each side**: the agent tools, or the platform with the web runner for a lab and a wallet for a donor.

These parts only show, help or check a grant. If one stops, no money is lost and no payment is blocked:

- **The indexer** shows grants, payments and whether each payment has a receipt. Anyone can recompute what it serves from the Mirror Node.
- **The platform** shows the record and is the browser client.
- **The platform API** handles registration, pairing and file hosting. A request's specification can be hosted anywhere; its hash is what ties it to the grant.
- **The auditor** checks providers. It is not part of the payment flow: nothing sends it calls yet.
- **The SaucerSwap router** is needed only when a donor holds HBAR and must buy USDC first.

## Folder by folder

| Part | Folder |
| --- | --- |
| Policy signer | [`backend/policy-signer`](https://github.com/zelenevn/probono/tree/main/backend/policy-signer) |
| Provider gateway, simple adapter | [`backend/provider-gateway`](https://github.com/zelenevn/probono/tree/main/backend/provider-gateway), [`backend/simple-adapter`](https://github.com/zelenevn/probono/tree/main/backend/simple-adapter) |
| Indexer | [`backend/indexer`](https://github.com/zelenevn/probono/tree/main/backend/indexer) |
| Platform API | [`backend/platform-api`](https://github.com/zelenevn/probono/tree/main/backend/platform-api) |
| Web runner | [`backend/web-runner`](https://github.com/zelenevn/probono/tree/main/backend/web-runner) |
| Auditor | [`backend/auditor`](https://github.com/zelenevn/probono/tree/main/backend/auditor) |
| Agent tools, tools server, plugin | [`agents`](https://github.com/zelenevn/probono/tree/main/agents) |
| Message formats, ENS reader | [`packages/shared`](https://github.com/zelenevn/probono/tree/main/packages/shared) |
| Platform and landing page | [`frontend`](https://github.com/zelenevn/probono/tree/main/frontend) |
