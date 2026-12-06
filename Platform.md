The platform is the web app at https://platform.probono-lab.app. It shows grants, payments and providers to anyone, and it lets a lab, a donor or an agent owner act from a Hedera wallet. It reads public records in the browser and calls the other services over HTTP. The landing page at https://probono-lab.app is a separate site that links to it.

## What it is for

- Anyone can follow a grant from request to gifts, payments, result and refunds, with HashScan links.
- A lab applies for a name under `labs.probono.eth`, then opens and runs grants in the browser through the web runner.
- A donor funds an open grant in USDC from a wallet, swapping HBAR for USDC first if needed, and sees its gifts and what came back.
- An agent owner pairs an agent, writes the donor agent's mandate files, and can withdraw the agent account's funds or remove the agent's key.

## What it holds and what it is trusted with

The platform holds no key. Every signature comes from the user's wallet, connected through Reown AppKit (WalletConnect) in [`shared/wallet`](https://github.com/zelenevn/probono/tree/main/frontend/platform/src/shared/wallet). The wallet signs text with `hedera_signMessage` and signs and sends transactions with `hedera_signAndExecuteTransaction`. Before each transaction the page shows what it will do.

The platform keeps no data of its own. Its Worker answers `/api/health` and `/api/applications`; the second checks an application's shape, logs it and stores nothing. `/api/auth/*` answers 501. Most pages derive what they show in the browser from the Mirror Node, Hedera's public REST API for accounts, transactions and topic messages, and from ENS text records, the key-value records attached to a name on Sepolia.

## Its interface

Routes are declared in [`frontend/platform/src/app/App.tsx`](https://github.com/zelenevn/probono/blob/main/frontend/platform/src/app/App.tsx).

| Route | What the page shows | Services it reads |
| --- | --- | --- |
| `/` | Grants derived from the request feed and grant accounts, plus requests that fail the lab-name check | Mirror Node, ENS |
| `/grants/:grantId` | One grant: plan, money, contributions, payments with receipt state, result; the funding dialog and a report hash check | Mirror Node, ENS, platform API (request checks) |
| `/payments` | Provider payments matched to receipts | indexer; Mirror Node if the indexer fails; ENS |
| `/providers` | The provider directory under `providers.probono.eth` | ENS |
| `/providers/apply`, `/donor/apply`, `/lab/name` | Apply for a provider, donor or lab name, and follow the application | platform API |
| `/lab` | The lab workspace if the wallet's lab name is issued, otherwise the lab application | platform API, then as `/lab/workspace` |
| `/lab/workspace` | Open a grant with quotes, upload the spec, publish the request, make paid calls, upload the report, publish the result | web runner, policy signer, platform API |
| `/labs/:ensName` | A lab's grants, money and calls per provider and model | Mirror Node, ENS, policy signer (address from the platform API) |
| `/agents` | A donor agent's gifts, checks and swap decisions; agent setup | Mirror Node, ENS, platform API |
| `/donor` | The connected wallet's gifts and returns, and its donor name | Mirror Node, ENS, platform API |
| `/donor/contributions` | Redirects to `/donor` | none |
| `/decisions/:decisionId` | One swap decision and its swap transaction | Mirror Node, ENS |
| `/owner` | An agent account's balances and key; withdraw or revoke | Mirror Node, platform API |
| `/connect/:code` | Pair an agent: create its account and apply for its name | platform API, Mirror Node |

### Which topic each page reads

The platform keeps its network constants in [`frontend/platform/src/integrations/probono.ts`](https://github.com/zelenevn/probono/blob/main/frontend/platform/src/integrations/probono.ts). The receipt log there is `0.0.11726414`, the shared topic. The public deployment's provider gateway and policy signer post to `0.0.11730527`, the `RECEIPT_TOPIC` default in [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml), and the platform API's `GET /config` reports that topic as `receiptLog`. A Consensus Service topic is an append-only message log on Hedera. In today's code:

- `/` and `/grants/:grantId` read the receipt log from `probono.topics.receipts.id`, so `0.0.11726414` ([`features/grants/source.ts`](https://github.com/zelenevn/probono/blob/main/frontend/platform/src/features/grants/source.ts)). They use only its `usage.receipt` messages; no page shows the policy signer's `policy.decision` messages.
- `/payments` reads the indexer first. The indexer reads the topic it is set to, `0.0.11730527` in the public deployment, and the page shows that ID. If the indexer fails or takes over four seconds, the page reads `0.0.11726414` from the Mirror Node ([`features/payments/source.ts`](https://github.com/zelenevn/probono/blob/main/frontend/platform/src/features/payments/source.ts), [`mirror-source.ts`](https://github.com/zelenevn/probono/blob/main/frontend/platform/src/features/payments/mirror-source.ts)).
- `networkFrom` in [`integrations/platform.ts`](https://github.com/zelenevn/probono/blob/main/frontend/platform/src/integrations/platform.ts) takes `config?.topics.receiptLog`, but no page uses its receipt topic. The workspace takes the request feed from `/config`. The other pages read the request feed `0.0.11726411` from `probono.ts`.

So on a grant from the public deployment, a provider payment finds no receipt on `0.0.11726414`. For ten minutes after settlement it shows as "settled" with the receipt pending. After that it shows as "unmatched" with the receipt missing, and the grant's count of matched payments stays at 0. `/payments` shows the same payments as matched while the indexer answers. The workspace's call list gets receipt states from the web runner, not from a topic.

## What a wallet signs

- Sign-in to the web runner, a signed text message (`/lab/workspace`).
- Name applications for a lab, donor or provider, a signed text message.
- Spec and report uploads to the platform API, a signed text message each.
- The lab's `grant.request` and `grant.result`, messages on the request feed sent from the lab's own account.
- A gift: a USDC transfer to the grant account, and, if needed, an HBAR-to-USDC swap through the SaucerSwap router.
- On `/connect/:code`, the agent's account; on `/owner`, a withdrawal or a key update.

The exact texts are on https://github.com/zelenevn/probono/wiki/Platform-API and https://github.com/zelenevn/probono/wiki/Web-runner.

## The settings that change its behaviour

All settings are read at build time from [`frontend/platform/src/integrations/env.ts`](https://github.com/zelenevn/probono/blob/main/frontend/platform/src/integrations/env.ts) and [`ens.ts`](https://github.com/zelenevn/probono/blob/main/frontend/platform/src/integrations/ens.ts). Every `VITE_*` value ships in the public bundle, so none may be a secret.

- `VITE_INDEXER_URL`: the indexer's address, read by `/payments`.
- `VITE_PLATFORM_API_URL`: the platform API's address. Empty: no `GET /config`, the wallet flows show an error, and applications go to the Worker's `/api/applications`.
- `VITE_REOWN_PROJECT_ID`: the public Reown project ID. Empty: the Connect button stays disabled.
- `VITE_SEPOLIA_RPC_URL`: a Sepolia RPC tried before the keyless public one.
- `VITE_PROVIDER_NAMES`: a fixed list of provider names. Empty: the directory reads the `agent-index` text record of `providers.probono.eth`.
- `VITE_LANDING_URL`: the landing page's address, for links back.
- `VITE_MOCKS`: `1` turns on mock mode.

Mock mode starts Mock Service Worker in the browser, which replays sample answers for the services, and uses a mock wallet. Sample grants and decisions appear after the live ones with a "Sample" badge. Previews and production build with `VITE_MOCKS=0`.

## Where it runs

The platform is the Cloudflare Worker `probono-platform`, configured in [`frontend/platform/wrangler.jsonc`](https://github.com/zelenevn/probono/blob/main/frontend/platform/wrangler.jsonc). Static files are served as a single-page app; only `/api/*` reaches the Worker code. [`.github/workflows/frontend.yml`](https://github.com/zelenevn/probono/blob/main/.github/workflows/frontend.yml) checks every change under `frontend/` and uploads a preview version for each pull request from the repository. On a push to `main` it deploys the platform, then the landing page, then checks the public addresses.

Code: https://github.com/zelenevn/probono/tree/main/frontend
