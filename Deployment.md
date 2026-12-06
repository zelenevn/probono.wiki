The public deployment is one Docker Compose stack that runs the whole backend, plus two Cloudflare Workers for the platform and the landing page. It runs on Hedera testnet and reads names from ENS on Sepolia. This page says what runs where, how a deploy happens and which settings an operator must provide, by name.

## The services

The backend is [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml), run as one compose service on a Dokploy server. Dokploy clones the repository, builds every image from source on the server, and puts the public services behind its reverse proxy with TLS.

| Service | Public address | Notes |
| --- | --- | --- |
| `provider-gateway` | https://probono-api.zlnck.dev | Sells model calls; prices in [`deploy/dokploy/config/prices.json`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/config/prices.json) |
| `policy-signer` | https://probono-signer.zlnck.dev | Opens grants and decides payments; names from ENS |
| `indexer` | https://probono-indexer.zlnck.dev | With its Postgres, `indexer-db` |
| `platform-api` | https://probono-platform-api.zlnck.dev | Registration, pairing, `/config`, request checks, file hosting |
| `web-runner` | https://probono-web-runner.zlnck.dev | Opens grants and runs paid calls for labs signed in from the browser |
| `auditor` | https://probono-auditor.zlnck.dev | With `auditor-db`, `auditor-worker` and Ollama as the reference model |
| `simple-adapter`, `indexer-db`, `auditor-db`, `auditor-worker`, `ollama` | Not public | Only on the stack's own network |

The simple adapter holds the vendor API key and is reachable only from the gateway, with a shared secret. Every container runs read-only, with all Linux capabilities dropped and `no-new-privileges`. State lives in named volumes: the gateway's receipt outbox, the policy signer's registry, the two databases, the Ollama models, the platform API's files and the web runner's grant keys.

**Topology.** The stack uses the shared request feed `0.0.11726411`. It posts receipts and payment decisions to `RECEIPT_TOPIC`, which defaults to the scratch topic `0.0.11730527`, not to the shared receipt log `0.0.11726414`, because the receipt's fields are still provisional. The indexer trusts only grant accounts created by the policy signer's operator account.

**The frontend** is not in this stack. [`.github/workflows/frontend.yml`](https://github.com/zelenevn/probono/blob/main/.github/workflows/frontend.yml) checks it and deploys both Workers on a push to `main`, the platform (`probono-platform`, https://platform.probono-lab.app) first and then the landing page (`probono-landing`, https://probono-lab.app).

## How a deploy happens

[`.github/workflows/deploy-dokploy.yml`](https://github.com/zelenevn/probono/blob/main/.github/workflows/deploy-dokploy.yml) deploys the backend:

1. **When.** A push to `main` that changes `backend/`, `packages/shared/` or `deploy/dokploy/` (Markdown does not count), or a manual run.
2. **Gate.** On a push it waits for the backend test workflows of the same commit and stops if any failed.
3. **Deploy.** It calls the Dokploy API and follows the deployment until it is done or failed. Dokploy rebuilds the images and replaces the containers whose image or settings changed.
4. **Smoke check.** `GET /healthz` on the public addresses.

Dokploy's own deploy-on-push is off, so an untested commit never deploys. One deploy runs at a time. A change to a setting takes effect at the next deploy.

## The settings an operator must set

These are environment variables of the compose service in Dokploy. The names are listed here; their values are secret or per deployment and never belong in the repository.

| Setting | For |
| --- | --- |
| `HEDERA_OPERATOR_ID`, `HEDERA_OPERATOR_KEY` | The policy signer's operator account; the indexer trusts grant accounts it created |
| `POLICY_KEY`, `REFUND_KEY`, `POLICY_SIGNER_TOKEN` | The policy signer's two keys and its bearer token for opening grants |
| `SIMPLE_ADAPTER_SECRET` | Shared by the simple adapter and the gateway |
| `ANTHROPIC_API_KEY` | The simple adapter's vendor key |
| `PROVIDER_GATEWAY_PAY_TO` | The account the gateway is paid to |
| `PROVIDER_GATEWAY_ACCOUNT_KEY`, `PROVIDER_GATEWAY_PROVIDER_NAME` | The payee account's key and the provider's ENS name; without the key the gateway posts no receipts |
| `INDEXER_DB_PASSWORD`, `AUDITOR_DB_PASSWORD` | The two Postgres passwords |
| `AUDITOR_ACCOUNT_ID`, `AUDITOR_ACCOUNT_KEY` | The auditor's own Hedera account; without them only the auditor fails to start |
| `PLATFORM_ADMIN_TOKEN`, `PLATFORM_ALLOWED_ORIGINS` | The platform API's admin token and the platform's origins |
| `WEB_RUNNER_ALLOWED_ORIGINS`, `PROBONO_POLICY_KEY` | The web runner's allowed origins and the policy signer's public key |

Optional, with defaults in the compose file: `RECEIPT_TOPIC`, `REQUEST_FEED_TOPIC_ID`, `SEPOLIA_RPC_URL`, `PER_CALL_CAP_USDC` (default 1.00), `MAX_OPEN_GRANTS_PER_LAB` (3), `MAX_GRANTS_PER_LAB_PER_DAY` (10), `SIMPLE_ADAPTER_MODELS`, `INDEXER_CORS_ORIGINS`, `REFERENCE_MODEL`, `AUDITOR_TOKEN`, `AUDITOR_ENS_PRIVATE_KEY`, `PLATFORM_FRONTEND_URL`, and `COMPOSE_PARALLEL_LIMIT`, which the README recommends setting to `1` so a deploy builds one image at a time.

## Older stack

A second stack on another server, run with Coolify, belongs to another developer: [`deploy/netcup`](https://github.com/zelenevn/probono/tree/main/deploy/netcup). Its workflow no longer runs on push.

## Where the detail is

- The services, settings and one-time setup: [`deploy/dokploy/README.md`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/README.md).
- Each service's own settings: its folder README under [`backend`](https://github.com/zelenevn/probono/tree/main/backend).
- Every public identifier: [Testnet reference](https://github.com/zelenevn/probono/wiki/Testnet-reference).
